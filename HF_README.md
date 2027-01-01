---
license: cc-by-4.0
language:
  - en
pretty_name: "FlexMap 6-Engine AI Search Citations & Crawler Census (6191 Citations)"
size_categories:
  - 1K<n<10K
task_categories:
  - text-generation
  - question-answering
tags:
  - seo
  - geo
  - search
  - google-ai-overviews
  - chatgpt
  - perplexity
  - claude
  - citations
  - llms-txt
  - b2b-saas
configs:
  - config_name: claude_vs_chatgpt_vs_perplexity
    data_files:
      - split: train
        path: exports/claude-vs-chatgpt-vs-perplexity.csv
  - config_name: five_engine_150q
    data_files:
      - split: train
        path: exports/perplexity-vs-chatgpt-vs-google.csv
  - config_name: chatgpt_vs_google
    data_files:
      - split: train
        path: exports/chatgpt-vs-google-ai-overviews.csv
  - config_name: all_saas_citations
    data_files:
      - split: train
        path: exports/all-categories-citations.csv
  - config_name: crawler_census
    data_files:
      - split: train
        path: exports/crawler-census.csv
  - config_name: reddit_citations
    data_files:
      - split: train
        path: exports/reddit-ai-overview-citations.csv
---

# FlexMap: Six-Engine AI Search & Google AI Overview Citation Ledgers

