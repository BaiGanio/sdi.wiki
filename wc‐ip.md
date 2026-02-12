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
  - scalability: use of parallelization for efficient crawling billions of web pages
  - robustness: unresponsive servers, malicious links, bad HTML - crawler should be able to handle those
  - politeness: not too many requests to a server over a short period of time
  - extensibility: the system should be flexible to support new content with minimal effort

#### Back of the envelope estimation
One of the requirements is: download only the HTML for 1 billion pages/month. And another one were: to store them for 5 years. So the bill goes like this:
  - QPS: 1 000 000 000 / 30 days/ 24 hours / 3600 seconds = around 400 pages/second
  - Peak QPS: 800 pages/second
  - 1 billion pages * 500K (average page size) = 500TB storage/month
  - 500TB * 12 months * 5 years = 30PB storage/5years

### 2. Propose high-level design

#### Seed URLs
 - It's important to select a starting point. Could be on a specific topic like sport, healthcare or other specific domain. 
 - Those are manually chosen or automatically discovered.
#### URL Frontier 
 - It's a FIFO (first-in-first-out) priority queue of URLs waiting to be downloaded
 - Must be thread safe for parallel crawlers
 - Ensures the crawler won't visit the same domain too fast
#### DNS Resolver
 - Before downloading a page the crawler must resolve the domain name to IP: `planets.com` → `93.122.216.34`
 - Cache DNS results
 - Use custom DNS resolver for speed
#### HTML Downloader
This component does the actual HTTP requests:
  - Fetch the HTML
  - Handle redirects
  - Respect robo.txt
  - Apply rate limiting
  - Retry on failure
#### Content Parser


<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-init.png" />
  </a><br>
  (Figure 9.1 - crawler initial design)
</p>
