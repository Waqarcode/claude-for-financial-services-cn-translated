# claude-for-financial-services-cn

🇨🇳 **63 Claude skills built for A-share financial professionals**

This project adapts Anthropic's official [claude-for-financial-services](https://github.com/anthropics/claude-for-financial-services) repository for the Chinese market.

> In short: it brings an AI assistant designed for Wall Street workflows to China's A-share market.

## What It Is

A set of installable financial skills for Claude. After installation, prompts such as “write a 2024 annual report review for Kweichow Moutai in the format of a China International Capital Corporation report” or “build a BYD DCF model using the 10-year ChinaBond yield as the risk-free rate” can use A-share conventions, accounting standards, data sources, and report formats directly.

| Area | Original project | This project |
|---|---|---|
| Data | Bloomberg / FactSet / PitchBook | Wind, iFind, and free open-source AkShare |
| Reports | JPMorgan / Goldman Sachs formats | CICC, CITIC, HTSC, and other domestic formats |
| Models | US GAAP | Chinese Accounting Standards |
| Risk-free rate | US Treasury yields | ChinaBond yields |
| Industry taxonomy | GICS | Shenwan and CITIC classifications |

## Quick Start

```bash
# 1. Install Claude Code
npm install -g @anthropic-ai/claude-code

# 2. Add the plugin marketplace
claude plugin marketplace add jwangkun/claude-for-financial-services-cn

# 3. Install the complete finance skill package
claude plugin install china-finance@claude-for-financial-services-cn

# 4. Or install individual vertical skill packages
claude plugin install investment-banking@claude-for-financial-services-cn
claude plugin install private-equity@claude-for-financial-services-cn
claude plugin install wealth-management@claude-for-financial-services-cn
claude plugin install fund-admin@claude-for-financial-services-cn
```

Example prompts:

```text
Write a 2024 annual report review for Kweichow Moutai in CICC format.
Build a BYD DCF model using the 10-year ChinaBond yield for WACC.
Create an A-share investment strategy for the semiconductor industry.
Help me prepare a roadshow presentation.
```

## 63 Skills

### china-finance — 31 skills

The core A-share research package includes comparable-company valuation, DCF and LBO models, three-statement models, earnings analysis, sector research, catalyst tracking, idea generation, thesis tracking, morning notes, initiating coverage, Excel/PPT generation, market data, reconciliations, and custom skill creation.

### investment-banking — 10 skills

Pitch decks, merger models, CIMs, teasers, buyer lists, data packs, process letters, company profiles, deal tracking, and competitive analysis.

### private-equity — 9 skills

Due-diligence checklists, IC memos, portfolio monitoring, IRR/MOIC analysis, deal sourcing, unit economics, value-creation plans, AI-readiness assessments, and DD meeting preparation.

### wealth-management — 5 skills

Client reports, financial plans, investment proposals, portfolio rebalancing, and tax-loss harvesting.

### fund-admin — 6 skills

NAV tie-outs, accrual schedules, break tracing, GL reconciliation, roll-forwards, and variance commentary.

### operations — 2 skills

KYC document parsing and KYC rules evaluation.

## Four End-to-End Agents

| Agent | Purpose |
|---|---|
| `china-pitch-agent` | Investment-banking pitch workflow from valuation modeling to a roadshow deck |
| `china-market-researcher` | Sector research from industry overview through peer comparisons to a target shortlist |
| `china-earnings-reviewer` | Earnings interpretation from filings and calls through model updates to report drafts |
| `china-model-builder` | DCF, LBO, and three-statement Excel models |

## Data Layer

The project uses a tiered data-source strategy: commercial data sources take priority, with automatic fallback to free sources.

| Tier | Service | Type | Coverage |
|---|---|---|---|
| Tier-0 | Wind | Paid | A-shares, HK/US stocks, funds, indices, bonds, macroeconomics, research reports, and analytics |
| Tier-1 | iFind | Paid | A-share and global market data, financial statements, funds, macroeconomic data, bonds, and ESG |
| Tier-2 | AkShare | Free | Market quotes, financial reports, industries, and indices |
| Tier-3 | China News | Free | Chinese financial news, announcements, and exchange disclosures |

### API Credentials

| Data source | Registration | Environment variable |
|---|---|---|
| Wind | https://aifinmarket.wind.com.cn/#/home | `WIND_API_KEY` |
| iFind | https://mcp.51ifind.com/ | `IFIND_AUTH_TOKEN` |
| AkShare | No registration required | — |
| China News | No registration required | — |

