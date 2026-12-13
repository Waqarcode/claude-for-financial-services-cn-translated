# iFind Data Source Integration Plan

## Background

The existing `china/` finance data layer depends on two free, open-source sources:

- **akshare-mcp**: A-share quotes, financial statements, industries, and indices
- **china-news-mcp**: Chinese financial news and announcements

The project needs to add iFind as a paid data source while retaining AkShare as the free fallback. The architecture should remain extensible for other providers such as Wind, Tushare, and JoinQuant.

## Requirements

### 1. iFind MCP Server

- Add a standard MCP server under `china/mcp-servers/ifind-mcp/`.
- Reuse the existing `call.py` and `call-node.js` invocation logic.
- Provide a FastMCP stdio/SSE server consistent with the existing AkShare server.
- Cover all iFind service domains: stock, fund, EDB, news, bond, global stock, and index.
- Store credentials in `mcp_config.json` and support environment-variable overrides.

### 2. Skill-Layer Updates

- Update the `china-market-data` skill to add iFind as Tier-1 paid data.
- Define source priority: iFind for precise paid data, then AkShare as fallback.
- Keep existing AkShare tools unchanged for backward compatibility.

### 3. Agent-Prompt Updates

- Add `mcp__ifind__*` tools to all four agent frontmatter definitions.
- Add iFind retrieval guidance to agent workflows.
- Update data-source priority guidance.

### 4. Managed-Agent Cookbook Updates

- Add iFind MCP toolsets and server configuration to all four `agent.yaml` files.
- Reference `IFIND_MCP_URL` and `IFIND_AUTH_TOKEN`.

### 5. Documentation and Validation

- Update `CLAUDE.md` with iFind startup instructions.
- Update `README.md` with the data-layer table.
- Add iFind validation to `check-china.py`.

## Task Status

| # | Task | File | Status |
|---|---|---|---|
| 1 | Create iFind MCP server | `china/mcp-servers/ifind-mcp/server.py` | Complete |
| 2 | Create iFind requirements | `china/mcp-servers/ifind-mcp/requirements.txt` | Complete |
| 3 | Create iFind configuration template | `china/mcp-servers/ifind-mcp/mcp_config.json` | Complete |
| 4 | Update `china-market-data` skill | `china/vertical-plugins/china-finance/skills/china-market-data/SKILL.md` | Complete |
| 5 | Update earnings reviewer | `china/agent-plugins/china-earnings-reviewer/agents/china-earnings-reviewer.md` | Complete |
| 6 | Update market researcher | `china/agent-plugins/china-market-researcher/agents/china-market-researcher.md` | Complete |
| 7 | Update model builder | `china/agent-plugins/china-model-builder/agents/china-model-builder.md` | Complete |
| 8 | Update pitch agent | `china/agent-plugins/china-pitch-agent/agents/china-pitch-agent.md` | Complete |
| 9 | Update four managed-agent cookbooks | `china/managed-agent-cookbooks/*/agent.yaml` | Complete |
| 10 | Update `CLAUDE.md` | `china/CLAUDE.md` | Complete |
| 11 | Update `README.md` | `china/README.md` | Complete |
| 12 | Update `check-china.py` | `china/scripts/check-china.py` | Complete |
| 13 | Run validation | — | Passed |

## Extensible Data-Source Architecture

```text
mcp-servers/
├── akshare-mcp/       # Free: basic A-share data
├── china-news-mcp/    # Free: news and announcements
├── ifind-mcp/         # Paid: iFind
└── [future]-mcp/      # Reserved: Wind, Tushare, JoinQuant, and others
```

Priority:

1. iFind: precise financial statements, macroeconomic data, bonds, HK/US stocks, and ESG
2. AkShare: basic quotes, industry classifications, and indices
3. China News: news and announcements

## iFind Tool Mapping

