# 2027 US SaaS Sales Tax, Economic Nexus & CA SB 122 Seat Apportionment Kit

> **Diagnostic-First Positioning (Free Sample Calculator -> Paid Full Remediation):** This MIT kit diagnoses 2027 CA SB 122 exposure on sample seat splits. For full-stack vendor auditing, offline 2027 SaaS/API migration kits (**$29**), or **48h async finance/workflow remediation ($149, zero calls)**, upgrade via [itch.io ($29 Pack)](https://jintaoauto.itch.io/api-sunset-2027-migration-pack?utm_source=github&utm_medium=readme&utm_campaign=diagnostic_paywall) or [Contra ($149 Async)](https://contra.com/w/w_wa_m1lqs6cs?utm_source=github&utm_medium=readme&utm_campaign=diagnostic_paywall).


[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MCP Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue.svg)](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-Try%20Pre--Filled%20Demo-00A88F.svg)](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp)
[![Jurisdictions](https://img.shields.io/badge/US%20Jurisdictions-All%2051%20(50%20States%20%2B%20DC)-purple.svg)](data/us_saas_sales_tax_2027_summary.csv)
[![Pricing](https://img.shields.io/badge/Pricing-%240.005%E2%80%93%240.015%2Fcall%20PPE-orange.svg)](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jintao818-us-saas-sales-tax-2027-ca-sb122-kit-535595ab/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jintao818-us-saas-sales-tax-2027-ca-sb122-kit-535595ab)

Open-source quick-reference matrix & sample CSV templates covering **all 51 US jurisdictions (50 states + DC)** heading into 2027—including **California SB 122** (up to `10.25%` Los Angeles / `8.625%` San Francisco), **Colorado home-rule cities**, **Texas 80% taxable base**, **Illinois Chicago 11% PPLT**, **Maryland 3% HB 352**, and **NOMAD 0% states** (`DE`, `MT`, `NH`, `OR`).

> **1-Click Pre-Filled Cloud Tryout (Zero Setup):** Open **[US SaaS Sales Tax Nexus MCP on Apify Store](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp)** and click **Start** to run a live pre-filled CA SB 122 seat-apportionment & 51-state nexus audit in ~3 seconds. Pay-Per-Event only (`$0.005–$0.015/call`, zero monthly subscription).

> **Disclaimer:** Informational tax-estimation and nexus-screening reference only; not formal legal or CPA advice.


## Zero-Config 1-Click Cloud Demo (Pre-Filled $120k / 10-Seat Team)

| Path | Setup | What Runs Immediately | Cost | Direct Link |
| :--- | :---: | :--- | :---: | :--- |
| **1-Click Pre-Filled Demo (Apify Store)** | **0 sec** | Pre-filled `$120k` / 10-seat (3 CA + 7 OR) team — click **Start** for instant 2027 CA SB 122 tax shock delta & multi-state apportionment savings | **~$0.03/run** (covered ~160x by Apify's free `$5/mo` credit) | [Run Pre-Filled CA SB 122 Demo](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp?utm_source=github&utm_medium=readme&utm_campaign=zero_config_sync) |
| **Full 51-Jurisdiction Nexus / Standby MCP** | **Paste JSON/CSV or `/mcp`** | Audit up to 500 SaaS vendors or check economic nexus across all 50 US states + DC | **$0.005–$0.015/call** (Pay-Per-Event) | [Open Apify MCP Server](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp?utm_source=github&utm_medium=readme&utm_campaign=zero_config_sync) |

## Free Local Starter Kit vs. Hosted Apify Cloud MCP (Pricing & Capabilities)

| Capability | Free Open-Source Kit (This Repo) | Hosted Apify Cloud MCP (Pay-Per-Event) |
| :--- | :---: | :---: |
| **51-Jurisdiction Reference Summary CSV** | Included (MIT) | Included + Full Local Rate & Statutory Logic |
| **Multi-State Seat Apportionment (CA SB 122 / TX 80% / Chicago 11%)** | Manual Lookup | **Automated (`$0.01/run`)** |
| **Economic Nexus Threshold Screening (`SALES_ONLY` / `OR` / `AND`)** | Static Table | **Automated (`$0.005/lookup`)** |
| **Full SaaS Subscription Stack CSV Tax Audit** | Sample CSV Only | **Automated (`$0.015/audit`)** |
| **Cursor / Claude Desktop / n8n Remote `/mcp`** | — | **Instant Standby Streamable HTTP `/mcp`** |
| **Monthly Subscription / Seat Fee** | `$0` | **`$0/mo` (Strict Pay-Per-Event; invalid inputs never charged)** |

## Live Cloud MCP Server (Cursor, Claude Desktop & n8n · Pay-Per-Event)

Run automated multi-state seat apportionment, economic nexus threshold alerts (`SALES_ONLY` / `OR` / `AND`), and full SaaS subscription CSV audits directly from AI agents or n8n workflows:

- **Apify Store (Live · Pay-Per-Event Active):** [US SaaS Sales Tax Nexus & 2027 CA SB 122 Apportionment MCP](https://apify.com/jintao/us-saas-sales-tax-nexus-mcp)
- **Standby Streamable HTTP `/mcp` Endpoint:** `https://jintao--us-saas-sales-tax-nexus-mcp.apify.actor/mcp`
- **Transparent Pricing (No Monthly Subscription):** `$0.005` per `check_us_saas_nexus_and_taxability` lookup, `$0.01` per `calculate_saas_seat_apportionment` run, `$0.015` per `audit_saas_stack_tax_exposure` CSV/stack audit (`$0.02` Standard Actor start; not charged on Standby `/mcp` calls).

### Connect in Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "us-saas-sales-tax-nexus": {
      "url": "https://jintao--us-saas-sales-tax-nexus-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Connect in Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "us-saas-sales-tax-nexus": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://jintao--us-saas-sales-tax-nexus-mcp.apify.actor/mcp",
        "--header",
        "Authorization: Bearer <YOUR_APIFY_TOKEN>"
      ]
    }
  }
}
```

### Connect in n8n (`MCP Client Tool` Node)

- **Endpoint:** `https://jintao--us-saas-sales-tax-nexus-mcp.apify.actor/mcp`
- **Auth:** Header `Authorization: Bearer <YOUR_APIFY_TOKEN>`
- **Exposed Tools:** `check_us_saas_nexus_and_taxability`, `calculate_saas_seat_apportionment`, `audit_saas_stack_tax_exposure`

## High-Watch 2026–2027 Jurisdictions (`6` States)

| State | B2B SaaS Taxability | Base / Max Combined Rate | Economic Nexus | Official DOR |
| :--- | :--- | :---: | :--- | :--- |
| **CA (California)** | `PENDING_2027_EXPANSION` | 7.25% / 10.75% | $500,000 | https://www.cdtfa.ca.gov/taxes-and-fees/sales-and-use-tax.htm |
| **CO (Colorado)** | `PARTIAL_LOCAL` | 2.9% / 11.2% | $100,000 | https://tax.colorado.gov/sales-use-tax |
| **IL (Illinois)** | `PARTIAL_LOCAL` | 6.25% / 11.0% | $100,000 | https://tax.illinois.gov/research/taxinformation/sales.html |
| **LA (Louisiana)** | `EXEMPT` | 5.0% / 12.0% | $100,000 | https://revenue.louisiana.gov/SalesTax |
| **MD (Maryland)** | `TAXABLE_DISCOUNTED` | 6.0% / 6.0% | $100,000 OR 200 txns | https://www.marylandtaxes.gov/business/sales-use/index.php |
| **WA (Washington)** | `TAXABLE` | 6.5% / 10.6% | $100,000 | https://dor.wa.gov/taxes-rates/retail-sales-tax |

## All 51 US Jurisdictions Summary (`data/us_saas_sales_tax_2027_summary.csv`)

Full machine-readable summary CSV (`51` rows including `5` zero-state-sales-tax NOMAD/AK jurisdictions) and a ready-to-run `sample_saas_stack.csv` are included in this repository.

## Companion 2026–2027 Tax, Bookkeeping & Ops MCP Suite (All Pay-Per-Event Active)

- **Stripe & Shopify 2026 Form 1099-K & Payout Fee Reconciler MCP**: [Apify Store](https://apify.com/jintao/stripe-shopify-1099k-reconciler-mcp) | [MIT Starter Kit](https://github.com/jintao818/stripe-shopify-1099k-2026-kit)
- **Etsy CSV & IRS Schedule C Reconciler MCP**: [Apify Store](https://apify.com/jintao/etsy-csv-schedule-c-reconciler-mcp) | [MIT Starter Kit](https://github.com/jintao818/etsy-schedule-c-2026-reconciler-kit)
- **2027 AI API & SaaS Sunset Auditor MCP** (`201` rules / `27` providers): [Apify Store](https://apify.com/jintao/api-sunset-2027-auditor-mcp) | [MIT n8n Templates](https://github.com/jintao818/n8n-2027-api-sunset-auditor)
- **Website UX, Broken-Link & SEO Lead Audit MCP**: [Apify Store](https://apify.com/jintao/website-ux-lead-audit-mcp)

## License

MIT License.
