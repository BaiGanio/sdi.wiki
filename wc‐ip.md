[[Home|Home]]

Also called spider or bot, this is a program which automatically visit web pages, download their content and follows links to discover more web pages. It's kind of a curious algorithm which starts from one URL and keeps exploring everything it can reach. With some limitations, of course. Real world examples of crawlers are Googlebot, which indexes the entire web, price-scraping bots which track product prices, monitoring bots which check if a website is online or broken etc.

### 1. Understand the problem
The web crawler algorithm is simple: from a download set of URLs, download the web pages and extract the URLs from with in, then add them to the download set and repeat. But in simplicity lies the complexity:
  - what is the main purpose of the crawler: indexing, mining or else
  - how many pages all collected per month and what content should be included: HTML, PDF, images...
  - how to handle pages with duplicate content, newly added or edited
  - for how long should we store the content
  - etc

Keep in mind that the following characteristics makes the crawler really a good one:

  | Requirement   | What It Means                                                     | Why It Matters                                                | How It’s Achieved                                                                 |
|---------------|-------------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------------------------|
| Scalability   | Ability to crawl billions of pages efficiently using parallelism  | The web is massive; crawler must grow without slowing down     | Distributed workers, async I/O, sharded frontier, load balancing                   |
| Robustness    | Handle unresponsive servers, malicious links, bad HTML            | Real web is messy; crawler must not crash or get stuck         | Error handling, retries, timeouts, sanitization, sandboxing, URL validation        |
| Politeness    | Avoid overwhelming servers with too many requests                 | Prevents bans, respects site owners, follows web norms         | Per‑domain rate limiting, robots.txt compliance, crawl delays                      |
| Extensibility | Easy to support new content types or parsing logic                | Web evolves; crawler must adapt quickly                        | Modular architecture, plugin parsers, microservices, configuration‑driven rules    |


#### Back of the envelope estimation
One of the requirements is: download only the HTML for 1 billion pages/month. And another one were: to store them for 5 years. So the bill goes like this:
  - QPS: 1 000 000 000 / 30 days/ 24 hours / 3600 seconds = around 400 pages/second
  - Peak QPS: 800 pages/second
  - 1 billion pages * 500K (average page size) = 500TB storage/month
  - 500TB * 12 months * 5 years = 30PB storage/5years

### 2. Propose high-level design
- #### I. Start with seed URLs and add them to the frontier. Take a URL and resolve DNS.
- #### II. Download the page and parse the content. Check if content is new. If yes - store it.
- #### III. Extract and filter links. Check if there are any new URLs. If yes - store them and add them back to the frontier.
- #### IV. Repeat forever.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-init.png" />
  </a><br>
  (Figure 9.1 - crawler initial design)
</p>

#### Seed URLs - could be on a specific topic like sport, healthcare or other domain. 
 - Those are manually chosen or automatically discovered.
#### URL Frontier - it's a FIFO (first-in-first-out) priority queue of URLs waiting to be downloaded
 - Safe for parallel crawlers. Ensures the crawler won't visit the same domain too fast.
#### DNS Resolver - before downloading a page, the crawler must resolve the domain name to IP: `planets.com` → `93.122.216.34`
 - Cache DNS results and use custom DNS resolver for speed
#### HTML Downloader - this component does the actual HTTP requests.
  - Fetch the HTML. Handle redirects. Respect robo.txt. Apply rate limiting. Retry on failure.
#### Content Parser - once the HTML is downloaded, this component extracts meaningful content. It may:
  - Parse HTML into a DOM tree. Extract text. Extract metadata (title, description, canonical URL). Normalize URLs.
#### Content Seen? - this is a duplicate detector.
Many pages have:
  - Duplicate content or same content under different URLs.
  - To solve those most common techniques are hashing the content, storing fingerprints in the DB and comparing similarity scores
  - If content has been seen, the crawler skips storing it again.
#### Content Storage - if the content is new, it gets stored. Stored data may include:
  - Raw HTML. Clean text. Metadata. Crawl timestamp.
#### Link Extractor - this component scans the HTML and extracts all hyperlinks. It must:
  - Convert relative URLs to absolute. Remove fragments (#section). Validate URL formats

This is how the crawler discovers new pages.

#### URL Filter - not every link should be crawled. Filtering rules may include:
  - Only crawl within the same domain
  - Skip images, PDFs, videos
  - Skip login/logout pages
  - Skip URLs with tracking parameters
  - Respect robots.txt disallow rules
  - This step keeps the crawler efficient and polite.
#### URL Seen? - this prevents the crawler from revisiting the same URL.
- Implemented as a HashSet<string> (small crawlers), Redis or a distributed store (large crawlers)
#### URL Storage - this is where newly discovered, valid, unseen URLs are stored.
Purpose:
  - Persist crawl state
  - Allow the crawler to resume after restart
  - Feed URLs back into the URL Frontier
  - This closes the loop and keeps the crawler running indefinitely.

### 3. Design deep dive
Still, the most important building components are the search algorithm (DFS or BFS), the URL Frontier, the HTML Downloader and the way of achieving robustness, extensibility and how to detect and avoid problematic content.
### DFS vs BFS
  - The depth-search first algorithm is not suitable choice as the deep of the web pages graph could be huge.
  - Commonly used is the breath-first search algorithm. It gives the chance to be used a queue, with the following challenges:  
    - Most links point to the same host. In parallel crawlers, this will flood the host with requests and is considered 'impolite'. 
    - The priority of URL. Not every page have the same quality and importance, so we might prioritize based page rank, traffic, specific keywords
### URL frontier
This component ensures politeness, prioritization and freshness. It contains two modules:
  - Front Queues selector: manage prioritization - differ URLs based on usefulness (traffic, update frequency).
  - Back Queues selector: manage politeness - delay the download tasks and map each worker to a specific host.
    - Decides from which queue to pull from when a worker needs a URL.
#### Queue router
  - This is the component which decides to which queue the URL should be mapped to.
  - It inspects the URL and maps it in a table to the correct queue.
#### Freshness
  - To achieve this recrawl based on web page update history or prioritize and recrawl more frequently
#### Storage
  - Store on disk. Optimize I/O costs by using memory buffers for queue operations. Flush the buffer to disc periodically.
### HTML Downloader
 - This is the component which makes the HTTP request and respect the politeness rules described in robots.txt, for example.
 - To speed things up and solving thread bottlenecks, the result from the DNS server are cached.
 - Geographically closer to the host crawl servers download the content much faster.
 - Avoid hanging on host response for a long time
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-full.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-full.png" />
  </a><br>
  (Figure 9.1 - Small / Medium Crawler → Workers = Threads / Async Tasks)
</p>

> ! NOTE.    
> For bigger crawlers the workers will be multiple processes on the same machine, which communicate via Redis, Kafka or shared database.    
> For industrial crawlers like Googlebot - workers run on multiple servers, on multiple datacenters, on multiple Kubernetes clusters.   
> Each shared component like the URL Frontier or the Content storage becomes distributed systems like Kafka and Azure Blob.   

### Summary