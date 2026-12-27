# XSI-Ai paid Apify catalog

Public site: https://xsi-ai.com

Node client, installable from GitHub: https://github.com/xsi-hq/paid-apify-client
Local MCP server: https://github.com/xsi-hq/paid-apify-mcp

Hugging Face dataset: https://huggingface.co/datasets/xsi-ai/paid-apify-catalog
Postman collection, importable Collection v2.1 for the 22 paid Actors: https://github.com/xsi-hq/paid-apify-postman
Runnable client examples in curl, Node and Python for the 22 paid Actors: https://github.com/xsi-hq/paid-apify-examples (page: https://xsi-hq.github.io/paid-apify-examples/)
Bruno collection, importable API-client collection for the 22 paid Actors: https://github.com/xsi-hq/paid-apify-bruno (page: https://xsi-hq.github.io/paid-apify-bruno/)
Browser runner and Colab notebook, run one of the 22 paid Actors with your own Apify token: https://xsi-hq.github.io/paid-apify-runner/ (notebook: https://colab.research.google.com/github/xsi-hq/paid-apify-runner/blob/main/paid-apify-runner.ipynb)
Command-line tool, list or run the 22 paid Actors with your own Apify token: https://github.com/xsi-hq/paid-apify-cli (page: https://xsi-hq.github.io/paid-apify-cli/)
OpenAPI description, for AI agents and API clients that load OpenAPI operations as tools, run the 22 paid Actors with your own Apify token: https://xsi-hq.github.io/paid-apify-openapi/openapi.json (page: https://xsi-hq.github.io/paid-apify-openapi/)
Insomnia collection, import the 22 paid Actors and run them with your own Apify token: https://xsi-hq.github.io/paid-apify-insomnia/xsi-ai-paid-apify.insomnia.json (page: https://xsi-hq.github.io/paid-apify-insomnia/)
Hoppscotch collection, import the 22 paid Actors and run them with your own Apify token: https://xsi-hq.github.io/paid-apify-hoppscotch/xsi-ai-paid-apify.hoppscotch.json (page: https://xsi-hq.github.io/paid-apify-hoppscotch/)

This public catalog lists 22 existing paid Apify Actors from https://apify.com/xsi and the GitHub Action that runs each Actor.

The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

Machine-readable files: [catalog.json](catalog.json) and [catalog.csv](catalog.csv).

