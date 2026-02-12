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
  - scalability - use of parallelization for efficient crawling billions of web pages
  -  robust - unresponsive servers, malicious links, bad HTML