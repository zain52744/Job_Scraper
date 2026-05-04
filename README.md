# AI Job Scraper

Scrapes AI/ML job postings from Indeed and LinkedIn for Pakistan-based roles, filters them for junior-friendly opportunities, and saves the results to Google Sheets.

## How It Works

```text
n8n scheduler -> JobSpy API -> Indeed / LinkedIn -> Google Sheets
```

1. n8n runs every hour.
2. The workflow calls the JobSpy API for each search and city.
3. The API returns normalized job data.
4. n8n removes duplicates, filters AI jobs, skips roles requiring 2+ years of experience, and appends or updates Google Sheets rows.

## Stack

- JobSpy for scraping job boards
- FastAPI and Uvicorn for the local scraping API
- n8n for scheduling, filtering, and Google Sheets automation
- Docker Compose for running both services together

## Project Structure

```text
.
|-- docker-compose.yml
|-- jobspy/
|   |-- Dockerfile
|   |-- main.py                 # FastAPI app
|   `-- requirements.txt
`-- workflows/
    `-- jobspy_jobs.json        # n8n workflow export
```

## Setup

Create your environment file:

```bash
cp .env.example .env
```

Edit `.env`:

```env
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=your_secure_password
TIMEZONE=Asia/Karachi
N8N_HOST_PORT=5679
JOBSPY_HOST_PORT=8001
```

Start the services:

```bash
docker compose up -d
```

Open:

- JobSpy API: `http://localhost:8001`
- n8n: `http://localhost:5679`

Import `workflows/jobspy_jobs.json` into n8n, connect your Google Sheets credential in the `Sheets - AI Jobs` node, then activate the workflow.

## API

### Health Check

```bash
curl http://localhost:8001/health
```

### Get Jobs

```bash
curl "http://localhost:8001/jobs?search=AI+Engineer&location=Islamabad,+Pakistan&sites=indeed,linkedin&results=25"
```

Query parameters:

| Name | Default | Description |
| --- | --- | --- |
| `search` | required | Job title or keywords |
| `location` | `remote` | City, country, or `remote` |
| `sites` | `indeed,linkedin` | Comma-separated job sites |
| `results` | `20` | Results per site, max 100 |
| `hours_old` | `72` | Max posting age in hours |

## Customizing Searches

Edit the `Define Searches` node in `workflows/jobspy_jobs.json` to change search terms or locations.

```js
return [
  { json: { search: 'AI Engineer', location: 'Islamabad, Pakistan' } },
  { json: { search: 'ML Engineer', location: 'Lahore, Pakistan' } },
];
```
