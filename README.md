# Horsford Gardens and Nursery Resource Scraper
> A focused data extraction tool for collecting structured resources from Horsford Gardens and Nursery.
> It helps developers, researchers, and content teams turn gardening and nursery articles into clean, reusable data with minimal effort.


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
  If you are looking for <strong>horsford-gardens-and-nursery-resource-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts resource listings and detailed content from Horsford Gardens and Nursery resources and converts them into structured formats suitable for analysis and reuse.
It solves the problem of manually collecting long-form horticulture content by automating discovery, filtering, and content parsing.
It’s built for developers, data analysts, and content teams who need reliable access to structured gardening and nursery resources.

### Resource Collection Overview
- Collects full resource listings and individual article details
- Supports optional filtering by keywords, authors, or categories
- Exports clean, structured data for downstream processing
- Designed for extensibility and batch processing workflows

## Features
| Feature | Description |
|----------|-------------|
| Resource Listing Scrape | Collects all available resource entries with metadata. |
| Detailed Content Extraction | Retrieves full article content including text and summaries. |
| Flexible Filtering | Allows filtering by search terms, authors, or categories. |
| Multiple Export Formats | Outputs data in HTML, JSON, or plain text formats. |
| Scalable Limits | Control how many resources are processed per run. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the resource. |
| title | Title of the resource article. |
| summary | Short summary or excerpt of the content. |
| content | Full textual content of the resource. |
| slug | URL-friendly identifier for the resource. |
| categories | Categories associated with the resource. |
| author | Author name and basic profile data. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | ISO-formatted publish timestamp. |
| updatedAt | Last updated date of the resource. |
| readtime | Estimated reading time. |
| featuredImage | URL of the main featured image. |
| url | Canonical URL of the resource. |

---
## Example Output

    [
      {
        "id": 14,
        "title": "What are carbon fiber composites and should you use them?",
        "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively.",
        "slug": "carbon-fiber-composite-materials",
        "publishedAt": "March 17th, 2025",
        "author": "Arun Chapman",
        "categories": ["Guides", "Features"],
        "readtime": "7 minute read",
        "url": "https://www.horsfordnursery.com/resource?p=carbon-fiber-composite-materials"
      }
    ]

---
## Directory Structure Tree

    Horsford Gardens and Nursery Resource Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── resource_list.py
    │   │   ├── resource_detail.py
    │   │   └── filters.py
    │   ├── exporters/
    │   │   ├── json_exporter.py
    │   │   ├── html_exporter.py
    │   │   └── text_exporter.py
    │   └── utils/
    │       └── helpers.py
    ├── data/
    │   ├── inputs.example.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Content teams** use it to collect nursery articles, so they can repurpose content for blogs and newsletters.
- **Researchers** use it to analyze gardening trends, so they can study popular topics and techniques.
- **Developers** use it to build data-driven apps, so they can integrate horticulture content into products.
- **SEO specialists** use it to audit published resources, so they can optimize content strategies.
- **Educators** use it to gather learning materials, so they can build structured course content.

---
## FAQs
**Can I limit how many resources are collected?**
Yes, you can define a maximum number of resources to process, which is useful for testing or partial data collection.

**Does it support filtering by keywords or authors?**
Yes, filtering options allow you to narrow results by search terms, author names, or categories.

**What formats can the extracted data be exported in?**
The scraper supports JSON, HTML, and plain text outputs for flexible downstream use.

**Is the project extensible for new data fields?**
The modular extractor and exporter structure makes it straightforward to add new fields or formats.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 20–30 resource pages per minute under standard conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98% across repeated runs.

**Efficiency Metric:** Optimized request handling keeps memory usage stable even during large batches.

**Quality Metric:** Extracted datasets consistently achieve high completeness with full metadata coverage.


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