| Actor | GitHub Action | n8n workflow |
|---|---|---|
| [Career Site Jobs API: 405,000+ jobs / 17,900+ career sites, $1.50/1,000 until 9 Jan 2027](https://apify.com/xsi/ats-jobs-api) | [ats-jobs-api-action](https://github.com/xsi-hq/ats-jobs-api-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/ats-jobs-api-action/main/n8n/ats-jobs-api-n8n.json) |
| [PDF to Markdown for AI & RAG: Tables, OCR, Chunks](https://apify.com/xsi/pdf-to-markdown) | [pdf-to-markdown-action](https://github.com/xsi-hq/pdf-to-markdown-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/pdf-to-markdown-action/main/n8n/pdf-to-markdown-n8n.json) |
| [Sitemap URL Extractor: All URLs, Lastmod & Status](https://apify.com/xsi/sitemap-url-extractor) | [sitemap-url-extractor-action](https://github.com/xsi-hq/sitemap-url-extractor-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/sitemap-url-extractor-action/main/n8n/sitemap-url-extractor-n8n.json) |
| [Tech Stack Detector: BuiltWith & Wappalyzer Alternative](https://apify.com/xsi/tech-stack-detector) | [tech-stack-detector-action](https://github.com/xsi-hq/tech-stack-detector-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/tech-stack-detector-action/main/n8n/tech-stack-detector-n8n.json) |
| [Domain Availability Checker: RDAP Lookup & Expiry](https://apify.com/xsi/domain-rdap-checker) | [domain-rdap-checker-action](https://github.com/xsi-hq/domain-rdap-checker-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/domain-rdap-checker-action/main/n8n/domain-rdap-checker-n8n.json) |
| [Website Brand Kit: Logo, Colors, Fonts & Socials](https://apify.com/xsi/website-brand-kit) | [website-brand-kit-action](https://github.com/xsi-hq/website-brand-kit-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/website-brand-kit-action/main/n8n/website-brand-kit-n8n.json) |
| [SaaS Pricing Page Extractor: Plans, Prices & Limits to JSON](https://apify.com/xsi/saas-pricing-page-extractor) | [saas-pricing-page-extractor-action](https://github.com/xsi-hq/saas-pricing-page-extractor-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/saas-pricing-page-extractor-action/main/n8n/saas-pricing-page-extractor-n8n.json) |
| [Official Company Registries: France SIRENE + GLEIF LEI](https://apify.com/xsi/official-company-registries) | [official-company-registries-action](https://github.com/xsi-hq/official-company-registries-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/official-company-registries-action/main/n8n/official-company-registries-n8n.json) |
| [AI Agent & AI Search Readiness Audit: llms.txt, Schema](https://apify.com/xsi/agent-readiness-audit) | [agent-readiness-audit-action](https://github.com/xsi-hq/agent-readiness-audit-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/agent-readiness-audit-action/main/n8n/agent-readiness-audit-n8n.json) |
| [Web Bot Auth Monitor: JWKS, Agent Card, Key Health](https://apify.com/xsi/web-bot-auth-identity-monitor) | [web-bot-auth-identity-monitor-action](https://github.com/xsi-hq/web-bot-auth-identity-monitor-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/web-bot-auth-identity-monitor-action/main/n8n/web-bot-auth-identity-monitor-n8n.json) |
| [MCP Conformance & Interop QA: Auth, Staging vs Prod](https://apify.com/xsi/mcp-remote-conformance-interop-qa) | [mcp-remote-conformance-interop-qa-action](https://github.com/xsi-hq/mcp-remote-conformance-interop-qa-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/mcp-remote-conformance-interop-qa-action/main/n8n/mcp-remote-conformance-interop-qa-n8n.json) |
| [ERC-8004 Agent Registration Validator](https://apify.com/xsi/erc8004-agent-registration-validator) | [erc8004-agent-registration-validator-action](https://github.com/xsi-hq/erc8004-agent-registration-validator-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/erc8004-agent-registration-validator-action/main/n8n/erc8004-agent-registration-validator-n8n.json) |
| [AGENTS.md Validator: Coding-Agent Instructions QA](https://apify.com/xsi/agents-md-validator) | [agents-md-validator-action](https://github.com/xsi-hq/agents-md-validator-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/agents-md-validator-action/main/n8n/agents-md-validator-n8n.json) |
| [Agent Skills Discovery: SKILL.md Index Finder](https://apify.com/xsi/agent-skills-discovery) | [agent-skills-discovery-action](https://github.com/xsi-hq/agent-skills-discovery-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/agent-skills-discovery-action/main/n8n/agent-skills-discovery-n8n.json) |
| [MCP Server Card Validator: .well-known/mcp.json QA](https://apify.com/xsi/mcp-server-card-validator) | [mcp-server-card-validator-action](https://github.com/xsi-hq/mcp-server-card-validator-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/mcp-server-card-validator-action/main/n8n/mcp-server-card-validator-n8n.json) |
| [OAuth Protected Resource Validator for MCP (RFC 9728)](https://apify.com/xsi/oauth-protected-resource-validator) | [oauth-protected-resource-validator-action](https://github.com/xsi-hq/oauth-protected-resource-validator-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/oauth-protected-resource-validator-action/main/n8n/oauth-protected-resource-validator-n8n.json) |
| [C2PA & AI Disclosure Validator: Credentials, IPTC, Diff](https://apify.com/xsi/c2pa-ai-disclosure-validator) | [c2pa-ai-disclosure-validator-action](https://github.com/xsi-hq/c2pa-ai-disclosure-validator-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/c2pa-ai-disclosure-validator-action/main/n8n/c2pa-ai-disclosure-validator-n8n.json) |
| [x402 Payment Verifier: 402, Bazaar, Expected vs Observed](https://apify.com/xsi/x402-payment-requirements-verifier) | [x402-payment-requirements-verifier-action](https://github.com/xsi-hq/x402-payment-requirements-verifier-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/x402-payment-requirements-verifier-action/main/n8n/x402-payment-requirements-verifier-n8n.json) |
| [Agent Tool Schema Linter: Strict, MCP, Anthropic, Gemini](https://apify.com/xsi/agent-tool-schema-linter) | [agent-tool-schema-linter-action](https://github.com/xsi-hq/agent-tool-schema-linter-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/agent-tool-schema-linter-action/main/n8n/agent-tool-schema-linter-n8n.json) |
| [MCP Tool Change & Agent Skills Security Monitor](https://apify.com/xsi/mcp-tool-change-monitor) | [mcp-tool-change-monitor-action](https://github.com/xsi-hq/mcp-tool-change-monitor-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/mcp-tool-change-monitor-action/main/n8n/mcp-tool-change-monitor-n8n.json) |
| [OpenAPI Spec Finder & Breaking-Change Diff + Agent Tools](https://apify.com/xsi/openapi-spec-finder-diff) | [openapi-spec-finder-diff-action](https://github.com/xsi-hq/openapi-spec-finder-diff-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/openapi-spec-finder-diff-action/main/n8n/openapi-spec-finder-diff-n8n.json) |
| [Federal Register and eCFR for AI Agents](https://apify.com/xsi/federal-register-ecfr-for-agents) | [federal-register-ecfr-for-agents-action](https://github.com/xsi-hq/federal-register-ecfr-for-agents-action) | [workflow](https://raw.githubusercontent.com/xsi-hq/federal-register-ecfr-for-agents-action/main/n8n/federal-register-ecfr-for-agents-n8n.json) |

Paused Actors are not listed.

## License

MIT
