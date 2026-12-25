# XSI-Ai paid Apify catalog

Public site: https://xsi-ai.com

Node client, installable from GitHub: https://github.com/xsi-hq/paid-apify-client
Local MCP server: https://github.com/xsi-hq/paid-apify-mcp

Hugging Face dataset: https://huggingface.co/datasets/xsi-ai/paid-apify-catalog

This public catalog lists 22 existing paid Apify Actors from https://apify.com/xsi and the GitHub Action that runs each Actor.

The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

Machine-readable files: [catalog.json](catalog.json) and [catalog.csv](catalog.csv).

| Actor | GitHub Action | n8n workflow |
|---|---|---|
| [PDF to Markdown for AI & RAG: Tables, OCR, Chunks](https://apify.com/xsi/pdf-to-markdown) | [pdf-to-markdown-action](https://github.com/xsi-hq/pdf-to-markdown-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/pdf-to-markdown-action/main/n8n/pdf-to-markdown-n8n.json) |
| [Sitemap URL Extractor: All URLs, Lastmod & Status](https://apify.com/xsi/sitemap-url-extractor) | [sitemap-url-extractor-action](https://github.com/xsi-hq/sitemap-url-extractor-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/sitemap-url-extractor-action/main/n8n/sitemap-url-extractor-n8n.json) |
| [Career Site Jobs API: Company Job Postings Feed](https://apify.com/xsi/ats-jobs-api) | [ats-jobs-api-action](https://github.com/xsi-hq/ats-jobs-api-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/ats-jobs-api-action/main/n8n/ats-jobs-api-n8n.json) |
| [Tech Stack Detector: BuiltWith & Wappalyzer Alternative](https://apify.com/xsi/tech-stack-detector) | [tech-stack-detector-action](https://github.com/xsi-hq/tech-stack-detector-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/tech-stack-detector-action/main/n8n/tech-stack-detector-n8n.json) |
| [Domain Availability Checker: RDAP Lookup & Expiry](https://apify.com/xsi/domain-rdap-checker) | [domain-rdap-checker-action](https://github.com/xsi-hq/domain-rdap-checker-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/domain-rdap-checker-action/main/n8n/domain-rdap-checker-n8n.json) |
| [Website Brand Kit: Logo, Colors, Fonts & Socials](https://apify.com/xsi/website-brand-kit) | [website-brand-kit-action](https://github.com/xsi-hq/website-brand-kit-action) |  |
| [SaaS Pricing Page Extractor: Plans, Prices & Limits to JSON](https://apify.com/xsi/saas-pricing-page-extractor) | [saas-pricing-page-extractor-action](https://github.com/xsi-hq/saas-pricing-page-extractor-action) |  |
| [Official Company Registries: France SIRENE + GLEIF LEI](https://apify.com/xsi/official-company-registries) | [official-company-registries-action](https://github.com/xsi-hq/official-company-registries-action) |  |
| [AI Agent & AI Search Readiness Audit: llms.txt, Schema](https://apify.com/xsi/agent-readiness-audit) | [agent-readiness-audit-action](https://github.com/xsi-hq/agent-readiness-audit-action) |  |
| [Web Bot Auth Monitor: JWKS, Agent Card, Key Health](https://apify.com/xsi/web-bot-auth-identity-monitor) | [web-bot-auth-identity-monitor-action](https://github.com/xsi-hq/web-bot-auth-identity-monitor-action) |  |
| [MCP Conformance & Interop QA: Auth, Staging vs Prod](https://apify.com/xsi/mcp-remote-conformance-interop-qa) | [mcp-remote-conformance-interop-qa-action](https://github.com/xsi-hq/mcp-remote-conformance-interop-qa-action) |  |
| [ERC-8004 Agent Registration Validator](https://apify.com/xsi/erc8004-agent-registration-validator) | [erc8004-agent-registration-validator-action](https://github.com/xsi-hq/erc8004-agent-registration-validator-action) |  |
| [AGENTS.md Validator: Coding-Agent Instructions QA](https://apify.com/xsi/agents-md-validator) | [agents-md-validator-action](https://github.com/xsi-hq/agents-md-validator-action) |  |
| [Agent Skills Discovery: SKILL.md Index Finder](https://apify.com/xsi/agent-skills-discovery) | [agent-skills-discovery-action](https://github.com/xsi-hq/agent-skills-discovery-action) |  |
| [MCP Server Card Validator: .well-known/mcp.json QA](https://apify.com/xsi/mcp-server-card-validator) | [mcp-server-card-validator-action](https://github.com/xsi-hq/mcp-server-card-validator-action) |  |
| [OAuth Protected Resource Validator for MCP (RFC 9728)](https://apify.com/xsi/oauth-protected-resource-validator) | [oauth-protected-resource-validator-action](https://github.com/xsi-hq/oauth-protected-resource-validator-action) |  |
| [C2PA & AI Disclosure Validator: Credentials, IPTC, Diff](https://apify.com/xsi/c2pa-ai-disclosure-validator) | [c2pa-ai-disclosure-validator-action](https://github.com/xsi-hq/c2pa-ai-disclosure-validator-action) |  |
| [x402 Payment Verifier: 402, Bazaar, Expected vs Observed](https://apify.com/xsi/x402-payment-requirements-verifier) | [x402-payment-requirements-verifier-action](https://github.com/xsi-hq/x402-payment-requirements-verifier-action) |  |
| [Agent Tool Schema Linter: Strict, MCP, Anthropic, Gemini](https://apify.com/xsi/agent-tool-schema-linter) | [agent-tool-schema-linter-action](https://github.com/xsi-hq/agent-tool-schema-linter-action) |  |
| [MCP Tool Change & Agent Skills Security Monitor](https://apify.com/xsi/mcp-tool-change-monitor) | [mcp-tool-change-monitor-action](https://github.com/xsi-hq/mcp-tool-change-monitor-action) |  |
| [OpenAPI Spec Finder & Breaking-Change Diff + Agent Tools](https://apify.com/xsi/openapi-spec-finder-diff) | [openapi-spec-finder-diff-action](https://github.com/xsi-hq/openapi-spec-finder-diff-action) |  |
| [Federal Register and eCFR for AI Agents](https://apify.com/xsi/federal-register-ecfr-for-agents) | [federal-register-ecfr-for-agents-action](https://github.com/xsi-hq/federal-register-ecfr-for-agents-action) |  |

Paused Actors are not listed.

## License

MIT
