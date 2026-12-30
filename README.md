# FlexMap: US Google AI Overview Citation Ledgers

Machine-readable CSV citation ledgers, vendor crawler census, and cross-category domain index published by **[FlexMap](https://flexmap.ai/)** (25 B2B SaaS and developer categories, 75 commercial US buyer searches, 582 recorded AI Overview citations, 517 indexed domains).

## Aggregate & Study Files

- [`exports/all-categories-citations.csv`](./exports/all-categories-citations.csv): All 582 latest US Google AI Overview citation rows across 75 buyer searches (`category,query,slot,domain,role,title,url,best_organic_rank`).
- [`exports/all-categories-history.csv`](./exports/all-categories-history.csv): Time-series historical citation snapshots for drift analysis.
- [`exports/crawler-census.csv`](./exports/crawler-census.csv): HTTP census of 164 tracked SaaS vendor domains (`/llms.txt` byte sizes, `robots.txt` bot policies, and AI Overview citation counts; [live census](https://flexmap.ai/census/)).
- [`exports/citation-patterns.csv`](./exports/citation-patterns.csv): All 582 citation rows tagged by source bucket, URL blueprint, subreddit, and YouTube framing ([live study](https://flexmap.ai/patterns/)).
- [`exports/specimen-posthog-citations.csv`](./exports/specimen-posthog-citations.csv): Complete 10-query PostHog vs Amplitude sample teardown ledger ([live specimen](https://flexmap.ai/specimen/)).
- [`exports/ai-overview-rank-gap.csv`](./exports/ai-overview-rank-gap.csv): 75-query Organic Rank #1 vs Google AI Overview skip and rank-tier ledger ([live study](https://flexmap.ai/ai-overview-rank-gap/)).
- [`exports/ai-overviews-tracking.csv`](./exports/ai-overviews-tracking.csv): 16-category paired 48-hour AI Overview domain turnover and vendor slot drift ledger ([live study](https://flexmap.ai/ai-overviews-tracking/)).
- [`exports/developer-tool-serps.csv`](./exports/developer-tool-serps.csv): 98-row live US Google AI Overview citation ledger across 10 developer tool comparisons ([live study](https://flexmap.ai/developer-tool-serps/)).
- [`domain-index.json`](./domain-index.json): Cross-category domain slot totals (355 cited/linked domains + 162 organic-only top-10 domains, enriched with 164-vendor crawler census metadata).
- Live LLM index: https://flexmap.ai/llms.txt (full corpus: https://flexmap.ai/llms-full.txt).

## 25 Audited Categories

| Category | Live Audit | Raw CSV Ledger |
| --- | --- | --- |
| AI Code Editors | https://flexmap.ai/ | [`exports/ai-code-editors-citations.csv`](./exports/ai-code-editors-citations.csv) |
| AI App Builders | https://flexmap.ai/audits/ai-app-builders/ | [`exports/ai-app-builders-citations.csv`](./exports/ai-app-builders-citations.csv) |
| Serverless Postgres | https://flexmap.ai/audits/serverless-postgres/ | [`exports/serverless-postgres-citations.csv`](./exports/serverless-postgres-citations.csv) |
| Email APIs | https://flexmap.ai/audits/email-apis/ | [`exports/email-apis-citations.csv`](./exports/email-apis-citations.csv) |
| Auth Platforms | https://flexmap.ai/audits/auth-platforms/ | [`exports/auth-platforms-citations.csv`](./exports/auth-platforms-citations.csv) |
| Product Analytics | https://flexmap.ai/audits/product-analytics/ | [`exports/product-analytics-citations.csv`](./exports/product-analytics-citations.csv) |
| SaaS Billing | https://flexmap.ai/audits/saas-billing/ | [`exports/saas-billing-citations.csv`](./exports/saas-billing-citations.csv) |
| Cloud Hosting | https://flexmap.ai/audits/cloud-hosting/ | [`exports/cloud-hosting-citations.csv`](./exports/cloud-hosting-citations.csv) |
| Vector Databases | https://flexmap.ai/audits/vector-databases/ | [`exports/vector-databases-citations.csv`](./exports/vector-databases-citations.csv) |
| LLM Observability | https://flexmap.ai/audits/llm-observability/ | [`exports/llm-observability-citations.csv`](./exports/llm-observability-citations.csv) |
| AI Support | https://flexmap.ai/audits/ai-customer-support/ | [`exports/ai-customer-support-citations.csv`](./exports/ai-customer-support-citations.csv) |
| Issue Trackers | https://flexmap.ai/audits/issue-trackers/ | [`exports/issue-trackers-citations.csv`](./exports/issue-trackers-citations.csv) |
| Headless CMS | https://flexmap.ai/audits/headless-cms/ | [`exports/headless-cms-citations.csv`](./exports/headless-cms-citations.csv) |
| AI Web Scraping | https://flexmap.ai/audits/ai-web-scraping/ | [`exports/ai-web-scraping-citations.csv`](./exports/ai-web-scraping-citations.csv) |
| AI Voice APIs | https://flexmap.ai/audits/ai-voice-apis/ | [`exports/ai-voice-apis-citations.csv`](./exports/ai-voice-apis-citations.csv) |
| Startup CRM | https://flexmap.ai/audits/startup-crm/ | [`exports/startup-crm-citations.csv`](./exports/startup-crm-citations.csv) |
| AI Agent Frameworks | https://flexmap.ai/audits/ai-agent-frameworks/ | [`exports/ai-agent-frameworks-citations.csv`](./exports/ai-agent-frameworks-citations.csv) |
| Feature Flags | https://flexmap.ai/audits/feature-flags/ | [`exports/feature-flags-citations.csv`](./exports/feature-flags-citations.csv) |
| Error Tracking | https://flexmap.ai/audits/error-tracking/ | [`exports/error-tracking-citations.csv`](./exports/error-tracking-citations.csv) |
| API Gateways | https://flexmap.ai/audits/api-gateways/ | [`exports/api-gateways-citations.csv`](./exports/api-gateways-citations.csv) |
| Background Jobs | https://flexmap.ai/audits/background-jobs/ | [`exports/background-jobs-citations.csv`](./exports/background-jobs-citations.csv) |
| AI Gateways | https://flexmap.ai/audits/ai-gateways/ | [`exports/ai-gateways-citations.csv`](./exports/ai-gateways-citations.csv) |
| CI/CD Platforms | https://flexmap.ai/audits/ci-cd-platforms/ | [`exports/ci-cd-platforms-citations.csv`](./exports/ci-cd-platforms-citations.csv) |
| Secrets Management | https://flexmap.ai/audits/secrets-management/ | [`exports/secrets-management-citations.csv`](./exports/secrets-management-citations.csv) |
| Data Warehouses | https://flexmap.ai/audits/data-warehouses/ | [`exports/data-warehouses-citations.csv`](./exports/data-warehouses-citations.csv) |

## License, Sister Observatory & Contact

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://flexmap.ai/.
- **LatteMap (Empirical AI Model & Workflow Observatory):** https://lattemap.ai/ ([`lattemap/lattemap-benchmarks`](https://github.com/lattemap/lattemap-benchmarks))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
- **Custom Domain Teardown ($29):** https://flexmap.ai/#order (`audit@flexmap.ai`)
