# Cheap Web Scrapers & Data Tools (no code)

A curated list of **40 ready-to-use scrapers and data tools** that run on [Apify](https://apify.com/gosoul9). No code, no proxies to manage, pay only for results (most cost **$0.15 to $3 per 1,000 results**, and the Apify free plan covers small jobs).

Each tool exports to **Excel, CSV, JSON or Google Sheets**, works with **Make, Zapier and n8n**, has an **API**, and can be used by **AI agents** through the Apify MCP server.

## 📧 Leads & companies

| Tool | What it does |
|---|---|
| [Company Website Finder](https://apify.com/gosoul9/company-website-finder) | Company name in, official website out |
| [Company Email Finder](https://apify.com/gosoul9/company-email-finder) | Find and guess professional emails of a company |
| [Website Contact Scraper](https://apify.com/gosoul9/website-contact-scraper) | Emails, phones and social links from any website |
| [Phone Number Validator](https://apify.com/gosoul9/phone-number-validator) | Check, format and identify phone numbers |
| [French Company Search](https://apify.com/gosoul9/french-company-search) | SIREN/SIRET, address and data of French companies |
| [EU VAT Validator](https://apify.com/gosoul9/eu-vat-validator) | Check EU VAT numbers with VIES |
| [US Healthcare Provider Search](https://apify.com/gosoul9/us-healthcare-provider-search) | Doctors, dentists and clinics from the NPI registry |
| [EU Public Tenders Scraper](https://apify.com/gosoul9/eu-public-tenders-scraper) | Public procurement notices from TED |
| [Startup Jobs Scraper](https://apify.com/gosoul9/startup-jobs-scraper) | Job offers from Greenhouse, Lever and Ashby career pages |
| [European Company Registry Search](https://apify.com/gosoul9/european-company-registry) | Official company records from Norway, Finland, Czechia, Switzerland and Denmark |

## 🌐 Websites, domains & SEO

| Tool | What it does |
|---|---|
| [Email Domain Health Checker](https://apify.com/gosoul9/email-domain-health-checker) | SPF, DKIM, DMARC and blacklists, score /100 |
| [Website Compliance Audit](https://apify.com/gosoul9/website-compliance-audit) | GDPR & cookies, accessibility basics, SSL and security headers |
| [Website Change Monitor](https://apify.com/gosoul9/website-change-monitor) | Get told what changed on any page since the last run |
| [Domain Availability Checker](https://apify.com/gosoul9/domain-availability-checker) | Free domains in bulk + name ideas |
| [WHOIS Domain Lookup](https://apify.com/gosoul9/whois-domain-lookup) | Domain age, registrar and expiry date |
| [Website Technology Detector](https://apify.com/gosoul9/website-technology-detector) | The tech stack of any website |
| [Website Logo Finder](https://apify.com/gosoul9/website-logo-finder) | Logo and favicon of any website |
| [SEO Audit & Broken Link Checker](https://apify.com/gosoul9/seo-audit-broken-link-checker) | Broken links and SEO issues |
| [Sitemap URL Extractor](https://apify.com/gosoul9/sitemap-url-extractor) | Every URL of a website from its sitemaps |
| [AI Readiness & GEO Audit](https://apify.com/gosoul9/ai-readiness-audit) | Is a website visible in ChatGPT and AI search? |
| [Keyword Suggestions Research](https://apify.com/gosoul9/keyword-suggestions-research) | Keyword ideas from Google, YouTube, Amazon and Bing |
| [ASO & SEO Keyword Analyzer](https://apify.com/gosoul9/keyword-analyzer-aso-seo) | Keywords of any app or page with popularity and difficulty |
| [llms.txt Generator](https://apify.com/gosoul9/llms-txt-generator) | Create the llms.txt file of any website for ChatGPT, Claude and Perplexity |
| [SEO Meta Tags Extractor](https://apify.com/gosoul9/seo-meta-tags-extractor) | Title, description, canonical, Open Graph, Schema.org and SEO issues of any page |

## 🛒 E-commerce & apps

| Tool | What it does |
|---|---|
| [Shopify Store Scraper & Price Tracker](https://apify.com/gosoul9/shopify-store-scraper) | All products, prices, stock + price-drop tracking |
| [App Store Reviews Scraper](https://apify.com/gosoul9/app-store-reviews-scraper) | Reviews and ratings of iPhone apps |
| [Google Play Reviews Scraper](https://apify.com/gosoul9/google-play-reviews-scraper) | Reviews and ratings of Android apps |
| [Google Play Reviews Analyzer](https://apify.com/gosoul9/google-play-reviews-analyzer) | Report per app: rating, % negative, top complaints, rating by version |
| [VS Code Extensions Scraper](https://apify.com/gosoul9/vscode-extensions-scraper) | VS Code and Open VSX extensions with installs and ratings |
| [Edge Add-ons Scraper](https://apify.com/gosoul9/edge-addons-scraper) | Microsoft Edge extensions with users and ratings |
| [Craigslist Scraper](https://apify.com/gosoul9/craigslist-scraper) | Listings with price, city and details |

## 📰 Social, news & content

| Tool | What it does |
|---|---|
| [Brand Mention Monitor](https://apify.com/gosoul9/brand-mention-monitor) | Mentions of a brand on News, HN, Bluesky, Substack, YouTube, Telegram, RSS |
| [YouTube Channel Scraper](https://apify.com/gosoul9/youtube-channel-scraper) | Videos, Shorts, views, likes and subscribers |
| [Telegram Channel Scraper](https://apify.com/gosoul9/telegram-channel-scraper) | Posts, views and reactions of public channels |
| [Bluesky Scraper](https://apify.com/gosoul9/bluesky-scraper-posts-profiles) | Posts and profiles from Bluesky |
| [Substack Scraper](https://apify.com/gosoul9/substack-scraper) | Posts, likes and comments of any newsletter |
| [Newsletter Scraper (Beehiiv, Ghost, RSS)](https://apify.com/gosoul9/newsletter-scraper-beehiiv-ghost) | Posts of any Beehiiv or Ghost newsletter, with date, author and tags |
| [Hacker News Scraper](https://apify.com/gosoul9/hacker-news-scraper) | Stories, comments and search on Hacker News |
| [Google News Scraper](https://apify.com/gosoul9/google-news-scraper-cheap) | News articles for any keyword |
| [PDF & Image to Text (OCR)](https://apify.com/gosoul9/pdf-image-to-text-ocr) | Extract text from PDFs and images |

## Use from code (optional)

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("gosoul9/email-domain-health-checker").call(run_input={"domains": ["example.com"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["domain"], item["score"], item["issues"])
```

Missing a tool? Open an issue.
