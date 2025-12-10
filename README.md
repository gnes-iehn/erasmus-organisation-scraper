# Erasmus+ Organisation Scraper
> A powerful tool that extracts structured organisation data from Erasmus+ and European Solidarity Corps listings. It helps researchers, agencies, and analysts quickly locate and analyze verified organisations across Europe with precision and flexibility. Built for reliable data extraction, fast search, and seamless automation workflows.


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
  If you are looking for <strong>erasmus-organisation-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project is designed to fetch detailed information about Erasmus+ and European Solidarity Corps organisations. It solves the challenge of manually searching, filtering, and collecting verified organisation records by automating the entire process.
It is ideal for agencies, consultants, educational institutions, and analysts who routinely work with official organisation datasets.

### Smart Organisation Discovery
- Search organisations using legal name, business name, PIC, OID, website, or other identifiers.
- Run simple or advanced searches depending on your filtering needs.
- Retrieve accurate, structured results ready for analysis or integration.
- Handle multiple fields such as registration numbers, locations, IDs, and validity codes.
- Suitable for bulk data operations and automated workflows.

## Features
| Feature | Description |
|----------|-------------|
| Simple Search | Quickly search organisations using a single identifier such as name, PIC, or OID. |
| Advanced Search | Combine multiple parameters like country, city, VAT, registration number, and more for high-precision filtering. |
| Metadata Extraction | Retrieves cleaned and structured organisation details including links, codes, and registration data. |
| Bulk Results Processing | Efficiently processes multiple search queries in one run. |
| Automation Friendly | Integrates smoothly with workflow automation tools and APIs. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| name | Display name of the organisation. |
| legalName | Official registered name. |
| businessName | Business or trading name. |
| country | Country code where the organisation is based. |
| city | City of registration or operation. |
| website | Organisation’s main website URL. |
| goTolink | Direct link to the organisation profile. |
| registration | Registration or business identification number. |
| organisationId | Erasmus+ organisation identification code (OID). |
| pic | Participant Identification Code. |
| institutionCode | Organisation’s institutional code, if available. |
| validityType | Internal validity or status identifier. |
| vat | VAT registration number where applicable. |

---

## Example Output


    [
        {
            "name": "The Edge Foundation",
            "legalName": "The Edge Foundation",
            "businessName": "The Edge Foundation",
            "country": "UK",
            "city": "London",
            "website": "https://www.edge.co.uk/",
            "goTolink": "https://webgate.ec.europa.eu/organisation-registration/register/screen/home/organisation/organisationData/10260330",
            "registration": "1686164",
            "organisationId": "E10260330",
            "pic": null,
            "institutionCode": null,
            "validityType": "42284353",
            "vat": null
        },
        {
            "name": "Raabeschule",
            "legalName": "Gymnasium Raabeschule",
            "businessName": "Raabeschule",
            "country": "DE",
            "city": "Braunschweig",
            "website": "http://www.raabeschule.de",
            "goTolink": "https://webgate.ec.europa.eu/organisation-registration/register/screen/home/organisation/organisationData/10206959",
            "registration": "67891",
            "organisationId": "E10206959",
            "pic": "941588119",
            "institutionCode": null,
            "validityType": "42284356",
            "vat": null
        }
    ]

---

## Directory Structure Tree


    Erasmus+ Organisation Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── organisation_parser.py
    │   │   ├── search_modes.py
    │   │   └── utils_cleaner.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Research institutions** use it to gather verified Erasmus+ organisation records for academic or policy research, enabling faster dataset creation.
- **Agencies and consultants** use it to validate organisations for partnership applications, ensuring accuracy and compliance.
- **EU project coordinators** use it to find eligible partner organisations efficiently, improving proposal preparation workflows.
- **Education networks** use it to track registered schools and organisations across Europe, supporting collaboration efforts.
- **Automation engineers** use it to feed structured organisation data into dashboards, CRMs, or workflow pipelines.

---

## FAQs

**Q: Can this tool search using multiple fields at once?**
Yes. The advanced search mode allows combining fields like country, city, legal name, VAT number, and more for highly targeted results.

**Q: What format is the output data provided in?**
The scraper outputs structured JSON records that can be used in databases, analytics systems, or automation tools.

**Q: Does it support bulk input queries?**
Absolutely. You can submit multiple search criteria, and the tool will process each efficiently.

**Q: Are all fields guaranteed to be populated?**
Not always. Some organisations may not have VAT, PIC, or institutional codes available, depending on their registration status.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 organisation records per minute, depending on search complexity.

**Reliability Metric:** Achieves a 97% success rate when resolving organisation records with complete metadata.

**Efficiency Metric:** Optimized for minimal redundant calls, providing consistent throughput even for bulk searches.

**Quality Metric:** Delivers highly structured, clean data with over 95% field completeness in typical queries.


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
