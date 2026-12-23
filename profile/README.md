<a href="https://iproyal.com/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-product"><img width="2180" height="550" alt="IPRoyal proxies" src="https://github.com/user-attachments/assets/c857fdbc-882d-4089-af87-cfa93408311d"></a>

# IPRoyal

We run a proxy network for web scraping, testing and data collection, and this is where we keep the code that goes with our guides. Each repo holds the examples from one tutorial, and many link back to the full guide on the [IPRoyal blog](https://iproyal.com/blog/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-blog).

The examples use IPRoyal endpoints, but you can point them at your own proxies instead. In the newer repos, credentials come from environment variables, and offline tests run on GitHub Actions.

## Products

| Product | What it's for |
|---|---|
| [Residential](https://iproyal.com/residential-proxies/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-product) | 64M+ IPs, rotating or sticky sessions, country, state and city targeting |
| [ISP](https://iproyal.com/isp-proxies/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-product) | 500K+ static IPs for long sessions |
| [Datacenter](https://iproyal.com/datacenter-proxies/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-product) | Per-IP pricing in 60+ locations, for speed-sensitive work |
| [Mobile](https://iproyal.com/mobile-proxies/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-product) | 4.5M+ mobile IPs, for app QA and mobile ad checks |
| [Web Scraping API](https://iproyal.com/web-scraping-api/?utm_source=Github&utm_medium=Repo&utm_campaign=repos&utm_content=org-profile&utm_term=readme-product) | One API request turns a URL or search keyword into HTML, JSON or Markdown, with proxies, rendering and retries on our side, billed per 1,000 successful requests |

Setup guides and API reference: [docs.iproyal.com](https://docs.iproyal.com/).

## Repos

### Proxy setup and rotation

- [rotate-proxies-python](https://github.com/IPRoyal/rotate-proxies-python): rotating and sticky sessions, your own proxy list and retries on a new IP, sync and async
- [how-to-use-iproyal-proxies-with-python-requests](https://github.com/IPRoyal/how-to-use-iproyal-proxies-with-python-requests): residential proxies with Requests, from the first request to rotation
- [iproyal-datacenter-proxy-scraping](https://github.com/IPRoyal/iproyal-datacenter-proxy-scraping): async scraping with httpx through rotating datacenter IPs, saved to CSV
- [mobile-ad-verification-with-iproyal-mobile-proxies](https://github.com/IPRoyal/mobile-ad-verification-with-iproyal-mobile-proxies): checking how mobile ads show up, with mobile proxies and Playwright
- [isp-proxies-persistent-sessions](https://github.com/IPRoyal/isp-proxies-persistent-sessions): one static ISP IP per account or browser profile, with cookies saved between runs and a check that the IP is still the same

### Errors, blocks and retries

- [cloudflare-errors-1015-1020-403](https://github.com/IPRoyal/cloudflare-errors-1015-1020-403): tells 1015, 1020 and 403 apart from a response, then applies the fix for each
- [cloudflare-403](https://github.com/IPRoyal/cloudflare-403): Cloudflare 403 Forbidden errors in JavaScript
- [datadome-blocks-python](https://github.com/IPRoyal/datadome-blocks-python): spots a DataDome block in a response, then backs off, retries on a new IP, and stops after a few blocks
- [perimeterx-blocks-python](https://github.com/IPRoyal/perimeterx-blocks-python): tells PerimeterX (HUMAN) block pages and rate limits apart, with backoff, cookies kept per IP, and a report at the end
- [python-requests-403](https://github.com/IPRoyal/python-requests-403): what causes a 403 in Python Requests and what to change
- [python-requests-retry](https://github.com/IPRoyal/python-requests-retry): retrying failed requests in Python
- [axios-retry](https://github.com/IPRoyal/axios-retry): the axios-retry plugin, with examples of failed requests
- [use-cloudscraper](https://github.com/IPRoyal/use-cloudscraper): getting started with the Cloudscraper library in Python
- [flaresolverr-python-guide](https://github.com/IPRoyal/flaresolverr-python-guide): installing and running FlareSolverr from Python

### Web scraping in Python

- [python-web-scraping-libraries](https://github.com/IPRoyal/python-web-scraping-libraries): one practice site scraped with eight libraries, plus a script that compares residential and datacenter IPs on your own target
- [python-web-scraping-guide](https://github.com/IPRoyal/python-web-scraping-guide): fetch, parse and save a site's data with Requests and Beautiful Soup
- [how-to-scrape-a-website-that-requires-a-login](https://github.com/IPRoyal/how-to-scrape-a-website-that-requires-a-login): logging in and keeping the session while you scrape
- [python-download-images](https://github.com/IPRoyal/python-download-images): downloading images from URLs with urllib3, wget or Requests
- [zillow-scraper-python](https://github.com/IPRoyal/zillow-scraper-python): Zillow search results and listings, with US state targeting and CSV or JSON output
- [yelp-scraper-python](https://github.com/IPRoyal/yelp-scraper-python): Yelp search results and business pages, with city targeting and CSV or JSON output
- [indeed-scraper-python](https://github.com/IPRoyal/indeed-scraper-python): Indeed job searches and job pages, using an exit IP from the same country as the site
- [ebay-price-tracker-python](https://github.com/IPRoyal/ebay-price-tracker-python): eBay item and search prices on a schedule, with SQLite history and a price change report
- [youtube-scraper-python](https://github.com/IPRoyal/youtube-scraper-python): YouTube video metadata, channel and playlist lists, comments, and transcripts with yt-dlp, no video downloads
- [scrape-data-from-expedia](https://github.com/IPRoyal/scrape-data-from-expedia): collecting data from Expedia

### Browser automation

- [puppeteer-stealth](https://github.com/IPRoyal/puppeteer-stealth): Puppeteer with puppeteer-extra-plugin-stealth behind residential proxies, one context per sticky session
- [playwright-wait-for-page-load](https://github.com/IPRoyal/playwright-wait-for-page-load): the ways to wait for a page in Playwright, in Node.js and Python, tried out on a local demo site
- [selenium-headless-proxy-auth](https://github.com/IPRoyal/selenium-headless-proxy-auth): headless Chrome and Firefox in Selenium 4 with username and password proxies
- [camoufox-python](https://github.com/IPRoyal/camoufox-python): Camoufox (now Camoucat) through residential proxies, one sticky session per browser
- [python-headless-browser-selenium](https://github.com/IPRoyal/python-headless-browser-selenium): running Selenium headless in Python
- [undetected-chromedriver-python](https://github.com/IPRoyal/undetected-chromedriver-python): the Undetected ChromeDriver library with Python Selenium
- [puppeteer-sharp-xpath](https://github.com/IPRoyal/puppeteer-sharp-xpath): Puppeteer Sharp and XPath selectors in C#

### Other languages and tools

- [proxy-with-axios](https://github.com/IPRoyal/proxy-with-axios): Axios in Node.js through a proxy
- [nodejs-fetch-api](https://github.com/IPRoyal/nodejs-fetch-api): HTTP requests in Node.js with the Fetch API
- [nodejs-fetch-api-proxy](https://github.com/IPRoyal/nodejs-fetch-api-proxy): node-fetch through a proxy
- [curl-send-post-request](https://github.com/IPRoyal/curl-send-post-request): sending POST requests with cURL
- [java-web-scraping](https://github.com/IPRoyal/java-web-scraping): web scraping in Java
- [scrape-with-rust](https://github.com/IPRoyal/scrape-with-rust): web scraping in Rust
- [compare-strings-in-golang](https://github.com/IPRoyal/compare-strings-in-golang): seven ways to compare strings in Go, and when each one fits
- [vba-web-scraping](https://github.com/IPRoyal/vba-web-scraping): pulling web data into Excel with VBA

## Get in touch

Questions about a repo? Open an issue on it. For your account or an order, write to support@iproyal.com or look through the [Help Center](https://help.iproyal.com/en/). If you'd like to talk proxies with other users, join our [Discord community](https://discord.com/invite/SUA5yjpnZQ).
