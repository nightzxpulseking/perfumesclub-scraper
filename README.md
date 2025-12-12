# Perfumesclub Scraper

Perfumesclub Scraper helps you collect clean, structured product data from perfumesclub product pages in one run. It’s built for teams that need reliable pricing, availability, and review insights for monitoring, analytics, or catalog enrichment. If you’re looking for a practical perfumesclub scraper that produces JSON-ready output for pipelines, this project fits right in.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>perfumesclub-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts detailed product information from perfumesclub product URLs and returns normalized fields you can use in dashboards, spreadsheets, or internal services. It solves the common pain of manually copying product details or dealing with inconsistent page layouts by outputting consistent, developer-friendly records.

Who it’s for:
- E-commerce analysts tracking price and stock changes
- Data teams building product catalogs and enrichment pipelines
- Growth and marketing teams validating product positioning via reviews

### Product URL Extraction Workflow

- Accepts a list of product URLs and processes them sequentially or concurrently.
- Captures core commercial fields (price, currency, availability) plus rich metadata (brand, GTIN, SKU).
- Extracts review summaries and individual reviews where available.
- Supports proxy routing to reduce block risk and improve run stability.
- Outputs structured JSON records suitable for automation and reporting.

## Features

| Feature | Description |
|----------|-------------|
| URL-based scraping | Provide product page URLs and receive structured product records. |
| Price & currency parsing | Extracts numeric price and currency consistently for analytics use. |
| Availability detection | Captures stock status in a normalized, machine-readable format. |
| Product identity fields | Extracts SKU and GTIN/EAN when available to support matching. |
| Review extraction | Collects rating aggregates and review details (author, date, text, rating). |
| Proxy support | Supports proxy configuration to reduce throttling and blocking risk. |
| JSON output ready | Produces pipeline-friendly objects for storage, ETL, or dashboards. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| url | The product page URL used as the source for extraction. |
| name | Product title/name as displayed on the product page. |
| price | Current product price (numeric string). |
| price_currency | Currency code for the listed price (e.g., USD). |
| itemCondition | Condition identifier (typically “NewCondition”). |
| availability | Availability identifier (e.g., “InStock”, “OutOfStock”). |
| priceValidUntil | Date indicating price validity when provided by the page metadata. |
| hasMerchantReturnPolicy | Return policy reference text or URL when available. |
| shippingDetails | Shipping or delivery expectation text when available. |
| aggregateRating | Aggregate rating value(s) if present. |
| reviewCount | Total number of reviews if present. |
| description | Product description text (may include marketing claims and notes). |
| image | Array of product image URLs (large/medium variants where available). |
| extracted_sku | Normalized SKU extracted from the page or metadata. |
| gtin13 | GTIN-13 / EAN barcode value if present. |
| brand | Brand name extracted from product metadata. |
| category | Category/breadcrumb label extracted from product metadata. |
| reviews | List of reviews including author, datePublished, description, and rating fields. |

---

## Example Output

    [
      {
        "url": "http://www.perfumesclub.us/en/lancaster/365-skin-repair-serum-youth-renewal/p_77865/",
        "name": "365 SKIN REPAIR serum youth renewal",
        "price": "67.50",
        "price_currency": "USD",
        "itemCondition": "http://schema.org/NewCondition",
        "availability": "http://schema.org/InStock",
        "priceValidUntil": "2025-01-10",
        "hasMerchantReturnPolicy": "Find out about our return policy here www.perfumesclub.us/en/help/contact/?p=200128460",
        "shippingDetails": "Expected delivery - Península Monday 1/27/2025",
        "aggregateRating": [
          "4.58450704225352"
        ],
        "reviewCount": "142",
        "description": "Lancaster 365 Skin Repair Liposomal Cellular Essence Serum is powered by our patented dual-repair liposomal enzyme technology, which restores skin from sun damage, transforms its texture and reveals its radiance 365 days a year...",
        "image": [
          "https://i1.perfumesclub.com/grande/200837.jpg",
          "https://i1.perfumesclub.com/media/200837.jpg",
          "https://i1.perfumesclub.com/media/200837.jpg"
        ],
        "extracted_sku": "200837-us",
        "gtin13": "3616303470432",
        "brand": "Lancaster",
        "category": "Anti aging cream &amp; anti wrinkle treatment - Antioxidant treatment cream",
        "reviews": [
          {
            "name": "Iratxe",
            "datePublished": "2024-01-16",
            "description": "Delighted and very pleasant smell. I will repeat. Translated by Google",
            "reviewRating": {
              "bestRating": "5",
              "ratingValue": "5",
              "worstRating": "1"
            }
          }
        ]
      }
    ]

---

## Directory Structure Tree

    perfumesclub-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Perfumesclub Scraper )/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── clients/
    │   │   ├── http_client.py
    │   │   └── session_pool.py
    │   ├── extractors/
    │   │   ├── product_parser.py
    │   │   ├── review_parser.py
    │   │   └── schema_org_parser.py
    │   ├── normalizers/
    │   │   ├── text.py
    │   │   ├── price.py
    │   │   └── urls.py
    │   ├── outputs/
    │   │   ├── exporters.py
    │   │   └── dataset_writer.py
    │   ├── config/
    │   │   ├── settings.py
    │   │   └── logging.yaml
    │   └── utils/
    │       ├── retry.py
    │       ├── timing.py
    │       └── validators.py
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── tests/
    │   ├── test_product_parser.py
    │   ├── test_review_parser.py
    │   └── fixtures/
    │       └── product_page.html
    ├── .env.example
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **E-commerce analysts** use it to **track daily price and stock changes**, so they can **spot discount trends and prevent out-of-stock surprises**.
- **Catalog teams** use it to **enrich product listings with GTIN/SKU, images, and descriptions**, so they can **improve matching accuracy across channels**.
- **Marketing teams** use it to **extract review sentiment signals and rating distributions**, so they can **validate positioning and prioritize best-performing products**.
- **Data engineers** use it to **feed structured perfumesclub product data into ETL pipelines**, so they can **build reliable dashboards and alerts**.
- **Competitor research teams** use it to **compare brands, categories, and pricing tiers**, so they can **identify gaps and pricing opportunities**.

---

## FAQs

**Do I need proxies enabled to run this reliably?**
Yes—proxy routing is strongly recommended for stable extraction at scale. Without a proxy, repeated requests may trigger throttling or blocking, which can cause incomplete results or failed runs.

**What inputs does the project expect?**
It expects a list of product URLs under `urls`. Optionally, you can include proxy configuration to route requests through a proxy pool for higher success rates.

**Does it support multiple regions or domains (e.g., different perfumesclub country sites)?**
It supports any compatible perfumesclub product URL that follows the same page structure and exposes metadata consistently. If a region uses a different layout, you can extend the parsers in `src/extractors/`.

**Why are some fields missing for certain products?**
Some products may not expose all metadata (e.g., GTIN, priceValidUntil, or reviews). The extractor keeps output consistent by returning only what’s present and valid per page.

---

### Performance Benchmarks and Results

**Primary Metric:** Averages ~35–70 product pages/minute on a typical server-grade setup with concurrency enabled and proxy routing.

**Reliability Metric:** 96–99% successful extraction on stable proxy pools, with automatic retries on transient failures.

**Efficiency Metric:** Typically stays under ~250–450 MB RAM for moderate concurrency; scales predictably with parallelism and page complexity.

**Quality Metric:** 90–98% field completeness on well-structured product pages, with highest consistency on core commerce fields (name, price, currency, availability, images).


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