Configure Wind:

```bash
export WIND_API_KEY="ak_your-key-here"
```

Configure iFind:

```bash
export IFIND_AUTH_TOKEN="your-jwe-token-here"
```

Alternatively, write credentials to the following ignored local configuration files:

```text
mcp-servers/wind-mcp/mcp_config.json
mcp-servers/ifind-mcp/mcp_config.json
```

### iFind

iFind provides 31 tools across seven domains:

| Domain | Tools | Capabilities |
|---|---:|---|
| `stock` | 8 | Search, live quotes, K-lines, financial statements, consensus estimates, holders, events, and ESG |
| `fund` | 7 | Fund search, NAV, holdings, managers, comparisons, attribution, and rankings |
| `edb` | 2 | Macroeconomic database search and indicator queries |
| `news` | 3 | News, trending topics, and announcements |
| `bond` | 4 | Search, market data, credit ratings, and yield to maturity |
| `global_stock` | 5 | Hong Kong/US stock search, quotes, financials, events, and cross-market comparisons |
| `index` | 2 | Index/sector search and constituent data |

Install dependencies:

```bash
cd mcp-servers/ifind-mcp
pip install -r requirements.txt
```

Start the server:

```bash
# Local stdio mode
python3 mcp-servers/ifind-mcp/server.py

# Remote SSE mode
python3 mcp-servers/ifind-mcp/server.py --transport sse --port 8002
```

When iFind is unavailable or a requested service tier is not included in a user's plan, the system falls back to AkShare for alternative data.

### Wind

Wind provides 44 tools across eight domains:

| Domain | Tools | Capabilities |
|---|---:|---|
| `stock_data` | 10 | A-share search, quotes, K-lines, intraday data, profiles, financials, equity holders, events, and indicators |
| `global_stock_data` | 10 | HK/US stock search and market data |
| `fund_data` | 10 | Fund search, NAV, K-lines, profiles, holdings, performance, and holders |
| `index_data` | 6 | Index quotes, K-lines, profiles, fundamentals, and technical indicators |
| `bond_data` | 4 | Bond profiles, issuers, market data, and issuer financials |
| `financial_docs` | 2 | Company announcements and financial news |
| `economic_data` | 1 | Macroeconomic and industry EDB indicators |
| `analytics_data` | 1 | General structured fallback queries |

Install dependencies:

```bash
cd mcp-servers/wind-mcp
pip install -r requirements.txt
```

Start the server:

```bash
# Local stdio mode
python3 mcp-servers/wind-mcp/server.py

# Remote SSE mode
python3 mcp-servers/wind-mcp/server.py --transport sse --port 8003
```

### AkShare and China News

```bash
python3 mcp-servers/akshare-mcp/server.py
python3 mcp-servers/china-news-mcp/server.py
```

Both services are free and do not require API credentials.

## Repository Layout

```text
agent-plugins/              # Four ready-to-use agents
managed-agent-cookbooks/    # Claude Managed Agent deployment templates
vertical-plugins/           # Skill source files organized by vertical
mcp-servers/                # Wind, iFind, AkShare, and China News connectors
scripts/                    # Validation, deployment, synchronization, and testing
```

## Validation

```bash
# Validate manifests and cross-file references
python3 scripts/check-china.py

# Test deployment templates
bash scripts/test-china-cookbooks.sh
```

## Relationship to the Original

| | Original project | This project |
|---|---|---|
| Market | Global financial services | Chinese A-share market |
| Data | Commercial API providers | Wind, iFind, and AkShare |
| Reports | Western investment-bank formats | Domestic Chinese sell-side formats |
| Accounting | US GAAP | Chinese Accounting Standards |
| License | Apache 2.0 | Apache 2.0 |

This project is a Chinese-market adaptation of the original. The architecture is shared, while the data and domain content are independent.

## License

[Apache License 2.0](./LICENSE)

## Acknowledgements

- **[Wind](https://aifinmarket.wind.com.cn/#/home)** - Comprehensive Chinese financial data coverage, including A-shares, HK/US stocks, funds, bonds, macroeconomics, research, and 44+ tools.
- **[iFind](https://mcp.51ifind.com/)** - Professional domestic market data across seven domains.
- **[AkShare](https://akshare.akfamily.xyz/)** - Open-source financial data maintained by Albert King and the community.

The original Chinese README is retained as [README.zh-CN.md](./README.zh-CN.md).
