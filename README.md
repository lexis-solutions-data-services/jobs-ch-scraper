# Jobs.ch Scraper

![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/jobs-ch.png)

Automate job data extraction from Jobs.ch, Switzerland's leading job marketplace. This powerful scraper collects comprehensive job listings including positions, salaries, company details, and requirements across all Swiss regions and industries in German, French, and Italian. Perfect for recruiters monitoring the Swiss job market, HR professionals analyzing multilingual job data, and researchers studying Switzerland's diverse employment landscape. Get structured data in JSON format with detailed information about work permits, language requirements, and Swiss-specific employment terms.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-KfYqwOhOXqkqO4DF8-s1VbL9EDmI-k8kg7G2W7xohVW5wJ-unnamed_%286%29.png" alt="Jobs.ch Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/jobs-ch-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


👋 Welcome to the Jobs.ch Scraper, an actor designed to help you gather job listings from jobs.ch! With this actor, you can easily search for jobs across different industries and locations in Switzerland.

## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.7` |
| **Last Update** | Dec 1, 2025 |

---



The Jobs.ch Scraper is a web scraping tool designed to extract job listings from jobs.ch. It was created to make it easier for job seekers, recruiters, and researchers to find and analyze available job opportunities in Switzerland's multilingual job market.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `jobs-ch-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Use Cases

Here are some typical scenarios in which the Jobs.ch Scraper can be useful:

- **Job Seekers** can use the scraper to find positions matching their language skills and work permit requirements
- **Recruiters** can use the scraper to monitor Swiss market salary ranges and competitor job postings
- **HR Professionals** can use the scraper to analyze hiring trends across different Swiss regions
- **Market Researchers** can use the scraper to study employment patterns in Switzerland's multilingual regions

## Input 📥

To use this actor, you need to provide the following input:

- Field: **query**
  - Type: string
  - Required: No
  - Description: Search query
- Field: **location**
  - Type: string
  - Required: No
  - Description: Location (Note: If provided, this will override any region values)
- Field: **regions**
  - Type: array
  - Required: No
  - Description: Select one or more regions to scrape jobs from. Available regions include:
    - `abroad`
    - `central-switzerland`
    - `city-of-zurich-lake-zurich`
    - `eastern-switzerland-gr-fl`
    - `german-part-of-switzerland`
    - `graubunden`
    - `mittelland-ag-so`
    - `region-of-basel`
    - `region-of-bern`
    - `region-of-fribourg`
    - `region-of-geneva`
    - `region-of-neuchatel-jura`
    - `region-of-oberwallis`
    - `region-of-vaud-valais`
    - `region-of-winterthur-schaffhausen`
    - `region-of-zurich-schaffhausen`
    - `rheintal-fl-sargans-linth`
    - `st-gall-appenzell`
    - `thurgau-lake-constance`
    - `ticino`
    - `western-switzerland`
    - `wil-toggenburg`
    - `zurich-oberland`
    - `zurich-unterland-limmattal`
- Field: **maxItems**
  - Type: integer
  - Required: No
  - Description: Maximum number of items to scrape
  - Default: 10

## Output 📤

An example output looks like this:

```json
{
  "id": "f2db64e7-0e5a-4226-988f-955450698d83",
  "url": "https://www.jobs.ch/de/stellenangebote/detail/f2db64e7-0e5a-4226-988f-955450698d83",
  "type": ["Festanstellung"],
  "positionName": "Dipl. Pflegefachfrau/-mann Privatstation Nachtdienst 50-100%",
  "company": "HOCH Health Ostschweiz",
  "companyLogo": "https://media.jobs.ch/images/562d70d3-388e-47ff-8538-dc7f3d77e424/1020x1020.png",
  "postedAt": "2025-09-03T10:31:59.000Z",
  "expiredAt": "2026-10-01T00:00:00.000Z",
  "isExpired": false,
  "location": "Uznach",
  "externalLink": "",
  "street": "",
  "place": "Uznach",
  "zipcode": "",
  "externalApplyLink": "https://career012.successfactors.eu/career?company=KSSG&career_ns=job_listing&career_job_req_id=40048&jobPipeline=jobcloud_ch",
  "descriptionHTML": "<div> <div> <h3>Pflege &amp; Therapeutische Dienste Standort Uznach</h3> <h2>Ihre Aufgaben und Perspektiven</h2> ...",
  "description": "  Pflege & Therapeutische Dienste Standort Uznach Ihre Aufgaben und Perspektiven  Sicherstellen einer bedürfnisorientierten ...",
  "images": [
    {
      "type": "png",
      "context": "logo",
      "url": "https://media.jobs.ch/images/562d70d3-388e-47ff-8538-dc7f3d77e424/1020x1020.png",
      "updated": "2025-09-03T12:31:59+02:00",
      "file_name": "1020x1020.png"
    }
  ],
  "videos": []
}
```

## How many listings can the Jobs.ch Scraper extract?

The Jobs.ch Scraper uses pagination to extract all job listings from jobs.ch. You can control the number of listings to scrape by setting the `maxItems` input parameter. If you don't set the `maxItems` parameter, the scraper will extract all available listings that match your search criteria.

## Why use the Jobs.ch Scraper?

- ⚡️ **Fast** - The scraper efficiently handles multilingual content and complex search parameters.

- 🤙 **Easy to use** - Simply input your search criteria and let the scraper handle the complexities of the Swiss job market.

- 🌐 **Multilingual** - Supports all of Switzerland's official languages (German, French, Italian) plus English.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring reliable performance.

## Limitations

- The scraper will return a maximum of 2000 results per search.

## FAQ 💬

- **What is Jobs.ch?**

  Jobs.ch is Switzerland's largest job platform, offering positions across all regions and languages. It's the go-to platform for both Swiss and international companies hiring in Switzerland.

- **How can I find jobs on Jobs.ch?**

  You can find jobs by visiting jobs.ch and using their search function. The Jobs.ch scraper automates this process by extracting listings based on your specified criteria.

- **Can I use the Jobs.ch scraper to apply for jobs?**

  No, the Jobs.ch scraper is for data extraction and analysis only. It should not be used to submit applications or interact with the website directly.

- **What types of jobs can the Jobs.ch scraper find?**

  The scraper can find any type of job listed on jobs.ch, including:

  - Permanent positions
  - Contract roles
  - Internships
  - Apprenticeships
  - Part-time jobs
  - Executive positions

- **What if the website changes?**

  Website changes may affect the scraper's functionality. In such cases, our team will update the scraper to maintain compatibility. We regularly monitor and maintain our scrapers to ensure reliable operation.

## Need to scrape other job platforms?

Here are some other job platform scrapers you might find useful:

- Germany 🇩🇪

  - [Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper)

- Netherlands 🇳🇱

  - [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper)

- United Kingdom 🇬🇧

  - [Reed.co.uk Scraper](https://apify.com/lexis-solutions/reed-co-uk-scraper)
  - [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper)

- France 🇫🇷

  - [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://www.jobs.ch
