# SignalGraph-ATS Recipes — Clay, n8n & MCP Kits (`evoultra/signalgraph-ats`)

[![M8ven Score](https://m8ven.ai/badge/mcp/evoultrainnovations-ai-signalgraph-ats-recipes-jfjt4m?v=53f99216bf314be32845cb1a0e4981ed)](https://m8ven.ai/mcp/evoultrainnovations-ai-signalgraph-ats-recipes-jfjt4m?s=readme)

Official zero-proxy integration templates for **[SignalGraph-ATS on Apify Store](https://apify.com/evoultra/signalgraph-ats)** — fusing live hiring velocity & JD tech stacks across **6 public ATS JSON APIs** (Greenhouse, Lever US/EU, Ashby, SmartRecruiters, Recruitee, Workable) with **SEC EDGAR Form D** private funding raises into one scored buying-intent JSON packet per company.

- **Zero actor start fee (`$0.00`)** — safe for row-by-row Clay tables and single-call MCP agents
- **Zero charge on misses (`$0.00`)** — pay only for verified matches (`$0.008` enriched company / `$0.015` funded+hiring lead, platform usage included)
- **Zero proxies · Zero PII** — 100% public corporate job boards & SEC EDGAR operating-company filings

---

## Included Recipes

| Integration | File | What It Does |
| :--- | :--- | :--- |
| **n8n Workflow** | [`n8n/funded_hiring_slack_alerts.json`](./n8n/funded_hiring_slack_alerts.json) | Weekday 9am SEC Form D + 6-ATS discovery -> deduplication -> Slack Block Kit alerts for `HOT` (`>=65`) leads & CRM sink for `WARM` (`50–64`) leads. |
| **Clay Enrichment** | [`clay/clay_enrichment_recipe.md`](./clay/clay_enrichment_recipe.md) | 1-column native **Run Apify Actor** enrichment replacing 3–5 waterfall steps (`$0.008/hit`, `$0` miss). |
| **MCP (Claude / Cursor / Agents)** | [`mcp/claude_cursor_mcp.json`](./mcp/claude_cursor_mcp.json) | 1-click remote Apify MCP server config exposing `evoultra/signalgraph-ats` directly to AI coding/GTM agents. |
| **Sample Output** | [`examples/sample_output.json`](./examples/sample_output.json) | Verified JSON packet showing `intentScore`, `buyingTriggers`, `topTechStack`, `activeJobCount`, `postedLast7d`, & `gtmSummary`. |

---

## Quick Start (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/evoultra~signalgraph-ats/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "enrich_companies",
    "companies": ["stripe.com", "linear.app", "openai.com"],
    "includeSecFormD": true,
    "maxResults": 10
  }'
```

## Quick Start (MCP — Claude Desktop / Cursor / OpenAI Agents)

Add [`mcp/claude_cursor_mcp.json`](./mcp/claude_cursor_mcp.json) to your MCP client config:

```json
{
  "mcpServers": {
    "apify-signalgraph-ats": {
      "url": "https://mcp.apify.com/?tools=evoultra/signalgraph-ats",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

Example agent prompt:
> *"Use signalgraph-ats to find 10 operating startups that filed a $1M+ SEC Form D in the last 30 days and are actively hiring on Greenhouse, Lever, or Ashby. Rank them by intentScore and list their JD tech stacks."*

---

## Maintained By
**EVO Ultra Labs** (`@evoultra`) · [Apify Store](https://apify.com/evoultra/signalgraph-ats) · [Glama MCP Connector](https://glama.ai/mcp/connectors/io.github.evoultrainnovations-ai/signalgraph-ats) · MIT License

[![SignalGraph-ATS MCP connector](https://glama.ai/mcp/connectors/io.github.evoultrainnovations-ai/signalgraph-ats/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.evoultrainnovations-ai/signalgraph-ats)