| MCP tool | iFind server type | iFind tool name |
|---|---|---|
| `ifind_search_stocks` | stock | `search_stocks` |
| `ifind_get_stock_summary` | stock | `get_stock_summary` |
| `ifind_get_stock_info` | stock | `get_stock_info` |
| `ifind_get_stock_shareholders` | stock | `get_stock_shareholders` |
| `ifind_get_stock_financials` | stock | `get_stock_financials` |
| `ifind_get_risk_indicators` | stock | `get_risk_indicators` |
| `ifind_get_stock_events` | stock | `get_stock_events` |
| `ifind_get_esg_data` | stock | `get_esg_data` |
| `ifind_search_funds` | fund | `search_funds` |
| `ifind_get_fund_profile` | fund | `get_fund_profile` |
| `ifind_get_fund_market_performance` | fund | `get_fund_market_performance` |
| `ifind_get_fund_ownership` | fund | `get_fund_ownership` |
| `ifind_get_fund_portfolio` | fund | `get_fund_portfolio` |
| `ifind_get_fund_financials` | fund | `get_fund_financials` |
| `ifind_get_fund_company_info` | fund | `get_fund_company_info` |
| `ifind_search_edb` | edb | `search_edb` |
| `ifind_get_edb_data` | edb | `get_edb_data` |
| `ifind_search_news` | news | `search_news` |
| `ifind_search_notice` | news | `search_notice` |
| `ifind_search_trending_news` | news | `search_trending_news` |
| `ifind_bond_basic_info` | bond | `bond_basic_info` |
| `ifind_bond_market_data` | bond | `bond_market_data` |
| `ifind_bond_financial_data` | bond | `bond_financial_data` |
| `ifind_bond_special_data` | bond | `bond_special_data` |
| `ifind_search_global_stocks` | global_stock | `search_global_stocks` |
| `ifind_global_stock_profile` | global_stock | `global_stock_profile` |
| `ifind_global_stock_quotes` | global_stock | `global_stock_quotes` |
| `ifind_global_stock_financial` | global_stock | `global_stock_financial` |
| `ifind_global_stock_events` | global_stock | `global_stock_events` |
| `ifind_index_data` | index | `index_data` |
| `ifind_sector_data` | index | `sector_data` |

## Wind Data-Source Integration — Tier-0

### Background

After iFind integration, Wind was added as the highest-priority paid data source. Wind provides broad Chinese market coverage and is the project's most comprehensive source.

### Wind MCP Server

- Location: `china/mcp-servers/wind-mcp/`
- Architecture: Python FastMCP wrapper around the Wind remote JSON-RPC 2.0 API
- Base URL: `https://mcp.wind.com.cn`
- Authentication: `Authorization: Bearer <WIND_API_KEY>`
- Tools: 44 across eight domains
- SSE default port: 8003
- Key registration: https://aifinmarket.wind.com.cn/#/home

### Domain Summary

| Domain | Tools | Purpose |
|---|---:|---|
| `stock_data` | 10 | A-share search, quotes, K-lines, intraday data, profiles, financials, equity holders, events, technicals, and risk |
| `global_stock_data` | 10 | HK/US stock profiles and market data |
| `fund_data` | 10 | Fund search, NAV, K-lines, profiles, fees, holdings, performance, holders, and issuer information |
| `index_data` | 6 | Index snapshots, K-lines, intraday data, profiles, fundamentals, and technical indicators |
| `bond_data` | 4 | Bond profiles, issuers, market data, and issuer financials |
| `financial_docs` | 2 | Company announcements and financial news |
| `economic_data` | 1 | Macro and industry EDB indicators |
| `analytics_data` | 1 | General structured fallback queries |

### Updated Data-Source Priority

1. **Wind** — Tier-0, 44 tools across eight domains
2. **iFind** — Tier-1, precise finance, macroeconomic, bond, global-stock, and ESG data
3. **AkShare** — Tier-2, free fallback for basic quotes and financial data
4. **China News** — Tier-3, free news and announcements

The original Chinese integration plan is retained as [IFIND-INTEGRATION-PLAN.zh-CN.md](./IFIND-INTEGRATION-PLAN.zh-CN.md).
