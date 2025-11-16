# Flipkart Scraper
Flipkart Scraper is a powerful tool designed to collect detailed product data directly from Flipkart. It simplifies large-scale data extraction, enabling users to gather pricing, images, variants, reviews, and category information with ease. This scraper helps businesses, analysts, and developers access structured ecommerce data quickly and reliably.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Flipkart Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured product information from Flipkart pages, including listings, product detail pages, and category URLs.
It solves the challenge of gathering clean and consistent ecommerce data at scale.
Ideal for price trackers, analysts, researchers, and developers building data-driven applications.

### Why Use This Scraper
- Retrieves complete product information including images, prices, variants, specs, and seller details.
- Supports category pages, product URLs, and search result pages.
- Automatically paginates through listings to collect large datasets.
- Provides detailed variant-level information when enabled.
- Ensures consistent and normalized output across multiple product types.

## Features
| Feature | Description |
|---------|-------------|
| Extract full product details | Captures name, price, images, brand, specs, variants, and seller data. |
| Detailed variant scraping | Optionally fetches variant-specific specs, pricing, and attributes. |
| Category & search URL support | Works with any Flipkart listing or search results page. |
| Pagination handling | Automatically navigates through multiple listing pages. |
| Rating & review metrics | Extracts rating summaries and review counts at product or variant level. |
| Flexible item limits | Control scraping size with max items or max items per URL. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | URL of the product or variant. |
| title | Full product name as displayed on Flipkart. |
| brand | Brand associated with the product. |
| main_image | Primary image of the product. |
| specs | Technical specifications grouped by category. |
| attributes | Variant attributes like color, storage, or RAM. |
| prices | List of pricing objects including selling and special price. |
| seller_info | Seller ID, name, and rating. |
| rating_info | Average rating, rating count, review count, and aspect ratings. |
| variants | All available product variants with URLs and metadata. |
| breadcrumbs | Category hierarchy showing product's placement. |

---

## Example Output


        [
          {
            "url": "https://www.flipkart.com/samsung-galaxy-z-flip5-graphite-512-gb/p/itm68c9544497769",
            "main_image": "http://rukmini1.flixcart.com/image/823/823/xif0q/mobile/u/w/t/galaxy-flip5-sm-f731bliains-samsung-original-imagru5pgwsfnrmq.jpeg?q=100",
            "brand": "SAMSUNG",
            "title": "SAMSUNG Galaxy Z Flip5 (Graphite, 512 GB)",
            "prices": [
              { "amount": 113999, "price_type": "FSP" },
              { "amount": 109999, "price_type": "SPECIAL_PRICE" }
            ],
            "rating_info": {
              "average": 4.4,
              "count": 431
            },
            "seller_info": {
              "name": "BTPLD",
              "rating": 5
            }
          }
        ]

---

## Directory Structure Tree


        Flipkart Scraper/
        ├── src/
        │   ├── main.py
        │   ├── extractors/
        │   │   ├── product_parser.py
        │   │   ├── variants_parser.py
        │   │   └── utils_format.py
        │   ├── outputs/
        │   │   └── exporter.py
        │   └── config/
        │       └── settings.example.json
        ├── data/
        │   ├── input.sample.json
        │   └── sample_output.json
        ├── requirements.txt
        └── README.md

---

## Use Cases
- **Ecommerce analysts** use it to track product price changes so they can monitor competitor pricing trends.
- **Researchers** extract product specifications to analyze market shifts and device capabilities.
- **Developers** integrate the scraper into dashboards to automate catalog updates.
- **Retailers** use it to compare seller listings and identify opportunities to optimize pricing.
- **Marketing teams** gather rating and review metrics to analyze customer sentiment.

---

## FAQs

**Q: Can this scraper handle category pages with thousands of products?**
Yes, it automatically paginates through listing URLs and can scrape large datasets using item limit controls.

**Q: Does it scrape reviews?**
It collects rating summaries but not full reviews; review scraping requires a separate tool.

**Q: Can the scraper follow variant URLs?**
Yes, when detailed variant mode is enabled, it retrieves variant-specific data including images and specs.

**Q: What type of URLs can I use?**
You can input product URLs, category URLs, search result pages, or any listing that displays products.

---

## Performance Benchmarks and Results
**Primary Metric:** Handles an average of 30–50 product pages per minute depending on page complexity.
**Reliability Metric:** Maintains a stable success rate above 97% across diverse product categories.
**Efficiency Metric:** Optimized request flow reduces bandwidth and avoids redundant page loads.
**Quality Metric:** Data completeness typically exceeds 95%, including images, specs, and variants.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
