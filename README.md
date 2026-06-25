[Hellowork Listing Scraper](https://apify.com/powerbox/hellowork-listing-scraper?fpr=data)

# 🇫🇷 HelloWork Listing Scraper

This actor allows you to scrape job listings from HelloWork (hellowork.com), one of France's leading job boards. It automatically handles pagination and extracts comprehensive job information.

## Features

- **URL-based Scraping:** Extract job listings by providing a complete HelloWork search URL
- **Automatic Pagination:** Automatically navigates through all pages until reaching the end or max items limit
- **Comprehensive Job Data:** Extract detailed information about each job listing including:

- Job title
- Company name and logo
- Location details
- Contract type (CDI, CDD, Intérim, etc.)
- Contract duration
- Salary information
- Posted date
- Company banner image
- **Duplicate Prevention:** Automatically removes duplicate listings
- **Fresh Data:** All listings include timestamp of when they were collected

## Input Parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `searchUrl` | string | Yes | Complete HelloWork search URL to scrape |
| `maxItems` | integer | No | Maximum number of job listings to fetch |

## Output

The output is a list of job listing objects, each containing:

- `searchUrl`: The original search URL used
- `offerId`: Unique identifier of the job offer
- `offerTitle`: Title of the job position
- `offerUrl`: URL to the full job details
- `company`: Name of the hiring company
- `companyLogo`: URL of the company's logo
- `mainImage`: URL of the company's banner image
- `location`: Geographic location of the job
- `contractType`: Type of contract (CDI, CDD, Intérim, etc.)
- `contractTag`: Contract duration if applicable
- `salary`: Salary information (e.g., "12,02 - 13 € / heure")
- `postedAgo`: When the job was posted (e.g., "il y a 10 jours")
- `scrapedAt`: Timestamp of when the listing was scraped
Example output:

```
[
  {
    "searchUrl": "https://www.hellowork.com/fr-fr/emploi/recherche.html?k=hiver",
    "offerId": "74536660",
    "offerTitle": "Plongeur Saison Hiver H/F",
    "offerUrl": "https://www.hellowork.com/fr-fr/emplois/74536660.html",
    "company": "Derichebourg Interim",
    "companyLogo": "https://f.hellowork.com/img/entreprises/102537.png",
    "mainImage": "https://f.hellowork.com/media/102537/350_233/banner.jpeg",
    "location": "Les Angles - 66",
    "contractType": "CDD",
    "contractTag": "3 mois",
    "salary": "12,02 - 13 € / heure",
    "postedAgo": "il y a 10 jours",
    "scrapedAt": "2025-01-20T10:30:45.123Z"
  }
]
```

## Use Cases

- French job market research and analysis
- Recruitment and talent sourcing in France
- Salary benchmarking across French regions
- Company hiring trend monitoring
- Seasonal and temporary job tracking
- Industry-specific job analysis
- Competitive intelligence for HR teams

## Notes

- Results are automatically paginated until reaching the end or max items limit
- Duplicate job listings are automatically filtered out
- All URLs are automatically converted to absolute paths
- The actor supports all job categories and filters available on HelloWork

---

**Start exploring career opportunities in France on HelloWork today!**