- [[« Home|Home]] 

### Leaking Bucket Rate Limiter (C#) - console application

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

class LeakingBucketQueue
{
    private readonly int _capacity;
    private readonly Queue<string> _queue = new();
    private readonly object _lock = new();

    public LeakingBucketQueue(int capacity)
    {
        _capacity = capacity;
    }

    public bool Enqueue(string request)
    {
        lock (_lock)
        {
            if (_queue.Count >= _capacity)
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"{DateTime.Now:HH:mm:ss.fff}  DROPPED → {request}");
                Console.ResetColor();
                return false;
            }

            _queue.Enqueue(request);

            Console.ForegroundColor = ConsoleColor.Green;
            Console.WriteLine($"{DateTime.Now:HH:mm:ss.fff}  ENQUEUED → {request}");
            Console.ResetColor();

            return true;
        }
    }

    public void Leak(int consumerId)
    {
        lock (_lock)
        {
            if (_queue.Count == 0)
            {
                Console.ForegroundColor = ConsoleColor.DarkYellow;
                Console.WriteLine($"{DateTime.Now:HH:mm:ss.fff}  C{consumerId} → nothing to process");
                Console.ResetColor();
                return;
            }

            var item = _queue.Dequeue();

            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.WriteLine($"{DateTime.Now:HH:mm:ss.fff}  C{consumerId} → processed {item}");
            Console.ResetColor();
        }
    }

    public int Count
    {
        get
        {
            lock (_lock)
                return _queue.Count;
        }
    }
}

class Program
{
    static async Task Main()
    {
        var bucket = new LeakingBucketQueue(capacity: 5);

        int simulationSeconds = 10;
        int consumers = 3;

        // Producer: generates requests every 200ms
        var producer = Task.Run(async () =>
        {
            int counter = 1;
            while (true)
            {
                bucket.Enqueue($"Request {counter++}");
                await Task.Delay(200);
            }
        });

        // Consumers: each leaks once per second
        List<Task> consumerTasks = new();
        for (int i = 1; i <= consumers; i++)
        {
            int consumerId = i;
            consumerTasks.Add(Task.Run(async () =>
            {
                while (true)
                {
                    bucket.Leak(consumerId);
                    await Task.Delay(1000);
                }
            }));
        }

        // Simulation timer
        for (int second = 1; second <= simulationSeconds; second++)
        {
            Console.ForegroundColor = ConsoleColor.White;
            Console.WriteLine($"\n=== SECOND {second} ===");
            Console.ResetColor();

            Console.WriteLine($"Queue size: {bucket.Count}");
            await Task.Delay(1000);
        }

        Console.ForegroundColor = ConsoleColor.Magenta;
        Console.WriteLine("\nSimulation complete (10 seconds).");
        Console.ResetColor();

        Environment.Exit(0);
    }
}

```