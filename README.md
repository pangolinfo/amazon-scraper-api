English | [简体中文](README.zh-CN.md)

# Pangolinfo Amazon Scraper API — Real-Time Structured JSON & Markdown

![Pangolinfo Amazon Scraper API Overview](assets/amazon-scraper-api-banner.jpg)

[![API Status](https://img.shields.io/badge/API-Online-16233B)](https://docs.pangolinfo.com/en-index)
[![SLA](https://img.shields.io/badge/Published%20SLA-99%25-16233B)](https://www.pangolinfo.com/amazon-scraper-benchmarks-sla/)
[![Free Tier](https://img.shields.io/badge/Free%20Tier-60%20Credits%2Fmo-FF9900)](https://tool.pangolinfo.com/)
[![G2 Rating](https://img.shields.io/badge/G2-4.8%2F5-16233B)](https://www.g2.com/products/pangolinfo-amazon-scraper-api/reviews)
[![License: MIT](https://img.shields.io/badge/License-MIT-45536B)](LICENSE)

**Pangolinfo Amazon Scraper API** delivers real-time structured **JSON**, **Markdown**, and **Raw HTML** from public Amazon product, search, Best Sellers, New Releases, seller offer, and review pages—without maintaining proxy pools, headless browsers, or brittle DOM parsers.

- **Free Sandbox:** [Get 60 Free Credits/month on Pangolinfo Console](https://tool.pangolinfo.com/) (no credit card required)
- **Enterprise PoC:** [Request 5,000–10,000 Free PoC Credits via WhatsApp](https://wa.me/8618823344353?text=Hi%20Pangolinfo%2C%20I%27d%20like%20to%20know%20more%20about%20your%20API.) or email `charon@pangolinfo.com`
- **Core Product Suite:** [Amazon Scraper API](https://www.pangolinfo.com/amazon-scraper-api/) · [Amazon Reviews API](https://www.pangolinfo.com/amazon-review-api/) · [Google AI Overview SERP API](https://www.pangolinfo.com/ai-overview-serp-api/) · [Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/) · [VOC Insight MCP](https://www.pangolinfo.com/voc-insight-mcp/)
- **Open-Source Benchmark Suite:** Test any Amazon scraper objectively with our MIT-licensed BYOK harness at [`pangolinfo/amazon-scraping-benchmarks`](https://github.com/pangolinfo/amazon-scraping-benchmarks)

---

## System Architecture

```mermaid
flowchart LR
    A["Client App / AI Agent\nPython · Node.js · Go · MCP"] -->|"POST /api/v1/scrape\n(URL + parserName + ZIP)"| B["Pangolinfo Core Engine\nGeo-Targeted Rendering\nAdaptive DOM Parsers · 99% SLA"]
    B --> C["Structured Output\nJSON · Low-Token Markdown · Raw HTML"]
    C --> D["SaaS & Price Monitoring\nBuy Box · BSR · Ad Share-of-Voice"]
    C --> E["VOC & Review Pipelines\nSentiment · Aspect Clustering"]
    C --> F["AI Agents & RAG\nClaude Code · Cursor · Dify · n8n"]
```

---

## Why Engineering Teams Choose Pangolinfo

- **Adaptive Parsing Maintained for You:** Adapters track Amazon layout and DOM changes continuously so your downstream pipelines do not break on silent selector shifts.
- **Published Reliability Benchmarks:** **99% overall SLA** on public Amazon pages and **90%+ Sponsored Product (SP) ad capture rate**.
- **ZIP-Code Geo-Targeting:** Pass delivery postal codes (`zipcode`) to capture accurate regional pricing, Buy Box ownership, and stock availability.
- **Public-Page-Only Compliance:** Collects publicly visible marketplace pages only—**no Seller Central authorization, no account credentials, and no personal PII required**.
- **Trusted in Production:** Used by global engineering, SaaS, and e-commerce brand teams including **Apify**, **AfterShip**, **PLAUD AI**, **Aqara**, **Aosom**, and **Ai Palette**. Verified on [G2 (4.8/5)](https://www.g2.com/products/pangolinfo-amazon-scraper-api/reviews), [Capterra](https://www.capterra.com/p/10160170/Scraper-API/), [GetApp](https://www.getapp.com/all-software/a/scraper-api-2/), and [Software Advice](https://www.softwareadvice.com/product/672867-Scraper-API/).

---

## Choose Your Path: Open-Source Parser vs. Hosted API

```mermaid
flowchart TD
    Q["What do you need today?"] -->|"Already have saved Amazon HTML files\nand want a local Go parsing reference"| OS["Use Open-Source Parser in This Repo\n(parsermgr/amazon · Go · MIT)"]
    Q -->|"Need live Amazon data at scale\nwithout managing proxies or DOM breaks"| API["Use Pangolinfo Hosted API\n(60 Free Credits/mo · 99% SLA)"]
    API -->|"Custom app / SaaS backend"| REST["REST API\nPOST /api/v1/scrape"]
    API -->|"Claude Code / Cursor / Dify"| MCP["Native MCP Servers & Skills\nAmazon Data MCP · VOC Insight MCP"]
```

| Capability | Open-Source Parser (This Repo) | Hosted API (Free Plan) | Hosted API (Paid / Enterprise) |
|---|---|---|---|
| **Data Fetching & Proxies** | Local HTML files only (BYO fetcher) | Fully managed | Fully managed + dedicated async queues |
| **Quota** | Local parsing, unlimited | **60 Free Credits/month** (no card) | Flexible credit packs + **5,000–10,000 PoC Credits** |
| **Coverage** | Keyword search HTML (US/UK/DE/FR/CA) | All public Amazon pages (ASIN, SERP, BSR, Reviews, Offers) | All public Amazon pages + Multi-Retailer + Google AI Overview |
| **SP Ad Capture & SLA** | Self-maintained | **99% SLA** · **90%+ SP ad capture** | **99% SLA** · **90%+ SP ad capture** |
| **Output Formats** | Go structs (`model.AmzProduct`) | JSON, Markdown, Raw HTML | JSON, Markdown, Raw HTML, Webhooks |
| **Support** | GitHub Issues (Community) | Official email support (`<24h`) | Priority engineering support & custom parsers |

---

## Supported Amazon Data & Endpoints

| Page Type | `parserName` | Key Structured Fields |
|---|---|---|
| **Product Detail (ASIN)** | `amzProductDetail` | ASIN, title, brand, price, currency, Buy Box seller, stock, rating, review count, BSR, category, bullets, images, variants |
| **Keyword Search (SERP)** | `amzKeyword` | Organic rank, Sponsored Product (SP) ad flag & position, ASIN, title, price, rating, Prime badge, sales badge, next-page URL |
| **Customer Reviews (VOC)** | `amzReviewV2` | Review ID, star rating, verified purchase flag, title, body, review date, variant attributes, helpful votes ([Amazon Reviews API](https://www.pangolinfo.com/amazon-review-api/)) |
| **Best Sellers & New Releases** | `amzBestSellers` / `amzNewReleases` | Category rank, ASIN, title, price, rating, review count, movement signals |
| **Category & Seller Listings** | `amzProductOfCategory` / `amzProductOfSeller` | Storefront catalog, seller offers, pagination metadata |

---

## Quick Start

### 1. Run the Hosted Scraper API (Python)

1. Sign up at [tool.pangolinfo.com](https://tool.pangolinfo.com/) to claim **60 Free Credits/month** (no credit card required).
2. Exchange your account credentials for a bearer token via `POST https://scrapeapi.pangolinfo.com/api/v1/auth` ([Authentication Docs](https://docs.pangolinfo.com/en-api-reference/authApi/authApi)). See [`examples/python/get_amazon_product_sync.py`](examples/python/get_amazon_product_sync.py) for the full auth + scrape flow.
3. Send a structured scrape request:

```python
import json
import requests

# Obtain token from POST https://scrapeapi.pangolinfo.com/api/v1/auth
TOKEN = "your_token_here"

def get_amazon_product(asin: str, zipcode: str = "10001") -> dict:
    url = "https://scrapeapi.pangolinfo.com/api/v1/scrape"
    headers = {
        "Authorization": f"Bearer {TOKEN}",
        "Content-Type": "application/json",
    }
    payload = {
        "url": f"https://www.amazon.com/dp/{asin}",
        "parserName": "amzProductDetail",
        "format": "json",
        "bizContext": {"zipcode": zipcode},
    }
    response = requests.post(url, headers=headers, json=payload, timeout=30)
    response.raise_for_status()
    return response.json()

if __name__ == "__main__":
    result = get_amazon_product("B0DYTF8L2W")
    print(json.dumps(result, indent=2, ensure_ascii=False))
```

#### Sample Structured JSON Output (Excerpt)

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "json": [
      {
        "asin": "B0DYTF8L2W",
        "title": "Sample Product Title",
        "price": 199.99,
        "currency": "USD",
        "buyBoxSeller": "Amazon.com",
        "availability": "In Stock",
        "rating": 4.6,
        "reviewCount": 4821,
        "bsrRank": 14,
        "zipcode": "10001"
      }
    ]
  }
}
```

### 2. Node.js Example

```javascript
const axios = require("axios");

class PangolinfoClient {
  constructor(token) {
    this.token = token;
    this.baseURL = "https://scrapeapi.pangolinfo.com/api/v1/scrape";
  }

  async getAmazonProduct(asin, zipcode = "10001") {
    const payload = {
      url: `https://www.amazon.com/dp/${asin}`,
      parserName: "amzProductDetail",
      format: "json",
      bizContext: { zipcode },
    };

    const response = await axios.post(this.baseURL, payload, {
      headers: {
        Authorization: `Bearer ${this.token}`,
        "Content-Type": "application/json",
      },
    });

    return response.data;
  }
}

const client = new PangolinfoClient("your_token");
client.getAmazonProduct("B0DYTF8L2W").then(console.log).catch(console.error);
```

`format` accepts `json`, `rawHtml`, or `markdown`. Full parameter reference is in the [Amazon Scraper API Documentation](https://docs.pangolinfo.com/en-api-reference/amazonApi/amazonScrapeAPI).

### 3. Run the Open-Source Go Keyword Parser (Local HTML)

This repository includes an open-source Go parser (`parsermgr/amazon`) for **Amazon keyword search result HTML** across US, UK, DE, FR, and CA regions. It parses local HTML files only (no network requests or proxies included).

```bash
git clone https://github.com/pangolinfo/amazon-scraper-api.git
cd amazon-scraper-api

go mod tidy
go test ./parsermgr/
```

Parsed fields per product (`model.AmzProduct`): `ASIN`, `title`, `price`, `star`, `rating`, `image`, `sales`, `Prime`, and `sponsored`. The page object (`model.AmzKeywordModel`) also returns the `keyword`, `page index`, and `next-page URL`.

---

## Plans, Contact & Direct Support

- **Self-Serve Free Plan:** [Sign up at tool.pangolinfo.com](https://tool.pangolinfo.com/) — **60 Free Credits/month**, no credit card required.
- **Enterprise PoC & Custom Throughput:** Request **5,000–10,000 Free PoC Credits**, dedicated async queues, or custom parser fields:
  - **WhatsApp (Direct Click):** [Chat with Pangolinfo on WhatsApp](https://wa.me/8618823344353?text=Hi%20Pangolinfo%2C%20I%27d%20like%20to%20know%20more%20about%20your%20API.)
  - **Technical Support:** `support@pangolinfo.com` (response within 24 hours)
  - **Business & Enterprise Sales:** `charon@pangolinfo.com`
- **Pricing & Billing Plans:** [www.pangolinfo.com/pricing](https://www.pangolinfo.com/pricing/) · [Billing Docs](https://docs.pangolinfo.com/en-help-center/amz-billing-subscription/basePlans)

---

## Ecosystem & Related Open-Source Repositories

- **AI Agents & MCP Servers:** [`pangolinfo/pangolinfo-mcp`](https://github.com/pangolinfo/pangolinfo-mcp) · [`pangolinfo/pangolinfo-review-mining-mcp`](https://github.com/pangolinfo/pangolinfo-review-mining-mcp) · [`pangolinfo/voc-insight`](https://github.com/pangolinfo/voc-insight)
- **Benchmarking & Cost Analysis:** [`pangolinfo/amazon-scraping-benchmarks`](https://github.com/pangolinfo/amazon-scraping-benchmarks) · [In-House Web Scraping TCO Analysis](https://www.pangolinfo.com/in-house-web-scraping-cost-analysis/)
- **Workflow Integrations:** [`pangolinfo/n8n-nodes-pangolinfo`](https://github.com/pangolinfo/n8n-nodes-pangolinfo) · [`pangolinfo/dify-pangolinfo-tools`](https://github.com/pangolinfo/dify-pangolinfo-tools) · [`pangolinfo/pangolinfo-apify-actors`](https://github.com/pangolinfo/pangolinfo-apify-actors)

---

## Contributing & License

Pull requests for parser bug fixes, additional Amazon regional adapters, tests, and SDK examples are welcome:

1. Fork this repository and create a feature branch (`git checkout -b feature/your-change`)
2. Run `go test ./parsermgr/` to verify parser tests pass
3. Open a pull request with a concise description

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=pangolinfo/amazon-scraper-api&type=Date)](https://star-history.com/#pangolinfo/amazon-scraper-api&Date)

Built by **PANGOLIN INFO TECH PTE. LTD.** (Singapore, founded 2022). Released under the [MIT License](LICENSE).
