# AI IntelliCore Limited

> Institutional-grade quantitative risk analytics, built AI-native.

We design and operate proprietary signal systems that turn noisy market, macro, and media data into structured, calibrated intelligence — exposed through web dashboards, a Signals API, and a public MCP server any AI assistant can reason over directly.

## What we build

| Product | Audience | Home |
|---|---|---|
| **FinTurb** — systemic-risk dashboards, regime monitors, liquidity intelligence | Family offices, CIOs, quant desks | [finturb.com](https://www.finturb.com) |
| **RiskRegime** — regime research, backtests, and analyst commentary | Active investors, researchers | [riskregime.com](https://www.riskregime.com) |
| **FinTurb Analytics MCP** — 26 tools + 3 resources for Claude, ChatGPT, Cursor, and any MCP-compliant client | Anyone with an AI assistant | [finturb.com/mcp-access](https://www.finturb.com/mcp-access) · [repo ↓](https://github.com/ai-intellicore/finturb-mcp) |
| **FinTurb Signals API** — authenticated REST endpoints for the same signal stack | Institutional integrations | [api.finturb.com](https://api.finturb.com) |

## The eight pillars

Every product above reads from the same nightly signal pipeline (00:05–04:05 UTC) organised into eight analytic pillars:

1. **Composite risk monitor** — 0–100 regime score with AR / turbulence / GDELT decomposition, extended by a 4-way liquidity gate.
2. **Financial turbulence** — cross-asset covariance regime with Markov transition probabilities.
3. **Systemic fragility** — three-tier Absorption Ratio alerts plus per-asset PC1 / PC2 eigenvector history.
4. **Media sentiment** — GDELT-derived tone, volume, and outliers across 27+ assets plus a global geopolitical tension gauge.
5. **Global liquidity** — GLI composite with policy / private-sector / cross-border sub-indices and regional breakdown.
6. **Statistical arbitrage** — 550+ security scanner for oversold and overbought mean-reversion candidates.
7. **AI-generated intelligence** — cross-pillar briefings and narrative commentary, clearly flagged as `synthesized` vs `deterministic`.
8. **Supporting analytics** — multi-year asset-class returns and a RAG stablecoin scorecard.

## Output contract

Every MCP response — and every API payload — carries:

- `summary` · one-line human-readable headline
- `generation_mode` · `deterministic` or `synthesized` provenance flag
- `file_modified` · ISO timestamp of the underlying data file

So consumers can reason from a dense headline, drill into structured fields for precision, and verify freshness at the point of use. No silent hallucination layers, no stale caches.

## Get started

**With Claude, ChatGPT, or any MCP client** — paste `https://mcp-mkic.pythonanywhere.com/mcp` into your connector settings. 50 free queries per 48 h. Full setup guides live in [finturb-mcp/docs](https://github.com/ai-intellicore/finturb-mcp/tree/main/docs).

**For institutional integrations** — [api.finturb.com](https://api.finturb.com) or reach out at [tk.intellicore.ai@gmail.com](mailto:tk.intellicore.ai@gmail.com).

## Contact

- **Email:** tk.intellicore.ai@gmail.com
- **Web:** [finturb.com](https://www.finturb.com)
- **Entity:** AI IntelliCore Limited — registered in the Republic of Cyprus

---

*The Model Context Protocol is a trademark of Anthropic PBC. Past performance is not indicative of future results. All information provided is for research and informational purposes only and does not constitute investment advice.*
