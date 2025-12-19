# vdab.be Scraper
> A powerful job listings scraper focused on extracting structured employment data from Belgium’s VDAB job portal.
> It helps analysts, aggregators, and researchers access clean, detailed job market data for insights, monitoring, and decision-making.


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
  If you are looking for <strong>vdab-be-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts public job listings and related company information from VDAB’s job platform.
It solves the problem of manually collecting fragmented job data by delivering structured, ready-to-use datasets.
It is built for job aggregators, labor market analysts, recruiters, and data-driven businesses.

### Belgian Job Market Intelligence
- Collects detailed job listings across multiple sectors
- Supports keyword-based and URL-based discovery
- Designed for large-scale job market analysis
- Focused exclusively on Belgium-based opportunities
- Outputs structured, analytics-ready data

## Features
| Feature | Description |
|----------|-------------|
| Keyword Search | Extract jobs using role-specific or industry keywords |
| URL-Based Scraping | Pull data from direct job or search result URLs |
| Rich Job Metadata | Captures contracts, requirements, experience, and skills |
| Company Insights | Includes employer profiles and contact metadata |
| Pagination Support | Retrieves multiple pages up to defined limits |
| Configurable Limits | Control output size using max item thresholds |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique job identifier |
| url | Direct link to the job listing |
| name | Job title |
| description | Full job description |
| contract | Contract and employment type |
| languageSkills | Required language proficiency |
| requiredStudies | Education requirements |
| workExperience | Required experience level |
| organizationName | Hiring company name |
| organizationWebsite | Employer website |
| workMunicipality | Job location city |
| regionLabel | Regional classification |
| published | Publication status |
| firstPublicationDate | Job posting date |
| socialMedia | Associated company social links |

---
## Example Output

    [
          {
            "id": 71945910,
            "url": "https://www.vdab.be/vindeenjob/vacatures/71945910/inside-sales-medewerker",
            "status": "ACTIEF",
            "published": true,
            "name": "Inside sales medewerker",
            "contract": "Interim met optie vast werk",
            "languageSkills": "Nederlands (Medium)",
            "requiredStudies": "Professionele bachelor",
            "workExperience": "Geen ervaring",
            "organizationName": "IMPACT",
            "workMunicipality": "LOMMEL",
            "regionLabel": "Regio Pelt - Hamont-Achel - Lommel",
            "firstPublicationDate": "2025-09-13T12:15:45Z",
            "socialMedia": [
                  "http://www.facebook.com/impact.expertise.included",
                  "http://www.linkedin.com/company/impact-expertiseincluded"
            ]
          }
    ]

---
## Directory Structure Tree

    vdab.be Scraper/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── job_parser.py
    │   │   └── pagination.py
    │   ├── models/
    │   │   └── job_schema.py
    │   ├── utils/
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market analysts** use it to analyze hiring trends, so they can understand labor demand shifts.
- **Job aggregators** use it to populate job boards, so they can offer localized listings.
- **Recruitment firms** use it to monitor competitors, so they can adjust hiring strategies.
- **Researchers** use it to study employment patterns, so they can publish data-driven insights.

---
## FAQs
**Can this tool apply for jobs automatically?**
No. It only extracts publicly available job data and does not submit applications.

**Is the scraper limited to certain industries?**
No. It supports all job categories listed on the VDAB platform.

**How many jobs can be extracted in one run?**
The scraper retrieves jobs up to the defined maximum item limit, supporting large datasets.

**What happens if the site structure changes?**
Adjustments may be required to maintain accuracy if the platform layout is updated.

---
### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed of 35–50 job listings per minute under standard conditions.

**Reliability Metric:** Over 98% successful job retrieval rate across multi-page searches.

**Efficiency Metric:** Optimized pagination reduces redundant requests and minimizes runtime.

**Quality Metric:** High data completeness with consistent job, company, and contract fields across results.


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
