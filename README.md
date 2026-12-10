# 2027 US SaaS Sales Tax, Economic Nexus & CA SB 122 Seat Apportionment Kit

Open-source quick-reference matrix & sample CSV templates covering **all 51 US jurisdictions (50 states + DC)** heading into 2027—including **California SB 122** (up to `10.25%` Los Angeles / `8.625%` San Francisco), **Colorado home-rule cities**, **Texas 80% taxable base**, **Illinois Chicago 11% PPLT**, **Maryland 3% HB 352**, and **NOMAD 0% states** (`DE`, `MT`, `NH`, `OR`).

> **Disclaimer:** Informational tax-estimation and nexus-screening reference only; not formal legal or CPA advice.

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

## Companion 2027 Ops & Compliance MCPs (Pay-Per-Event)

- **2027 AI API & SaaS Sunset Auditor MCP** (`201` rules / `27` providers): [https://apify.com/jintao/api-sunset-2027-auditor-mcp](https://apify.com/jintao/api-sunset-2027-auditor-mcp)
- **Website UX, Broken-Link & SEO Lead Audit MCP**: [https://apify.com/jintao/website-ux-lead-audit-mcp](https://apify.com/jintao/website-ux-lead-audit-mcp)

## License

MIT License.
