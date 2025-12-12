# Amazon Today's Deals Scraper
> Amazon Today's Deals Scraper collects live deal listings with pricing, discounts, and timing data from Amazon’s daily deals section.
> It helps sellers, analysts, and deal hunters track price changes, identify savings, and monitor time-limited offers efficiently.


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
  If you are looking for <strong>amazon-today-s-deals-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured deal data from Amazon’s Today’s Deals page, focusing on pricing history, discounts, and deal availability.
It solves the challenge of manually tracking changing deals by providing clean, ready-to-use data.
It is designed for e-commerce professionals, analysts, and developers who need reliable deal intelligence.

### Deal Monitoring & Price Intelligence
- Captures both original and discounted prices for comparison
- Tracks savings amounts and percentage discounts
- Records deal start and end times for urgency analysis
- Outputs structured data suitable for analytics pipelines
- Supports large-scale deal monitoring workflows

## Features
| Feature | Description |
|----------|-------------|
| Comprehensive deal extraction | Collects titles, prices, discounts, images, and product links. |
| Price comparison | Tracks previous vs current prices to measure real savings. |
| Discount analytics | Calculates savings amount and percentage automatically. |
| Time-bound deal tracking | Includes deal start, end, and availability state. |
| Structured output | Provides clean JSON-ready data for analysis and storage. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| asin | Unique Amazon product identifier. |
| title | Product title as displayed in deals. |
| basisPrice | Original price before discount. |
| priceToPay | Current discounted deal price. |
| currency | Currency code for pricing values. |
| savingsAmount | Absolute amount saved. |
| savingsPercentageValue | Discount percentage applied. |
| link | Direct product URL. |
| image | Main product image URL. |
| dealStartTime | Deal start timestamp. |
| dealEndTime | Deal end timestamp. |
| dealState | Current availability status of the deal. |

---
## Example Output

    [
          {
            "asin": "B0BCPFV4DN",
            "basisPrice": 69.99,
            "priceToPay": 44.99,
            "currency": "USD",
            "savingsAmount": 25,
            "savingsPercentageValue": 36,
            "title": "ANRABESS Women's Open Front Knit Lightweight Cardigan Casual Long Coatigan Sweater Lady Jacket Coat 2025 Fall Outerwear",
            "link": "https://www.amazon.com/ANRABESS-Womens-Cardigan-Sweater-715heise-S/dp/B0BCPFV4DN",
            "dealStartTime": "2025-02-17T08:00:00.000Z",
            "dealEndTime": "2025-02-24T07:45:00.000Z",
            "dealState": "AVAILABLE",
            "image": "https://m.media-amazon.com/images/I/818awhyJBAL.jpg"
          }
        ]

---
## Directory Structure Tree

    Amazon Today's Deals Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper.py
    │   ├── parsers/
    │   │   └── deals_parser.py
    │   ├── models/
    │   │   └── deal_schema.py
    │   └── utils/
    │       └── time_utils.py
    ├── data/
    │   ├── sample_output.json
    │   └── cache/
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce sellers** use it to monitor competing deals, so they can adjust pricing strategies quickly.
- **Market analysts** use it to study discount trends, so they can identify seasonal patterns.
- **Deal aggregators** use it to surface high-value offers, so they can attract deal-seeking users.
- **Price comparison platforms** use it to enrich listings, so customers see real savings data.
- **Individual shoppers** use it to track favorite products, so they never miss a discount.

---
## FAQs
**Does it track historical prices over time?**
The output includes both original and discounted prices per run, which can be stored over time to build historical price datasets.

**Can it handle multiple deals in one run?**
Yes, it is designed to collect all available deals from the Today’s Deals section in a single execution.

**Is the output suitable for analytics tools?**
The structured fields and consistent schema make it compatible with dashboards, spreadsheets, and data warehouses.

**Does it capture expired deals?**
Only active and available deals are captured, ensuring data relevance and accuracy.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of deal listings per run with consistent field completeness.

**Reliability Metric:** Maintains a high success rate across repeated executions with stable data structure.

**Efficiency Metric:** Optimized extraction minimizes processing time per deal.

**Quality Metric:** Pricing, discount, and timing fields are consistently populated for actionable insights.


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
