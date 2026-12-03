# How to get live Greenhouse job listings via API

You need current job postings from Greenhouse-hosted career pages — for a niche job board, competitor hiring monitoring, or market research — and you need them as they are *now*, not as an aggregator indexed them hours or days ago. This guide shows the usual routes, where they grind, and the direct route.

## The usual ways, and their friction

- **Checking boards by hand** works for three companies, not thirty. Postings open and close daily, and every board has to be revisited to notice.
- **Indexed job APIs** serve a pre-built database: jobs are crawled, indexed, and served from a snapshot that can lag behind the real board, with values derived along the way — sometimes wrongly. You can get postings that closed yesterday and miss ones that opened this morning, because the crawler has not visited yet.

## The Actor way

The [Greenhouse Jobs Actor](https://apify.com/apitory/greenhouse-jobs-live-api) on Apify is the Career Site Jobs engine dedicated to Greenhouse. It skips the index entirely: every run calls the companies' own Greenhouse boards directly — via the official public Greenhouse job-board API — seconds before the data lands in your dataset. No HTML scraping, no proxies, no login. Every record carries a `fetchedAt` timestamp, so diffing consecutive runs shows you roles opening and closing in real time.

It also ships with a **default pack of 150 Greenhouse boards, verified live with 14,001 open jobs** (counted at verification, 2026-11-26): run it with no company list to pull the whole pack, or pass your own boards instead.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "companies": [
    { "ats": "greenhouse", "companyId": "stripe" }
  ],
  "maxResults": 100
}
```

The `companyId` is the board slug: `boards.greenhouse.io/<slug>`. Add any mix of Greenhouse companies, plus optional keyword (title / department / team), location, and description-text filters. Greenhouse records include the company display name and the full description text.

## Sample output

One real record from a live run of this engine — the full record is in [`sample-output.json`](sample-output.json) (`descriptionText` trimmed, as in the listing):

```json
{
  "ats": "greenhouse",
  "companyId": "stripe",
  "company": "Stripe",
  "jobTitle": "Abuse Investigator",
  "url": "https://stripe.com/jobs/search?gh_jid=8172510",
  "location": "Seattle, San Francisco, New York City",
  "department": "8611 Security Analytics",
  "postedAt": "2026-09-09T10:50:29-04:00",
  "fetchedAt": "2026-11-23T09:37:53.216Z"
}
```

## What people use it for

- **Niche job boards** — power a board for one industry or role family from live Greenhouse source data instead of a stale aggregator feed, starting from the built-in 150-board pack.
- **Competitor hiring monitoring** — watch a fixed list of companies; diff consecutive runs to see roles open and close in real time.
- **Lead generation and market research** — who is hiring, for what, and where, straight from the source.

## Pricing

Pay per result: **$3.00 per 1,000 jobs** ($0.003 per record), plus a minimal Actor start fee ($0.00005). The run summary is not charged — it goes to the Key-Value store, not your dataset.

## Run it

**[Greenhouse Jobs — Live API — Apify Store](https://apify.com/apitory/greenhouse-jobs-live-api)**

Support: apitoryhq@gmail.com.

---

## More from Apitory

Same family, different cut:

- [Career Site Jobs — Live ATS API](https://github.com/Apitory/career-site-jobs-live) — run it on Apify: https://apify.com/apitory/career-site-jobs-live
- [Ashby Jobs — Live API](https://github.com/Apitory/ashby-jobs-live-api) — run it on Apify: https://apify.com/apitory/ashby-jobs-live-api
- [AI Startup Jobs — Live Pack](https://github.com/Apitory/ai-startup-jobs-live) — run it on Apify: https://apify.com/apitory/ai-startup-jobs-live
- [LinkedIn Jobs — Live API (No Silent Empty Results)](https://github.com/Apitory/linkedin-jobs-live-api) — run it on Apify: https://apify.com/apitory/linkedin-jobs-live-api

- [Remote Tech Jobs — Live Pack](https://github.com/Apitory/remote-tech-jobs-live) — run it on Apify: https://apify.com/apitory/remote-tech-jobs-live
- [Healthcare Jobs — Live Pack](https://github.com/Apitory/healthcare-jobs-live) — run it on Apify: https://apify.com/apitory/healthcare-jobs-live

- [Fintech Jobs — Live Pack](https://github.com/Apitory/fintech-jobs-live) — run it on Apify: https://apify.com/apitory/fintech-jobs-live
- [Climate Jobs — Live Pack](https://github.com/Apitory/climate-jobs-live) — run it on Apify: https://apify.com/apitory/climate-jobs-live

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
