- [[« Home|Home]] 

### Leaking Bucket Rate Limiter (C#) - console application
A thread‑safe implementation of the Leaking Bucket rate‑limiting algorithm using ReaderWriterLockSlim.

- **TryConsume()**: Attempts to take a token. If the bucket has tokens, one is consumed; otherwise the request is rejected.
- **RefillAndReport()**: Adds tokens back into the bucket at a fixed rate and prints a timestamped, color‑coded refill log.
- **GetTokenCount()**: Returns the current number of tokens using a read‑lock (allowing concurrent reads).

ReaderWriterLockSlim is used so that reads (GetTokenCount) can happen concurrently, while writes (TryConsume, RefillAndReport) remain exclusive.

### What You’ll See in the Console
- **Seconds 1–3**: Requests flood in → bucket drains → requests drops.
- **Second 4**: No requests → bucket refills by 'x' tokens.
- **Seconds 5–6**: Requests again → bucket drains.
- **Second 7**: No requests → bucket refills again.
- **Seconds 8–10**: More traffic → more drops.

```text
Example output:

=== SECOND 1 ===
12:09:48.106  User 2 → Request 1: ALLOWED
12:09:48.106  User 3 → Request 1: ALLOWED
12:09:48.106  User 1 → Request 1: ALLOWED
12:09:48.186  User 3 → Request 2: ALLOWED
12:09:48.186  User 1 → Request 2: DROPPED
12:09:48.186  User 2 → Request 2: ALLOWED
12:09:48.239  REFILL → Added 3 tokens (before: 0, after: 3)
Bucket: [###--] 3/5 tokens

```

### Code

- The rate limiter itself

```csharp
class LeakingBucketRateLimiter(int capacity, int initialTokens, int refillRatePerSecond)
{
    private readonly int _capacity = capacity;
    private readonly int _refillRatePerSecond = refillRatePerSecond;
    private int _tokens = initialTokens;
    private readonly ReaderWriterLockSlim _lock = new();

    public bool TryConsume()
    {
        _lock.EnterWriteLock();
        try
        {
            if (_tokens > 0)
            {
                _tokens--;
                return true;
            }
            return false;
        }
        finally
        {
            _lock.ExitWriteLock();
        }
    }

    public void RefillAndReport()
    {
        _lock.EnterWriteLock();
        try
        {
            int before = _tokens;
            int added = _refillRatePerSecond;

            _tokens = Math.Min(_capacity, _tokens + added);
            int after = _tokens;

            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.WriteLine(
                $"{DateTime.Now:HH:mm:ss.fff}  REFILL → Added {added} tokens (before: {before}, after: {after})"
            );
            Console.ResetColor();
        }
        finally
        {
            _lock.ExitWriteLock();
        }
    }

    public int GetTokenCount()
    {
        _lock.EnterReadLock();
        try
        {
            return _tokens;
        }
        finally
        {
            _lock.ExitReadLock();
        }
    }
}
```

- Implementation in action

```csharp
class Program
{
    static async Task Main()
    {
        var limiter = new LeakingBucketRateLimiter(
            capacity: 5,
            initialTokens: 5,
            refillRatePerSecond: 3
        );

        int users = 3;
        int requestsPerSecond = 2;
        int totalSeconds = 10;

        for (int second = 1; second <= totalSeconds; second++)
        {
            Console.WriteLine($"\n=== SECOND {second} ===");

            bool skipRequests = (second == 4 || second == 7);
            List<Task> tasks = [];

            if (!skipRequests)
            {
                for (int user = 1; user <= users; user++)
                {
                    int userId = user;

                    tasks.Add(Task.Run(() =>
                    {
                        for (int r = 1; r <= requestsPerSecond; r++)
                        {
                            bool allowed = limiter.TryConsume();
                            string state = allowed ? "ALLOWED" : "DROPPED";
                            Console.WriteLine($"{DateTime.Now:HH:mm:ss.fff}  User {userId} → Request {r}: {state}");
                            Thread.Sleep(50);
                        }
                    }));
                }
            }
            else
            {
                Console.WriteLine("No requests this second.");
            }

            await Task.WhenAll(tasks);

            // Refill with timestamp
            limiter.RefillAndReport();

            // Visualize bucket
            int tokens = limiter.GetTokenCount();
            PrintBucket(tokens, 5);

            Thread.Sleep(1000);
        }
    }

    static void PrintBucket(int tokens, int capacity)
    {
        string bar = "[" + new string('#', tokens) + new string('-', capacity - tokens) + "]";
        Console.WriteLine($"Bucket: {bar} {tokens}/{capacity} tokens");
    }
```