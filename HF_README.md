---
license: cc-by-4.0
language:
  - en
pretty_name: "FlexMap 6-Engine AI Search Citations & Crawler Census (8171 Citations)"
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
  - config_name: five_engine_240q
    data_files:
      - split: train
        path: exports/perplexity-vs-chatgpt-vs-google.csv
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

Machine-readable CSV citation ledgers across 6 AI search engines (8171 citations: 8064 across 240 matched US B2B SaaS queries on Google AI Overviews, Perplexity `sonar`, Gemini Web Search, Google AI Mode & ChatGPT Web Search + 107 Anthropic Claude Web Search citations across 20 stratified discovery queries), vendor crawler census, and cross-category domain index published by **[FlexMap](https://flexmap.ai/)** (80 B2B SaaS and developer categories, 2150 total Google AIO corpus citations across 260 queries, 1512 indexed domains).

## Research Citation & Data Package Metadata

- [`datapackage.json`](./datapackage.json): Frictionless Data Package v1 manifest with byte sizes and SHA-256 digests across `domain-index.json` and all 115 CSV ledgers.
- **Zenodo Dataset DOI:** [10.5281/zenodo.25838066](https://doi.org/10.5281/zenodo.25838066) (v2026.12.31: [10.5281/zenodo.25838067](https://doi.org/10.5281/zenodo.25838067)).
- [`CITATION.cff`](./CITATION.cff): Citation File Format 1.2.0 metadata for Zenodo DOI archiving and academic citation.
- [`HF_README.md`](./HF_README.md): Hugging Face Dataset Card (`cc-by-4.0` YAML metadata + corpus breakdown).

## Aggregate & Study Files

- [`exports/youtube-vs-reddit-ai-search.csv`](./exports/youtube-vs-reddit-ai-search.csv): All 80 SaaS categories broken down by YouTube vs Reddit vs official vendor citations across 5 primary AI search engines (240 queries) plus our 20-category Claude Web Search discovery cohort (791/799 UGC citations on Google AIO + AI Mode vs 8 across Gemini, ChatGPT, Perplexity & Claude; [live study](https://flexmap.ai/youtube-vs-reddit-ai-search/)).
- [`exports/chatgpt-vs-gemini-ai-search.csv`](./exports/chatgpt-vs-gemini-ai-search.csv): Paired 240-query standalone LLM search ledger comparing ChatGPT Web Search (54.2% vendor share, 1943 citations) against Gemini Web Search (19.3% vendor share, 861 citations, 108/240 zero-overlap queries, 11.1% mean Domain Jaccard; [live study](https://flexmap.ai/chatgpt-vs-gemini-ai-search/)).
- [`exports/google-ai-mode-vs-chatgpt.csv`](./exports/google-ai-mode-vs-chatgpt.csv): Paired 240-query conversational AI search ledger comparing Google AI Mode (21.5% vendor share, 192 YouTube+Reddit slots) against ChatGPT Web Search (54.2% vendor share, 1 YouTube, 0 Reddit, 99/240 zero-overlap queries, 15.0% mean Domain Jaccard; [live study](https://flexmap.ai/google-ai-mode-vs-chatgpt/)).
- [`exports/gemini-vs-google-ai-overviews.csv`](./exports/gemini-vs-google-ai-overviews.csv): Paired 240-query Google 3-Surface ledger comparing classic Google AI Overviews (6.6% vendor share, 1990 slots), Google AI Mode (21.5%, 870 slots), and Gemini Web Search (19.3%, 861 slots, 118/240 zero-overlap queries vs AIO; [live study](https://flexmap.ai/gemini-vs-google-ai-overviews/)).
- [`exports/claude-vs-chatgpt-vs-perplexity.csv`](./exports/claude-vs-chatgpt-vs-perplexity.csv): Six-engine 20-category stratified discovery cohort comparing Anthropic Claude Web Search (`claude-sonnet-5-6`, 2.8% vendor share, 3/107, 0 YouTube, 0 Reddit) against ChatGPT (43.1% on 20q), Perplexity, Google AI Mode, Gemini, and Google AI Overviews ([live study](https://flexmap.ai/claude-vs-chatgpt-vs-perplexity/)).
- [`exports/perplexity-vs-chatgpt-vs-google.csv`](./exports/perplexity-vs-chatgpt-vs-google.csv): Full 240-query five-engine US B2B SaaS citation comparison across Google AI Overviews (6.6% vendor share), Perplexity `sonar` (15.4%, 369/2400), Gemini Web Search (19.3%), Google AI Mode (21.5%), and ChatGPT Web Search (54.2%) totaling 8064 citations ([live study](https://flexmap.ai/perplexity-vs-chatgpt-vs-google/)).
- Macro-sector 6-engine visibility CSV rollups: [`exports/devtools-ai-search-visibility.csv`](./exports/devtools-ai-search-visibility.csv), [`exports/data-databases-ai-search-visibility.csv`](./exports/data-databases-ai-search-visibility.csv), [`exports/cybersecurity-ai-search-visibility.csv`](./exports/cybersecurity-ai-search-visibility.csv), [`exports/ai-agents-search-visibility.csv`](./exports/ai-agents-search-visibility.csv), and [`exports/b2b-gtm-ai-search-visibility.csv`](./exports/b2b-gtm-ai-search-visibility.csv).
- [`exports/google-ai-mode-vs-ai-overviews.csv`](./exports/google-ai-mode-vs-ai-overviews.csv): Paired 240-query intra-Google ledger comparing Google AI Mode (870 citations, 21.5% vendor share) against classic Google AI Overviews (1990 citations, 6.6% vendor share, 79/240 zero-overlap queries, 22.7% mean Domain Jaccard; [live study](https://flexmap.ai/google-ai-mode-vs-ai-overviews/)).
- [`exports/chatgpt-vs-google-ai-overviews.csv`](./exports/chatgpt-vs-google-ai-overviews.csv): Paired 240-query cross-engine ledger comparing US Google AI Overviews (6.6% vendor share) against ChatGPT Web Search (`gpt-6`, 54.2% vendor share, 5.7% mean domain Jaccard, 122/240 zero-overlap queries; [live study](https://flexmap.ai/chatgpt-vs-google-ai-overviews/)).
- [`exports/chatgpt-vs-perplexity.csv`](./exports/chatgpt-vs-perplexity.csv): Paired 240-query standalone AI answer engine ledger comparing ChatGPT Web Search (54.2% vendor share, 1943 citations) against Perplexity `sonar` (15.4% vendor share, 2400 citations; [live study](https://flexmap.ai/chatgpt-vs-perplexity/)).
- [`exports/perplexity-vs-google-ai-overviews.csv`](./exports/perplexity-vs-google-ai-overviews.csv): Paired 240-query cross-engine ledger comparing Perplexity `sonar` (15.4% vendor share, 0 YouTube, 0 Reddit) against classic Google AI Overviews (6.6% vendor share, 599 YouTube+Reddit slots; [live study](https://flexmap.ai/perplexity-vs-google-ai-overviews/)).
- [`exports/docs-vs-blog-vs-pricing-ai-search.csv`](./exports/docs-vs-blog-vs-pricing-ai-search.csv): All 1906 surviving first-party SaaS vendor citations across 5 primary AI search engines classified by URL blueprint (comparison/alternatives, root homepages, pricing, product/feature, technical docs, editorial blog; [live study](https://flexmap.ai/docs-vs-blog-vs-pricing-ai-search/)).
- [`exports/all-categories-citations.csv`](./exports/all-categories-citations.csv): All 1990 latest US Google AI Overview citation rows across 240 buyer searches (`category,query,slot,domain,role,title,url,best_organic_rank`).
- [`exports/all-categories-history.csv`](./exports/all-categories-history.csv): Time-series historical citation snapshots for drift analysis.
- [`exports/audits-directory.csv`](./exports/audits-directory.csv): All 80 audited B2B software categories rolled up across 5 software sectors ([live directory](https://flexmap.ai/audits/)).
- [`exports/review-sites-ai-overviews.csv`](./exports/review-sites-ai-overviews.csv): 11 software review, launch, and analyst directories across all 80 SaaS categories, DevTools SERPs, and PostHog specimen (113/1990 SaaS slots, 117/2150 corpus; [live study](https://flexmap.ai/review-sites-ai-overviews/)).
- [`exports/saas-vendor-leaderboard.csv`](./exports/saas-vendor-leaderboard.csv): All 635 tracked B2B SaaS vendor domains ranked by own-category, cross-category, and inline entity link visibility ([live leaderboard](https://flexmap.ai/saas-vendor-leaderboard/)).
- [`exports/developer-communities-ai-overviews.csv`](./exports/developer-communities-ai-overviews.csv): 11 publishing and developer community hosts across all 80 SaaS categories, DevTools SERPs, and PostHog specimen (116/1990 SaaS slots, 129/2150 corpus; [live study](https://flexmap.ai/developer-communities-ai-overviews/)).
- [`exports/reddit-ai-overview-citations.csv`](./exports/reddit-ai-overview-citations.csv): All 180 recorded Reddit Google AI Overview citations (162 across 75/80 SaaS categories & 87 subreddits, plus developer SERP and specimen cohorts; [live study](https://flexmap.ai/reddit-ai-overview-citations/)).
- [`exports/crawler-census.csv`](./exports/crawler-census.csv): HTTP census of 635 tracked SaaS vendor domains (`/llms.txt` byte sizes, `robots.txt` bot policies, and AI Overview citation counts; [live census](https://flexmap.ai/census/)).
- [`exports/citation-patterns.csv`](./exports/citation-patterns.csv): All 1990 citation rows tagged by source bucket, URL blueprint, subreddit, and YouTube framing ([live study](https://flexmap.ai/patterns/)).
- [`exports/specimen-posthog-citations.csv`](./exports/specimen-posthog-citations.csv): Complete 10-query PostHog vs Amplitude sample teardown ledger (62 rows; [live specimen](https://flexmap.ai/specimen/)).
- [`exports/ai-overview-rank-gap.csv`](./exports/ai-overview-rank-gap.csv): 240-query Organic Rank #1 vs Google AI Overview skip and rank-tier ledger ([live study](https://flexmap.ai/ai-overview-rank-gap/)).
- [`exports/ai-overviews-tracking.csv`](./exports/ai-overviews-tracking.csv): 16-category paired 48-hour AI Overview domain turnover and vendor slot drift ledger ([live study](https://flexmap.ai/ai-overviews-tracking/)).
- [`exports/developer-tool-serps.csv`](./exports/developer-tool-serps.csv): 98-row live US Google AI Overview citation ledger across 10 developer tool comparisons ([live study](https://flexmap.ai/developer-tool-serps/)).
- [`exports/brand-links-vs-citations.csv`](./exports/brand-links-vs-citations.csv): All 1220 inline AI Overview brand/entity links cross-referenced with grounding rail citations ([live study](https://flexmap.ai/brand-links-vs-citations/)).
- [`exports/discovery-vs-comparison-serps.csv`](./exports/discovery-vs-comparison-serps.csv): 240-query discovery ("best X") vs head-to-head ("A vs B") citation density ledger ([live study](https://flexmap.ai/discovery-vs-comparison-serps/)).
- [`exports/third-party-publishers.csv`](./exports/third-party-publishers.csv): All 777 cited third-party domains enriched with live `/robots.txt` and `/llms.txt` crawler policies for the 167 multi-slot publishers ([live study](https://flexmap.ai/third-party-publishers/)).
- [`exports/youtube-timestamp-citations.csv`](./exports/youtube-timestamp-citations.csv): All 470 YouTube Google AI Overview citations parsed for `&t=` second offsets ([live study](https://flexmap.ai/youtube-timestamp-citations/)).
- [`exports/people-also-ask.csv`](./exports/people-also-ask.csv): All 824 verbatim US SaaS Google People Also Ask follow-up questions ([live study](https://flexmap.ai/people-also-ask/)).
- [`exports/geo-playbook.csv`](./exports/geo-playbook.csv): All 415 inline-linked yet uncited SaaS vendor appearances mapped to traceable GEO remediation checks ([live playbook](https://flexmap.ai/geo-playbook/)).
- [`domain-index.json`](./domain-index.json): Cross-category domain slot totals (1060 cited/linked domains + 452 organic-only top-10 domains, enriched with 635-domain vendor crawler census metadata).
- Live feeds: https://flexmap.ai/rss.xml · https://flexmap.ai/llms.txt (full corpus: https://flexmap.ai/llms-full.txt).

## 80 Audited Categories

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
| APM & Tracing | https://flexmap.ai/audits/apm-observability/ | [`exports/apm-observability-citations.csv`](./exports/apm-observability-citations.csv) |
| Cloud FinOps | https://flexmap.ai/audits/finops-cloud-cost/ | [`exports/finops-cloud-cost-citations.csv`](./exports/finops-cloud-cost-citations.csv) |
| MLOps & Registries | https://flexmap.ai/audits/mlops-experiment-tracking/ | [`exports/mlops-experiment-tracking-citations.csv`](./exports/mlops-experiment-tracking-citations.csv) |
| Distributed SQL | https://flexmap.ai/audits/serverless-mysql-proxies/ | [`exports/serverless-mysql-proxies-citations.csv`](./exports/serverless-mysql-proxies-citations.csv) |
| API Security | https://flexmap.ai/audits/api-security-bot-management/ | [`exports/api-security-bot-management-citations.csv`](./exports/api-security-bot-management-citations.csv) |
| Privileged Access | https://flexmap.ai/audits/privileged-access-pam/ | [`exports/privileged-access-pam-citations.csv`](./exports/privileged-access-pam-citations.csv) |
| Cloud SIEM & SOC | https://flexmap.ai/audits/siem-cloud-soc/ | [`exports/siem-cloud-soc-citations.csv`](./exports/siem-cloud-soc-citations.csv) |
| Sales Engagement | https://flexmap.ai/audits/sales-engagement-platforms/ | [`exports/sales-engagement-platforms-citations.csv`](./exports/sales-engagement-platforms-citations.csv) |
| HRIS & People Ops | https://flexmap.ai/audits/hris-people-platforms/ | [`exports/hris-people-platforms-citations.csv`](./exports/hris-people-platforms-citations.csv) |
| Product Roadmapping | https://flexmap.ai/audits/product-roadmapping-feedback/ | [`exports/product-roadmapping-feedback-citations.csv`](./exports/product-roadmapping-feedback-citations.csv) |
| CLI Coding Agents | https://flexmap.ai/audits/cli-coding-agents/ | [`exports/cli-coding-agents-citations.csv`](./exports/cli-coding-agents-citations.csv) |
| MCP & Agent Toolkits | https://flexmap.ai/audits/mcp-agent-toolkits/ | [`exports/mcp-agent-toolkits-citations.csv`](./exports/mcp-agent-toolkits-citations.csv) |
| LLM Inference APIs | https://flexmap.ai/audits/llm-inference-apis/ | [`exports/llm-inference-apis-citations.csv`](./exports/llm-inference-apis-citations.csv) |
| LLM Evals & Guardrails | https://flexmap.ai/audits/llm-evals-redteaming/ | [`exports/llm-evals-redteaming-citations.csv`](./exports/llm-evals-redteaming-citations.csv) |
| DSPM & Data Security | https://flexmap.ai/audits/dspm-data-security/ | [`exports/dspm-data-security-citations.csv`](./exports/dspm-data-security-citations.csv) |
| Identity Governance | https://flexmap.ai/audits/identity-governance-iga/ | [`exports/identity-governance-iga-citations.csv`](./exports/identity-governance-iga-citations.csv) |
| Reverse ETL | https://flexmap.ai/audits/reverse-etl-activation/ | [`exports/reverse-etl-activation-citations.csv`](./exports/reverse-etl-activation-citations.csv) |
| Product Onboarding | https://flexmap.ai/audits/product-adoption-onboarding/ | [`exports/product-adoption-onboarding-citations.csv`](./exports/product-adoption-onboarding-citations.csv) |
| Revenue Intelligence | https://flexmap.ai/audits/revenue-conversation-intelligence/ | [`exports/revenue-conversation-intelligence-citations.csv`](./exports/revenue-conversation-intelligence-citations.csv) |
| ITSM & Service Desk | https://flexmap.ai/audits/itsm-enterprise-service-desk/ | [`exports/itsm-enterprise-service-desk-citations.csv`](./exports/itsm-enterprise-service-desk-citations.csv) |

## License, Sister Observatory & Contact

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to https://flexmap.ai/.
- **LatteMap (Empirical AI Model & Workflow Observatory):** https://lattemap.ai/ ([`lattemap/lattemap-benchmarks`](https://github.com/lattemap/lattemap-benchmarks))
- **X:** https://x.com/lattemapai · **YouTube:** https://www.youtube.com/@lattemapai · **Threads:** https://www.threads.net/@lattemap.ai · **Instagram:** https://www.instagram.com/lattemap.ai/
- **Custom Domain Teardown ($29):** https://flexmap.ai/#order (`audit@flexmap.ai`)