Machine-readable CSV citation ledgers across 6 AI search engines (6191 citations: 6084 across 180 matched US B2B SaaS queries on Google AI Overviews, Perplexity `sonar`, Gemini Web Search, Google AI Mode & ChatGPT Web Search + 107 Anthropic Claude Web Search citations across 20 stratified discovery queries), vendor crawler census, and cross-category domain index published by **[FlexMap](https://flexmap.ai/)** (60 B2B SaaS and developer categories, 1665 total Google AIO corpus citations across 200 queries, 1157 indexed domains).

## Research Citation & Data Package Metadata

- [`datapackage.json`](./datapackage.json): Frictionless Data Package v1 manifest with byte sizes and SHA-256 digests across `domain-index.json` and all 89 CSV ledgers.
- **Zenodo Dataset DOI:** [10.5281/zenodo.25838066](https://doi.org/10.5281/zenodo.25838066) (v2026.12.31: [10.5281/zenodo.25838067](https://doi.org/10.5281/zenodo.25838067)).
- [`CITATION.cff`](./CITATION.cff): Citation File Format 1.2.0 metadata for Zenodo DOI archiving and academic citation.
- [`HF_README.md`](./HF_README.md): Hugging Face Dataset Card (`cc-by-4.0` YAML metadata + corpus breakdown).

## Aggregate & Study Files

- [`exports/gemini-vs-google-ai-overviews.csv`](./exports/gemini-vs-google-ai-overviews.csv): Paired 180-query Google 3-Surface ledger comparing classic Google AI Overviews (6.0% vendor share, 1505 slots), Google AI Mode (21.7%, 669 slots), and Gemini Web Search (19.1%, 653 slots, 86/180 zero-overlap queries vs AIO; [live study](https://flexmap.ai/gemini-vs-google-ai-overviews/)).
- [`exports/claude-vs-chatgpt-vs-perplexity.csv`](./exports/claude-vs-chatgpt-vs-perplexity.csv): Six-engine 20-category stratified discovery cohort comparing Anthropic Claude Web Search (`claude-sonnet-5-6`, 2.8% vendor share, 3/107, 0 YouTube, 0 Reddit) against ChatGPT (43.1% on 20q), Perplexity, Google AI Mode, Gemini, and Google AI Overviews ([live study](https://flexmap.ai/claude-vs-chatgpt-vs-perplexity/)).
- [`exports/perplexity-vs-chatgpt-vs-google.csv`](./exports/perplexity-vs-chatgpt-vs-google.csv): Full 180-query five-engine US B2B SaaS citation comparison across Google AI Overviews (6.0% vendor share), Perplexity `sonar` (15.0%, 270/1800), Gemini Web Search (19.1%), Google AI Mode (21.7%), and ChatGPT Web Search (53.4%) totaling 6084 citations ([live study](https://flexmap.ai/perplexity-vs-chatgpt-vs-google/)).
- Macro-sector 6-engine visibility CSV rollups: [`exports/devtools-ai-search-visibility.csv`](./exports/devtools-ai-search-visibility.csv), [`exports/data-databases-ai-search-visibility.csv`](./exports/data-databases-ai-search-visibility.csv), [`exports/cybersecurity-ai-search-visibility.csv`](./exports/cybersecurity-ai-search-visibility.csv), [`exports/ai-agents-search-visibility.csv`](./exports/ai-agents-search-visibility.csv), and [`exports/b2b-gtm-ai-search-visibility.csv`](./exports/b2b-gtm-ai-search-visibility.csv).
- [`exports/google-ai-mode-vs-ai-overviews.csv`](./exports/google-ai-mode-vs-ai-overviews.csv): Paired 180-query intra-Google ledger comparing Google AI Mode (669 citations, 21.7% vendor share) against classic Google AI Overviews (1505 citations, 6.0% vendor share, 57/180 zero-overlap queries, 23.6% mean Domain Jaccard; [live study](https://flexmap.ai/google-ai-mode-vs-ai-overviews/)).
- [`exports/chatgpt-vs-google-ai-overviews.csv`](./exports/chatgpt-vs-google-ai-overviews.csv): Paired 180-query cross-engine ledger comparing US Google AI Overviews (6.0% vendor share) against ChatGPT Web Search (`gpt-6`, 53.4% vendor share, 5.7% mean domain Jaccard, 94/180 zero-overlap queries; [live study](https://flexmap.ai/chatgpt-vs-google-ai-overviews/)).
- [`exports/all-categories-citations.csv`](./exports/all-categories-citations.csv): All 1505 latest US Google AI Overview citation rows across 180 buyer searches (`category,query,slot,domain,role,title,url,best_organic_rank`).
- [`exports/all-categories-history.csv`](./exports/all-categories-history.csv): Time-series historical citation snapshots for drift analysis.
- [`exports/audits-directory.csv`](./exports/audits-directory.csv): All 60 audited B2B software categories rolled up across 5 software sectors ([live directory](https://flexmap.ai/audits/)).
- [`exports/review-sites-ai-overviews.csv`](./exports/review-sites-ai-overviews.csv): 11 software review, launch, and analyst directories across all 60 SaaS categories, DevTools SERPs, and PostHog specimen (73/1505 SaaS slots, 77/1665 corpus; [live study](https://flexmap.ai/review-sites-ai-overviews/)).
- [`exports/saas-vendor-leaderboard.csv`](./exports/saas-vendor-leaderboard.csv): All 410 tracked B2B SaaS vendor domains ranked by own-category, cross-category, and inline entity link visibility ([live leaderboard](https://flexmap.ai/saas-vendor-leaderboard/)).
- [`exports/developer-communities-ai-overviews.csv`](./exports/developer-communities-ai-overviews.csv): 11 publishing and developer community hosts across all 60 SaaS categories, DevTools SERPs, and PostHog specimen (85/1505 SaaS slots, 98/1665 corpus; [live study](https://flexmap.ai/developer-communities-ai-overviews/)).
- [`exports/reddit-ai-overview-citations.csv`](./exports/reddit-ai-overview-citations.csv): All 149 recorded Reddit Google AI Overview citations (131 across 57/60 SaaS categories & 77 subreddits, plus developer SERP and specimen cohorts; [live study](https://flexmap.ai/reddit-ai-overview-citations/)).
- [`exports/crawler-census.csv`](./exports/crawler-census.csv): HTTP census of 410 tracked SaaS vendor domains (`/llms.txt` byte sizes, `robots.txt` bot policies, and AI Overview citation counts; [live census](https://flexmap.ai/census/)).
- [`exports/citation-patterns.csv`](./exports/citation-patterns.csv): All 1505 citation rows tagged by source bucket, URL blueprint, subreddit, and YouTube framing ([live study](https://flexmap.ai/patterns/)).
- [`exports/specimen-posthog-citations.csv`](./exports/specimen-posthog-citations.csv): Complete 10-query PostHog vs Amplitude sample teardown ledger (62 rows; [live specimen](https://flexmap.ai/specimen/)).
- [`exports/ai-overview-rank-gap.csv`](./exports/ai-overview-rank-gap.csv): 180-query Organic Rank #1 vs Google AI Overview skip and rank-tier ledger ([live study](https://flexmap.ai/ai-overview-rank-gap/)).
- [`exports/ai-overviews-tracking.csv`](./exports/ai-overviews-tracking.csv): 16-category paired 48-hour AI Overview domain turnover and vendor slot drift ledger ([live study](https://flexmap.ai/ai-overviews-tracking/)).
- [`exports/developer-tool-serps.csv`](./exports/developer-tool-serps.csv): 98-row live US Google AI Overview citation ledger across 10 developer tool comparisons ([live study](https://flexmap.ai/developer-tool-serps/)).
- [`exports/brand-links-vs-citations.csv`](./exports/brand-links-vs-citations.csv): All 915 inline AI Overview brand/entity links cross-referenced with grounding rail citations ([live study](https://flexmap.ai/brand-links-vs-citations/)).
- [`exports/discovery-vs-comparison-serps.csv`](./exports/discovery-vs-comparison-serps.csv): 180-query discovery ("best X") vs head-to-head ("A vs B") citation density ledger ([live study](https://flexmap.ai/discovery-vs-comparison-serps/)).
- [`exports/third-party-publishers.csv`](./exports/third-party-publishers.csv): All 597 cited third-party domains enriched with live `/robots.txt` and `/llms.txt` crawler policies for the 114 multi-slot publishers ([live study](https://flexmap.ai/third-party-publishers/)).
- [`exports/youtube-timestamp-citations.csv`](./exports/youtube-timestamp-citations.csv): All 406 YouTube Google AI Overview citations parsed for `&t=` second offsets ([live study](https://flexmap.ai/youtube-timestamp-citations/)).
- [`exports/people-also-ask.csv`](./exports/people-also-ask.csv): All 628 verbatim US SaaS Google People Also Ask follow-up questions ([live study](https://flexmap.ai/people-also-ask/)).
- [`exports/geo-playbook.csv`](./exports/geo-playbook.csv): All 306 inline-linked yet uncited SaaS vendor appearances mapped to traceable GEO remediation checks ([live playbook](https://flexmap.ai/geo-playbook/)).
- [`domain-index.json`](./domain-index.json): Cross-category domain slot totals (807 cited/linked domains + 350 organic-only top-10 domains, enriched with 410-domain vendor crawler census metadata).
- Live feeds: https://flexmap.ai/rss.xml · https://flexmap.ai/llms.txt (full corpus: https://flexmap.ai/llms-full.txt).

## 60 Audited Categories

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
| AI Code Review | https://flexmap.ai/audits/ai-code-review/ | [`exports/ai-code-review-citations.csv`](./exports/ai-code-review-citations.csv) |
| Code Sandboxes | https://flexmap.ai/audits/code-sandboxes/ | [`exports/code-sandboxes-citations.csv`](./exports/code-sandboxes-citations.csv) |
| Cloud GPUs | https://flexmap.ai/audits/cloud-gpus/ | [`exports/cloud-gpus-citations.csv`](./exports/cloud-gpus-citations.csv) |
| Search Engines | https://flexmap.ai/audits/search-engines/ | [`exports/search-engines-citations.csv`](./exports/search-engines-citations.csv) |
| Incident Management | https://flexmap.ai/audits/incident-management/ | [`exports/incident-management-citations.csv`](./exports/incident-management-citations.csv) |
| Log Management | https://flexmap.ai/audits/log-management/ | [`exports/log-management-citations.csv`](./exports/log-management-citations.csv) |
| Workflow Automation | https://flexmap.ai/audits/workflow-automation/ | [`exports/workflow-automation-citations.csv`](./exports/workflow-automation-citations.csv) |
| Data Integration | https://flexmap.ai/audits/data-integration/ | [`exports/data-integration-citations.csv`](./exports/data-integration-citations.csv) |
| SOC 2 Compliance | https://flexmap.ai/audits/compliance-automation/ | [`exports/compliance-automation-citations.csv`](./exports/compliance-automation-citations.csv) |
| AI Sales & Enrichment | https://flexmap.ai/audits/ai-sales-sdr/ | [`exports/ai-sales-sdr-citations.csv`](./exports/ai-sales-sdr-citations.csv) |
| AI Meeting Assistants | https://flexmap.ai/audits/ai-meeting-assistants/ | [`exports/ai-meeting-assistants-citations.csv`](./exports/ai-meeting-assistants-citations.csv) |
| AI Voice Agents | https://flexmap.ai/audits/ai-voice-agents/ | [`exports/ai-voice-agents-citations.csv`](./exports/ai-voice-agents-citations.csv) |
| AI Video Generators | https://flexmap.ai/audits/ai-video-generators/ | [`exports/ai-video-generators-citations.csv`](./exports/ai-video-generators-citations.csv) |
| BI & Dashboards | https://flexmap.ai/audits/bi-dashboards/ | [`exports/bi-dashboards-citations.csv`](./exports/bi-dashboards-citations.csv) |
| NoSQL Databases | https://flexmap.ai/audits/nosql-databases/ | [`exports/nosql-databases-citations.csv`](./exports/nosql-databases-citations.csv) |
| Data Orchestration | https://flexmap.ai/audits/data-orchestration/ | [`exports/data-orchestration-citations.csv`](./exports/data-orchestration-citations.csv) |
| Infrastructure as Code | https://flexmap.ai/audits/infrastructure-as-code/ | [`exports/infrastructure-as-code-citations.csv`](./exports/infrastructure-as-code-citations.csv) |
| Developer Docs | https://flexmap.ai/audits/developer-docs/ | [`exports/developer-docs-citations.csv`](./exports/developer-docs-citations.csv) |
| API Testing | https://flexmap.ai/audits/api-testing-tools/ | [`exports/api-testing-tools-citations.csv`](./exports/api-testing-tools-citations.csv) |
| Cloud Security | https://flexmap.ai/audits/cloud-security-cnapp/ | [`exports/cloud-security-cnapp-citations.csv`](./exports/cloud-security-cnapp-citations.csv) |
| AppSec & SAST | https://flexmap.ai/audits/appsec-code-scanning/ | [`exports/appsec-code-scanning-citations.csv`](./exports/appsec-code-scanning-citations.csv) |
| Zero-Trust VPN | https://flexmap.ai/audits/zero-trust-vpn/ | [`exports/zero-trust-vpn-citations.csv`](./exports/zero-trust-vpn-citations.csv) |
| Marketing Automation | https://flexmap.ai/audits/marketing-automation/ | [`exports/marketing-automation-citations.csv`](./exports/marketing-automation-citations.csv) |
| Payroll & EOR | https://flexmap.ai/audits/global-payroll-eor/ | [`exports/global-payroll-eor-citations.csv`](./exports/global-payroll-eor-citations.csv) |
| SEO & AI Visibility | https://flexmap.ai/audits/seo-ai-visibility/ | [`exports/seo-ai-visibility-citations.csv`](./exports/seo-ai-visibility-citations.csv) |
| WAF & DDoS | https://flexmap.ai/audits/waf-ddos-protection/ | [`exports/waf-ddos-protection-citations.csv`](./exports/waf-ddos-protection-citations.csv) |
| MDM & Endpoints | https://flexmap.ai/audits/mdm-device-management/ | [`exports/mdm-device-management-citations.csv`](./exports/mdm-device-management-citations.csv) |
| EDR & Endpoint Security | https://flexmap.ai/audits/edr-endpoint-security/ | [`exports/edr-endpoint-security-citations.csv`](./exports/edr-endpoint-security-citations.csv) |
| Event Streaming | https://flexmap.ai/audits/event-streaming-kafka/ | [`exports/event-streaming-kafka-citations.csv`](./exports/event-streaming-kafka-citations.csv) |
| Customer Data Platforms | https://flexmap.ai/audits/customer-data-platforms/ | [`exports/customer-data-platforms-citations.csv`](./exports/customer-data-platforms-citations.csv) |
| Kubernetes Platforms | https://flexmap.ai/audits/kubernetes-platforms/ | [`exports/kubernetes-platforms-citations.csv`](./exports/kubernetes-platforms-citations.csv) |
| Uptime & Status Pages | https://flexmap.ai/audits/uptime-synthetic-monitoring/ | [`exports/uptime-synthetic-monitoring-citations.csv`](./exports/uptime-synthetic-monitoring-citations.csv) |
| Corporate Cards & Spend | https://flexmap.ai/audits/corporate-cards-spend/ | [`exports/corporate-cards-spend-citations.csv`](./exports/corporate-cards-spend-citations.csv) |
| Contract Management | https://flexmap.ai/audits/contract-management-clm/ | [`exports/contract-management-clm-citations.csv`](./exports/contract-management-clm-citations.csv) |
| Enterprise AI Search | https://flexmap.ai/audits/enterprise-ai-search/ | [`exports/enterprise-ai-search-citations.csv`](./exports/enterprise-ai-search-citations.csv) |

## License, Sister Observatory & Contact

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://flexmap.ai/.
- **LatteMap (Empirical AI Model & Workflow Observatory):** https://lattemap.ai/ ([`lattemap/lattemap-benchmarks`](https://github.com/lattemap/lattemap-benchmarks))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
- **Custom Domain Teardown ($29):** https://flexmap.ai/#order (`audit@flexmap.ai`)
