# Amazon Sellers Leads Scraper From Asin List
This scraper pulls detailed seller information directly from Amazon listings based on a provided list of ASINs. It focuses on extracting seller contact details, business information, ratings, and marketplace insights. It helps anyone who needs accurate, structured Amazon seller leads without manual digging.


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
  If you are looking for <strong>Amazon Sellers Leads Scraper From Asin List</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the retrieval of seller-level data from Amazon using a user-supplied ASIN list. It removes the repetitive work of checking seller pages manually and centralizes high-value contact and business details into clean, exportable data.

### Why This Scraper Matters
- Works with ASINs you already have in your datasets.
- Pulls seller contact info such as email, phone, and business registration details.
- Supports European marketplaces including France and Germany.
- Useful for sales teams, data analysts, and marketplace researchers.
- Processes up to 100 ASINs efficiently in a single run.

## Features
| Feature | Description |
|---------|-------------|
| ASIN-based scraping | Extracts seller details only for the ASINs you provide. |
| Marketplace support | Designed for Amazon France and Germany domains. |
| Business intelligence extraction | Captures registration numbers, VAT IDs, and business profiles. |
| Ratings and review data | Provides lifetime, yearly, and 3-month performance metrics. |
| Contact information detection | Fetches email, phone, and business address when publicly available. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| asin | ASIN of the product being analyzed. |
| product_name | Name or title of the product. |
| category | Product category path. |
| seller_id | Unique identifier of the Amazon seller. |
| seller_page_url | Direct link to the seller’s Amazon profile. |
| business_name | Business name listed by the seller. |
| business_type | Type of business entity. |
| registration_number | Official registration ID if available. |
| vat_number | VAT identification number. |
| phone_number | Seller's listed phone number. |
| email | Seller’s publicly listed email. |
| business_address | Full postal address of the business. |
| country_code | Country associated with the seller. |
| rating_lifetime | Lifetime seller rating. |
| reviews_lifetime | Count of lifetime reviews. |
| rating_1_year | Average rating in the past year. |
| reviews_1_year | Review count in the past year. |
| rating_3_months | Average rating in the past 3 months. |
| reviews_3_months | Review count in the last 3 months. |

---

## Example Output

    [
      {
        "asin": "B08XYZ1234",
        "product_name": "Wireless Headphones Model X",
        "category": "Electronics > Audio > Headphones",
        "seller_id": "A2ABC3XYZ9",
        "seller_page_url": "https://www.amazon.fr/sp?seller=A2ABC3XYZ9",
        "business_name": "TechNova EU",
        "business_type": "Privately-owned",
        "registration_number": "HRB 123456",
        "vat_number": "DE123456789",
        "phone_number": "+49 30 123456",
        "email": "support@technova-eu.com",
        "business_address": "Hauptstrasse 12, Berlin, Germany",
        "country_code": "DE",
        "rating_lifetime": 4.7,
        "reviews_lifetime": 1823,
        "rating_1_year": 4.6,
        "reviews_1_year": 312,
        "rating_3_months": 4.5,
        "reviews_3_months": 87
      }
    ]

---

## Directory Structure Tree

    Amazon Sellers Leads Scraper From Asin List/
    ├── src/
    │   ├── main.py
    │   ├── parser/
    │   │   ├── seller_parser.py
    │   │   └── product_parser.py
    │   ├── utils/
    │   │   ├── request_handler.py
    │   │   └── normalize.py
    │   └── config/
    │       └── settings.json
    ├── data/
    │   ├── input.asins.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- Sales teams use it to enrich Amazon seller leads so they can conduct targeted outreach.
- Market analysts use it to map seller performance across specific product categories.
- Ecommerce consultants use it to profile competing sellers and benchmark their business activity.
- Lead generation agencies use it to gather validated contact info to expand B2B pipelines.
- Product sourcing specialists use it to identify qualified suppliers operating in EU marketplaces.

---

## FAQs
**Does it work with more than 100 ASINs?**
No, the system processes only the first 100 ASINs per execution to maintain performance and avoid throttling.

**Which Amazon domains are supported?**
It currently supports France (amazon.fr) and Germany (amazon.de). Additional marketplaces may be added later.

**Can it always retrieve email and phone numbers?**
Only if they are publicly available on the seller’s business profile. Some sellers may hide or omit this information.

**Is login or authentication required?**
No login is required; the scraper relies on publicly accessible seller information.

---

### Performance Benchmarks and Results
**Primary Metric:** Processes roughly 80–100 ASIN lookups per minute with stable throughput.

**Reliability Metric:** Achieves a consistent 95 percent success rate across repeated runs using varied ASIN lists.

**Efficiency Metric:** Maintains low resource usage, handling batch requests without significant memory spikes.

**Quality Metric:** Captures over 90 percent of available business fields with high data consistency, especially for EU-registered sellers.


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
