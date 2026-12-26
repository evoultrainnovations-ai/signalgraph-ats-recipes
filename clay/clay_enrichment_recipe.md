# Clay Recipe: 1-Call Hiring Intent + JD Tech Stack + SEC Form D Enrichment ($0.008 / Matched Account)

Because **SignalGraph-ATS** charges **$0.00 actor start fee** and **$0.00 on misses**, it plugs cleanly into Clay's native **Run Apify Actor** enrichment column without burning start fees on every row.

## Setup (60 Seconds)
1. In your Clay company table (with a `Domain` column), click **Add Enrichment -> Apify -> Run Actor**.
2. Select **`signalgraph-ats`** (`mode: enrich_companies`).
3. Paste this Input JSON mapping your Clay `Domain` column:
```json
{
  "mode": "enrich_companies",
  "companies": ["{{Domain}}"],
  "includeSecFormD": true,
  "includeCareerPageSniff": true,
  "includeSampleJobs": true,
  "maxResults": 1
}
```
4. Click **Add as Column** on the returned fields:
   - `intentScore` (`0–100`) & `intentTier` (`HOT` / `WARM` / `COOL`)
   - `buyingTriggers` (`FRESH_FORM_D_RAISE`, `REVOPS_GTM_BUILD`, `EXEC_GTM_HIRE`, `SECURITY_COMPLIANCE_PUSH`, `AI_DATA_SURGE`)
   - `topTechStack` (evidence-backed tools extracted straight from live JDs)
   - `fundingAmountSoldUsd` + `fundingMatchConfidence`
   - `gtmSummary` (drop directly into your Claygent / outbound first-line prompt!)

## Cost Comparison
- Traditional Clay waterfall (Jobs API + Technographics + Funding API): **$0.08–$0.25 / row** (3–8 credits).
- **SignalGraph-ATS** single call: **$0.008 / matched company** (`$0.00` if no ATS or Form D match).
