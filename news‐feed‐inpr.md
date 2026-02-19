According to Facebook - news feed is constantly updating list of stories in the middle of the home page. It contains of status updates, videos, images, links, likes, groups etc.

### Step 1. Understand the problem
Many of the modern news feed systems support both - mobile and web apps. Few of the most important features are that the user can create a post and see latest posts from his/her friends list on the news feed page. Some requirements might include sorting by chronological order, while others might search for a score approach or else. It's important to be known the size of the friends list for each user and the traffic volume of daily active users. What type of media the feed will support - videos, images or just text. 
### Step 2. Propose high-level design
We'll need of two HTTP based API which will allow the user to publish a post and to retrieve a news feed.
#### Publishing API (S2)
- The user sends a POST request with some content
- Load Balancer distributes the traffic to the servers
- The servers redirect to internal services
  - Post service - stores post data in database and cache
  - Fanout service - pushes new post to friend's news feed and stores it in a cache for fast retrieval
  - Notification service - send notifications to inform that new content is available
#### Newsfeed retrieval API (S1 and S3)
- The user sends GET request to retrieve news feed
- Load Balancer redirects traffic to web servers
- The servers to internal services like NewsFeed Service
- NewsFeed Service fetches from the cache
- The cache stores only the IDs needed for rendering 

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-init.png" />
  </a><br>
  (Figure 11.1 News Feed - initial design)
</p>

### Step 3. Design deep dive
#### Web servers
- To prevent spam and abusive content we should have rate limiter and authentication. This way we ensure only signed in users can create posts.
#### Fanout service
We can deliver posts to all of the friends in two ways:
  - Fanout on write (Push model): the feed is pre-computing during write time, which makes the delivery to a new post in friends feed cache almost instantly. But the so called 'hot key' issue appears if user have several thousand to million of friends and half of them are inactive. This way in the first case the system becomes slow and in the second - we waste resources.
  - Fanout on read (Pull model): on-demand model, where the feed is generated when the user loads the homepage. This solves the hotkey ploblem and the waste of resources, but fetching the posts from scratch is also a slow operation.

Adoption of a hybrid approach should be taken. Why? No single approach works for all users. Some have 50 friends, some have 50 million followers. Can't treat them the same.
- Majority of the users have common size of number of friends (200-300 up to 1000)
  - Push model works perfect as we have low CPU cost, low latency, fast feed retrieval.
- Celebrities have million of followers, so pushing the post to a million of 'feed inboxes' might overload the Fanout service and create hot partitions.
  - Pull model works best - store the post normally, followers pull when they open the app.
- Consistent hashing solves the 'hotkey' problem, which occurs when a celebrity posts and million of followers might pull - everyone hits the same cache, same DB, same row, same shard.
  - Consistent hashing spreads the load across many nodes, so no single server melts. He-he ;/

In simple words - use push model for normal users to make feeds fast, use pull for celebrities to avoid blowing up the system, and use consistent hashing to prevent hot partitions when millions of people request the same content.

#### Cache architecture

| **Cache Layer**       | **What It Stores**                                           | **Why It Exists** |
|-----------------------|---------------------------------------------------------------|--------------------|
| **News Feed Cache**   | List of **post IDs** for each user’s feed                    | Makes feed retrieval instant; avoids recomputing ranking on every request |
| **Content Cache**     | Full **post objects** (text, media metadata, author, timestamps) | Prevents expensive DB reads; keeps popular posts (“hot content”) in memory |
| **Social Graph Cache**| **Follower / following edges**, friend lists, muted/blocked relationships | Fanout service needs fast access to “who should receive this post” |
| **Action Cache**      | User‑post interactions: **likes, replies, shares, hides**    | Ranking engine uses this to personalize the feed and boost relevant content |
| **Counter Cache**     | Lightweight counters: **like count, reply count, follower count, following count** | Avoids hammering the DB for frequently changing counters |

#### The flow:
- When post is created, the Fanout service fetches the friend IDs from the graph database. Then it takes user data kept in the cache and sends to the message queue new post ID and friends list. The workers then fetch data from the queue and stores the metadata in each follower feed inbox.
- When the user visits the homepage, the News Feed service will check the feed inbox and will keep the post IDs in news feed cache. Will fetch content from the post cache and user metadata from the user cache.
- Note that for simplicity only one POST DB is used. In reality, it won't work that way. 

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-final.png" />
  </a><br>
  (Figure 11.2 News Feed - final design)
</p>

### Step 4. Wrap up
In this chapter we've end up with two flows in our designs - one for feed publishing and one for feed retrieval. But the challenges just started, as we should think of future scaling of the database (replication, consistency, sharding) or how to keep the web tier stateless or how to support multiple datacenters.