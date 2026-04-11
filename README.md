
# API Testing with Postman & Newman

Postman collection for testing the Restful Booker API, with Newman configured to run the full suite from the command line — making it easy to plug into a CI/CD pipeline.

---

## What this project covers

Tests the core CRUD operations of a booking REST API: creating bookings, retrieving by ID, updating, partial update (PATCH), and deletion. Each request has assertions on status codes, response body structure, and data integrity between requests.

Test data is managed in separate files so the same collection can run against different inputs without touching the requests themselves.

---

## Tech stack

- **Postman** — collection authoring and manual runs
- **Newman** — CLI runner for automated and pipeline execution
- **HTML reporter** — human-readable test output after each run

---

## Project structure

```
Booking_API_2/      # Main Postman collection (JSON)
TestDataFiles/      # External data files for data-driven runs
postman/            # Environment and global variable files
newman/             # Newman HTML reports from previous runs
.postman/           # Postman config and workspace settings
```

---

## Run locally

**Prerequisites:** Node.js, Newman

```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```

Run the full collection:

```bash
newman run Booking_API_2/booking-collection.json \
  -e postman/environment.json \
  -d TestDataFiles/test-data.csv \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export newman/report.html
```

Open `newman/report.html` in a browser to see the full results.

---

## Why Newman matters for DevOps

Postman on its own is a manual tool. Newman turns it into something you can schedule, automate, and wire into a pipeline. The same collection that runs locally can run inside a GitHub Actions workflow or a Jenkins job with no changes — just point Newman at the collection file.

That's the pattern this project practices: design tests once, run them anywhere.

---

## Planned improvements

- Add GitHub Actions workflow to run Newman on every push
- Set up threshold checks — fail the pipeline if pass rate drops below 95%
- Version the collection with environment-specific configs for dev/staging/prod
