# Instahyre Jobs Scraper: export to CSV or JSON with Python, Node.js or curl

Scrape India jobs from Instahyre: title, company, locations, skills, experience in years, posting date, employment type, the description, and the employer's size, founding year, tagline and website. Search by skill or title, location, job function, company, experience, job type and company size.

This repository has ready scripts for the [Instahyre Jobs Scraper: India Jobs, Skills | $0.50 per 1,000](https://apify.com/v0iddo/instahyre-jobs-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/instahyre-jobs-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keywords": [
    "python"
  ],
  "locations": [
    "Bangalore"
  ],
  "includeDetails": true,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keywords` | array | Words such as python, react, data engineer or sales manager. |
| `locations` | array | Optional cities, states or regions as Instahyre names them, such as Bangalore, Mumbai, Delhi, Gurgaon, Pune, Hyderabad, South India or Work From Home. |
| `jobFunctions` | array | Optional Instahyre job functions, such as Backend Development, Data Science / Machine Learning, DevOps / Cloud, Product Management or Sales / Business Develo... |
| `companies` | array | Optional employer names as Instahyre shows them, for example Amazon or Accenture. |
| `experienceYears` | integer | Optional. Postings open to a candidate with this many years. |
| `experienceLevel` | string | Optional. Instahyre's own level of the posting. |
| `jobType` | string | Full time jobs, internships, or both. |
| `companySize` | string | Optional. Instahyre's size group of the employer. |
| `includeDetails` | boolean | Open each posting's page for the description, posting date, experience range, employment type, region and the employer's website. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "jobId": 447614,
  "searchTerm": "python",
  "title": "Python Developer",
  "internship": false,
  "company": "TopDoc",
  "companyId": 50756,
  "companyTagline": "A leading technology-enabled healthcare platform",
  "companyFounded": 2000,
  "companyEmployees": "0-10",
  "companyAbout": "TopDoc is a US-based healthcare platform that simplifies the patient experience by offering a centralized app for managing medical care by connecting patients with top doctors across over 200+ specialties.",
  "companyLogo": "https://media.instahyre.com/images/profile/base/employer/50756/0f0a558f79/Screenshot_2025-04-22_at_6.05.54PM.webp",
  "companyWebsite": "https://topdoc.com/",
  "locations": [
    "Bangalore"
  ],
  "location": "Bangalore",
  "remote": false,
  "regions": [
    "Karnataka"
  ],
  "country": "India",
  "skills": [
    "Backend",
    "FastAPI",
    "Python"
  ],
  "experienceMin": 4,
  "experienceMax": 8,
  "experienceText": "4-8 Years",
  "employmentType": "FULL_TIME",
  "postedDate": "2026-10-21",
  "descriptionText": "We are looking for a hands-on Python Developer with strong backend development skills and a keen interest in Artificial Intelligence to join our growing team in Bangalore. The ideal candidate will have 4-7 years of overall software development experience, including at least 4...",
  "url": "https://www.instahyre.com/job-447614-python-developer-at-topdoc-bangalore/",
  "scrapedAt": "2026-11-03T02:41:20Z"
}
```

Fields: `jobId`, `searchTerm`, `title`, `internship`, `company`, `companyId`, `companyTagline`, `companyFounded`, `companyEmployees`, `companyAbout`, `companyLogo`, `companyWebsite`, `locations`, `location`, `remote`, `regions`, `country`, `skills`, `experienceMin`, `experienceMax`, `experienceText`, `employmentType`, `postedDate`, `descriptionText`, `url`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/instahyre-jobs-scraper').call({"keywords": ["python"], "locations": ["Bangalore"], "includeDetails": true, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~instahyre-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["python"], "locations": ["Bangalore"], "includeDetails": true, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.50 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
