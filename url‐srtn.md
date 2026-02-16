### Step 1. Understand the problem
To design a such system few key point should be clarified
 - The traffic volume (could be around 100 million URLs/day)
 - Allowed characters (0-9, a-z, A-Z)
 - How short should be (100 B)
 - Should be able to be updated or deleted
 - How long should be stored (10 years)

#### Back of the envelope estimation
- Writes per second: 100 million / 24 hours / 3600 seconds = 1160
- Reads per second: 1160 * 10 = 11600 (ratio read:write ↔ 10:1)
- Total records for 10-year period: 100 million * 365 days * 10 years = 365 billion records
- Total storage for 10-year period: 365 billion * 100 bytes * 10 years = 365 TB

### Step 2. Propose high-level design
#### API Endpoints
The design requires two endpoints:
- URL shortening
  - -> receives the long URL 
  - -> store hashed pair (key: shortUrl, value: hash(longUrl)) 
  - -> returns shortUrl
- URL redirecting
  - -> server receives the short URL 
  - -> changes it to longUrl = hashTable.get(shortUrl)
  - -> returns longUrl with:
    - 301 redirect → the browser remembers the shortUrl, which saves load to the server, but loose analytics
    - 302 redirect → the browser DOES NOT remember the shortUrl, which increases the load to the server, but is tracking clicks

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-init.png" />
  </a><br>
  (Figure 8.1 - URL shortener initial design)
</p>

### Step 3. Design deep dive
#### Data model
- In the high-level design the proposition was a hash table, but in real word scenarios a better solution is relational database.
#### Hash function
- The value after the hash computation of the long URL into short one
#### Hash value length
  - from the requirements we have [0-9, a-z, A-Z], which is 10 + 26 + 26 = 62 characters
  - find the smallest n such n^62 >= 365 billion (total records from the back of the envelope estimation)
  - for n = 7 → 62^7 = 3.5 trillion, which is more than enough
  - !means the hashed value could go up to 7 characters
#### Hash + collision resolution
 - Take the longUrl, hash it and take the first N character of the code. 
 - Check if it's taken - if yes add extra characters or rehash until becomes unique.
 - Even if simple to implement, collision happens - this needs extra logic, plus the service might get slover while the database grows.
#### Base 62 conversion
Base‑62 goes like: `0, 1, 2, ..., 9, a, b, ..., z, A, B, ..., Z`
- With possible 62 characters per position, this gives the advantage to be generated huge amount of unique short codes with just a few characters

| Step | Operation | Reminder | Explanation | Math |
|------|-----------|--------|-------------|------|
| 1 | 11157 / 62² = 2| 3469 | 62² = 3844 fits into 11157 exactly 2 times | 11157 - (2 * 3884) = 3469 |
| 2 | 3469 / 62¹ = 55 | 59 | 62 fits into 3469 exactly 55 times | 3469 - (55 * 62) = 59 |
| 3 | 59 ÷ 62⁰  = 59| 0 | Last digit (62⁰ = 1) → 59 fits into 62 exactly 1 time | 59 - (1 * 59) = 0 |
| 4 | Convert digits | [2, 55, 59] → [2, T, X] | 55 → 'T', 59 → 'X' in base‑62 mapping |

#### The Flow 
For simplicity, the three servers S1, S2 and S3 represents different scenarios to generate and get the short URL
  - S1
    - takes the request, hashes the longUrl and check if the hashed value exist in the database
    - if Yes - rehash or use code to resolve the collision
    - ff No - store in DB and return to the user
  - S3
    - uses unique ID generator and hashes the ID
    - store the data [ID, shortUrl, longUrl] into the database 
    - no collisions, no load on the DB
  - S2
    - receives the shortUrl and checks the cache first
    - if in the cache - return the longUrl to the user
    - if not in cache - fetch the longUrl from DB, keep in cache and return it to the user
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-final.png" />
  </a><br>
  (Figure 8.2 - URL shortener final design)
</p>

### 4. Wrap up
In this chapter we've challenged the API design, the data model, the hashing and the collisions, and URL shortening and redirecting. Future problems which might be addressed are limiting malicious users sending too many requests, horizontal scaling, DB replication and sharding as well, analytics if we want to count clicks, availability, consistency, reliability etc.

