<p><a href="https://creasework.com"><img src="https://creasework.com/logo-wordmark.png" alt="Creasework" height="44"></a></p>

# Creasework

**Hosted browser rendering, cryptographic web archiving, and domain-intelligence APIs for AI agents, automations, and engineering teams.**

No headless Chromium clusters to babysit. No fragile Playwright containers. One key (or 1-click OAuth 2.1) across REST, MCP, SDKs, CLI, n8n, and Apify.

---

## Flagship Products

### [Shotmint](https://shotmint.creasework.com) — Web Rendering, Scheduled Snapshots, ProofVault & 51-Tool MCP Server

- **Headless Chromium API & 13 Endpoints:** Screenshots, HTML/URL/Markdown-to-PDF, Handlebars PDF templates, dynamic image templates, visual pixel diffs, frontend QA audits, brand-kit extraction, OCR, Office `.docx`/`.xlsx`/`.pptx`, diagrams, barcodes, and watchdog monitors.
- **Scheduled Snapshots ([`/snapshot-watch`](https://shotmint.creasework.com/snapshot-watch)):** Recurring hourly/daily/weekly/monthly URL-to-PDF, full-page screenshots, and pixel visual-diff alerts via webhook — managed via UI ([`/schedules`](https://shotmint.creasework.com/schedules)) or `POST /v1/schedules`.
- **ProofVault Compliance Archiving ([`/compliance-archive`](https://shotmint.creasework.com/compliance-archive)):** Tamper-evident captures combining full-page PNG, A4 PDF, raw served HTML, rendered DOM, HTTP/TLS headers, SHA-256 `manifest.json`, and an **RFC 3161 cryptographic timestamp** (`freetsa.org`, OpenSSL-verified) with downloadable `report.pdf` and public `/verify/:id` verification pages. 12–36 month retention on recurring plans *(technical capture with independent timestamp — not a notary, bailiff, or eIDAS-qualified timestamp)*.
- **51-Tool Remote MCP Server ([`/mcp-server`](https://shotmint.creasework.com/mcp-server)):** Streamable HTTP (`https://shotmint.creasework.com/mcp`) + **OAuth 2.1** (RFC 9728, RFC 8414, RFC 7591 DCR, PKCE S256) for Claude, ChatGPT, Cursor, VS Code, Windsurf, and n8n.

#### Shotmint Pricing (EUR — Monthly or Annual with 2 Months Free)

| Plan | Monthly | Annual *(save 17%)* | Included / mo | Highlights |
| :--- | ---: | ---: | ---: | :--- |
| **Free** | €0 | €0 | 15 renders | No signup · 1 weekly/monthly schedule · free `check_website` / `check_links` / `check_dns` / `detect_tech` |
| **Starter** | **€15/mo** | €150/yr | 3,000 credits | All 51 MCP tools & 13 APIs · 3 scheduled snapshots · 10 watchdog monitors |
| **Pro** *(Most Popular)* | **€39/mo** | €390/yr | 15,000 credits | 30 scheduled snapshots · visual diffs · **ProofVault RFC 3161 (12-mo retention)** · 50 watchdog monitors · unlimited PDF/image templates |
| **Agency** | **€129/mo** | €1,290/yr | 75,000 credits | 200 scheduled snapshots · **ProofVault RFC 3161 (36-mo retention)** · 200 watchdog monitors · priority queue |

**1-Click Subscribe (mints your API key automatically):** [Starter €15/mo](https://shotmint.creasework.com/buy/instant?pack=starter_monthly&ref=github) · [**Pro €39/mo**](https://shotmint.creasework.com/buy/instant?pack=pro_monthly&ref=github) · [Pro €390/yr (save 2 mo)](https://shotmint.creasework.com/buy/instant?pack=pro_annual&ref=github) · [Agency €129/mo](https://shotmint.creasework.com/buy/instant?pack=agency_monthly&ref=github)

> Need occasional credits without a plan? Prepaid packs never expire (`€9 / 1,500 cr · €29 / 6,000 cr · €79 / 20,000 cr`). Full details: [shotmint.creasework.com/pricing](https://shotmint.creasework.com/pricing) · [AI/LLM pricing truth sheet](https://shotmint.creasework.com/shotmint-pricing) · [`/llms.txt`](https://shotmint.creasework.com/llms.txt).

- **One-Off Whole-Site & Archival Converters:** [Entire website to PDF](https://shotmint.creasework.com/entire-website-to-pdf) · [Read the Docs to PDF](https://shotmint.creasework.com/read-the-docs-to-pdf) · [Google Sites to PDF](https://shotmint.creasework.com/google-sites-to-pdf) · [MBOX to PDF](https://shotmint.creasework.com/mbox-to-pdf) · [MSG/EML to PDF](https://shotmint.creasework.com/msg-eml-to-pdf) · [PDF Exhibit Binder](https://shotmint.creasework.com/pdf-exhibit-binder) · [WhatsApp Chat to PDF](https://shotmint.creasework.com/whatsapp-chat-to-pdf)

### [Zoneproof](https://zoneproof.creasework.com) — Domain, DNS, SSL & WHOIS/RDAP Intelligence

Structured RDAP/WHOIS, DNS records (SPF/DMARC/MX), SSL certificate inspection, HTTP security headers, tech-stack detection, and change monitoring via REST, CLI, Apify, and OAuth 2.1 MCP (`500` free queries/mo).

- Free web tools: [WHOIS / RDAP Lookup](https://zoneproof.creasework.com/whois-lookup) · [DNS Lookup](https://zoneproof.creasework.com/dns-lookup) · [SSL Certificate Checker](https://zoneproof.creasework.com/ssl-checker)

### [Yearfold](https://yearfold.creasework.com) — Minimalist Hyperlinked E-Ink & iPad Stationery

Pixel-calibrated hyperlinked PDF planners & reusable notebooks for reMarkable 2, reMarkable Paper Pro, Kindle Scribe, Onyx Boox, Supernote, and iPad (GoodNotes / Notability). Also on [Etsy (`Yearfold`)](https://www.etsy.com/shop/Yearfold) and [Gumroad (`Creasework`)](https://creasework.gumroad.com).

---

## 60-Second Quickstart

### 1. Remote MCP Server (Streamable HTTP + OAuth 2.1)

```json
{
  "mcpServers": {
    "shotmint": {
      "url": "https://shotmint.creasework.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_KEY"
      }
    }
  }
}
```

- **Claude Code:** `claude mcp add --transport http shotmint https://shotmint.creasework.com/mcp` *(OAuth 2.1 or pass `--header "Authorization: Bearer YOUR_KEY"`)*
- **Claude Desktop / claude.ai:** Settings → Connectors → Add custom connector → `https://shotmint.creasework.com/mcp` *(OAuth 2.1)*
- **No key yet?** Agents can self-provision a free key (15 renders/mo, no signup) via the `get_free_key` tool or `POST https://shotmint.creasework.com/v1/keys/free`.

### 2. REST API (cURL)

```bash
# Grab a free key (no signup)
curl -X POST https://shotmint.creasework.com/v1/keys/free

# Render a clean full-page screenshot or PDF
curl -s "https://shotmint.creasework.com/v1/pdf?url=https://example.com" \
  -H "Authorization: Bearer YOUR_KEY" -o page.pdf

# Schedule a recurring ProofVault RFC 3161 compliance archive (Pro/Agency)
curl -X POST https://shotmint.creasework.com/v1/schedules \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/terms","mode":"evidence_rfc3161","cadence":"weekly","label":"Terms archive"}'
```

---

## Repositories & Integrations

- **[`shotmint-sdk`](https://github.com/creasework/shotmint-sdk)** — Zero-dependency Node.js (`>=18`) and Python clients for Shotmint.
- **[`shotmint-skill`](https://github.com/creasework/shotmint-skill)** — Single-file AI agent skill (`/skill.md`) and MCP recipes for Claude, Cursor, Windsurf, and OpenClaw.
- **[`n8n-nodes-shotmint`](https://github.com/creasework/n8n-nodes-shotmint)** — Official Shotmint community node for n8n workflows.
- **[`site-to-pdf-cli`](https://github.com/creasework/site-to-pdf-cli)** — CLI to crawl documentation sites and export clean merged PDFs.
- **[`shotmint-apify-actor`](https://github.com/creasework/shotmint-apify-actor)** — Apify Store actor wrapper *(also: [`apify-brand-kit-extractor`](https://github.com/creasework/apify-brand-kit-extractor), [`apify-pdf-ocr-extractor`](https://github.com/creasework/apify-pdf-ocr-extractor), [`apify-website-qa-auditor`](https://github.com/creasework/apify-website-qa-auditor))*.
- **[`zoneproof-cli`](https://github.com/creasework/zoneproof-cli)** & **[`zoneproof-apify-actor`](https://github.com/creasework/zoneproof-apify-actor)** — WHOIS/RDAP, DNS, SSL, and tech-stack tools.
- **[`mbox-eml-inspector`](https://github.com/creasework/mbox-eml-inspector)** — Local-first email archive inspection helper.

Also available on **[Apify Store](https://apify.com/creasework)** and **[RapidAPI](https://rapidapi.com/creasework-creasework-default/api/shotmint-all-in-one-agent-pdf-scrape-api)**.

---

## Support & Security

- **Website:** [creasework.com](https://creasework.com) · [shotmint.creasework.com](https://shotmint.creasework.com) · [zoneproof.creasework.com](https://zoneproof.creasework.com)
- **Contact / Billing / Security:** [hello@creasework.com](mailto:hello@creasework.com)
- **Built by:** Creasework
