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
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-final.png" />
  </a><br>
  (Figure 11.1 News Feed - initial design)
</p>