# Market Sentinel — Product Requirements Document

> **Purpose**: An AI-powered crypto intelligence platform that aggregates price data, social sentiment, news, and on-chain signals — then synthesises them into a daily market brief with confidence-scored investment insights.
> **Constraint**: Minimal cost — target **< $10/month** using free APIs, web scraping, a shared Hostinger VPS, and cost-optimised Claude API calls.
> **Last updated**: February 14, 2026

---

## 1. Why This Product Exists

### The Problem Worth Solving

Crypto markets move fast and generate signal across dozens of disconnected sources. An individual investor who wants to make informed decisions has to manually scan price trackers, Reddit threads, Twitter feeds, news sites, and blockchain explorers — every day. Most don't have the time or discipline, so they either miss signals or act on incomplete information.

Market Sentinel automates this entire workflow: it scrapes, analyses, and synthesises data from 5+ sources into a single daily intelligence brief — with honest confidence scores so users know when the data is thin.

### Technology Stack

| Area | Technology |
|---|---|
| **AI/LLM** | Claude Haiku (sentiment classification, divergence detection), Claude Sonnet (daily brief synthesis), structured output, cost-optimised model routing |
| **Web Scraping** | n8n HTTP Request nodes (Reddit API, Etherscan), RSS Read nodes (news feeds), Code nodes with cheerio (HTML parsing), rate limiting, error recovery, graceful degradation |
| **Workflow Automation** | n8n: 10+ production workflows with scheduled triggers, HTTP requests, Code nodes (JavaScript), SQLite nodes, conditional branching, error workflows, retry logic |
| **Web Development** | Node.js, Express routing, EJS server-side rendering, Chart.js data visualisation, responsive dark-theme CSS, REST API endpoints |
| **Infrastructure** | Docker containers (n8n), VPS hosting (Hostinger), SQLite (WAL mode), automated health checks, Telegram alerting |

> **Phase 2 additions**: Qdrant vector database for semantic search, n8n-MCP integration for AI-assisted workflow debugging, Twitter/X scraping.

---

## 2. Problem Statement

Crypto markets generate thousands of data points daily across price feeds, social media, news, and on-chain metrics. An individual investor faces three problems:

1. **Information overload** — Too many sources to monitor manually (Reddit, Twitter/X, news sites, price trackers, Etherscan).
2. **Signal vs noise** — Difficulty distinguishing meaningful trends from market noise and spam.
3. **Missed divergences** — When price moves opposite to sentiment or on-chain activity, opportunity exists — but it's invisible without cross-referencing multiple data streams simultaneously.

### What Market Sentinel Does

Market Sentinel is an **AI-powered daily intelligence brief** that scrapes price data, social sentiment, news articles, and on-chain activity from across the web, then synthesises them into a short, confidence-scored market summary delivered every morning. Think of it as a personal analyst that reads everything and gives you a 2-minute briefing.

---

## 3. User Personas

### Active Alex — Primary User (Consumer + Operator)

A part-time crypto investor who currently spends 1–2 hours each morning scanning price trackers, Reddit, and Twitter for market signals. Alex wants a single daily brief that tells them what moved, what the sentiment looks like, and whether any interesting divergences appeared — with an honest confidence score so they know when the data is thin. Alex is also the sole system operator and maintainer.

**What Alex values most**: Speed (< 2 min to read), honesty (confidence scores), and actionability (clear "watch this" signals).

### Casual Visitor — Secondary Persona (Phase 2+)

A developer, crypto enthusiast, or portfolio visitor who lands on the public About page or sees a shared brief. Wants to understand how Market Sentinel works and see a sample output. Not a daily user — just evaluating.

---

## 4. User Stories

### Daily Brief Consumption

- **US-001**: As Active Alex, I want to read a 2-minute daily market brief each morning so that I can understand what happened in crypto overnight without scanning multiple sources.
- **US-002**: As Active Alex, I want to see a confidence score on every insight so that I know when to trust the analysis versus when data is thin.
- **US-003**: As Active Alex, I want divergence alerts highlighted separately from the general brief so that I can quickly spot potential opportunities or risks.

### Dashboard Interaction

- **US-004**: As Active Alex, I want to browse past daily briefs with filters (date range, coin, divergence type) so that I can spot patterns over time.
- **US-005**: As Active Alex, I want to see a market snapshot table with current prices, 24h changes, and sentiment indicators so that I get a quick portfolio-level view.
- **US-006**: As Active Alex, I want to expand a divergence card to see the supporting data sources and confidence breakdown so that I can judge the signal quality myself.
- **US-007**: As Active Alex, I want the dashboard to work well on my phone so that I can check it during my commute.

### System Trust & Transparency

- **US-008**: As Active Alex, I want to understand how Market Sentinel works (data sources, methodology) so that I can trust the outputs and explain them to others.
- **US-009**: As Active Alex, I want to see the Fear & Greed Index alongside the brief so that I have macro sentiment context.

### Operator Stories

- **US-010**: As the system operator, I want a health dashboard showing pipeline status, data freshness, and API costs so that I know the system is running correctly.
- **US-011**: As the system operator, I want Telegram alerts when a pipeline workflow fails so that I can intervene before data goes stale.
- **US-012**: As the system operator, I want to see an error log for the last 7 days so that I can diagnose recurring issues.
- **US-013**: As the system operator, I want the system to degrade gracefully when a data source is unavailable, rather than fail entirely, so that I still get a partial brief on bad days.
- **US-014**: As the system operator, I want to see cumulative API cost tracking (daily, weekly, monthly) so that I can stay within the $10/month budget.

### Visitor Stories (Phase 2+)

- **US-015**: As a casual visitor, I want to see how Market Sentinel works and view a sample brief so that I can decide if it's interesting.

---

## 5. Core Features

### 5.1 Daily Intelligence Brief

A 3-section market summary generated every morning:

- **Market Overview** — What moved in the last 24h and why, covering BTC, ETH, and 4 tracked altcoins (SOL, AVAX, ADA, DOT). Includes Fear & Greed Index context.
- **Signal Detection** — Top 1–3 opportunities with rationale. Divergences between price and sentiment (bullish divergence, bearish divergence). Specific data points cited. If zero divergences are detected, this section explicitly states "No divergences detected today — markets showed strong alignment between price and sentiment" with brief reasoning.
- **Risk & Confidence** — Key risk factors, coins showing weakness, and an overall confidence score (integer 0–100, mapped to High / Medium / Low label) with reasoning about data quality.

**Output format**: Structured JSON stored in SQLite `daily_briefs` table, rendered as a readable page on catcheroo.com/sentinel.

#### Acceptance Criteria

- AC-1: Brief contains exactly three sections (Market Overview, Signal Detection, Risk & Confidence). Generation fails validation and retries if any section is empty or missing.
- AC-2: Market Overview references all 6 tracked coins with 24h price change and at least one contextual data point per coin.
- AC-3: Signal Detection lists 1–3 ranked opportunities. If zero divergences detected, section contains explicit "no divergences" statement with reasoning (not blank).
- AC-4: Confidence score is an integer 0–100 stored in `confidence_score` column, with derived label (High/Medium/Low) displayed on the dashboard.
- AC-5: Brief JSON stored in `daily_briefs` passes schema validation (all required fields non-null) before the pipeline marks `generate-brief` as successful.
- AC-6: Brief is rendered and accessible at `/sentinel` within 5 minutes of pipeline completion.
- AC-7: If today's brief hasn't generated yet, dashboard shows yesterday's brief with a prominent "Last updated: [timestamp]" indicator.

### 5.2 Divergence Detection

The core "intelligence" feature. Phase 1 implements two divergence types; Phase 2 adds two more.

#### Phase 1 Divergence Types (P0)

| Type | Signal | Detection Logic |
|---|---|---|
| **Bullish Divergence** | Price dropping or flat, but sentiment turning positive and/or accumulation signals | 3-day price change between -5% and +2% AND 3-day sentiment change >= +0.2 (on -1 to +1 scale) AND volume increasing |
| **Bearish Divergence** | Price rising, but sentiment souring and/or distribution signals | 3-day price change >= +5% AND 3-day sentiment change <= -0.2 AND (whale wallets selling OR exchange inflows increasing) |

#### Phase 2 Divergence Types (P1)

| Type | Signal | Detection Logic |
|---|---|---|
| **Narrative Shift** | Price flat, but sudden surge in social mentions — something is brewing | 3-day price change between -3% and +3% AND social mentions increase >= 50% versus 7-day average AND news article count >= 3× daily average |
| **Smart Money Split** | Retail bullish but whale wallets selling or vice versa | Reddit aggregate sentiment > +0.3 AND on-chain data shows >= 2 tracked whale wallets with net outflows > 500 ETH in 24h (or vice versa) |

#### Detection Parameters

- **Lookback window**: 3 calendar days (rolling). The system compares today's data against the average of the prior 3 days.
- **Minimum confidence threshold**: A divergence is only persisted to the database if its confidence score >= 30. Below 30, discard silently.
- **Maximum divergences per run**: 4. If more are detected, rank by confidence and keep top 4.
- **Condition logic**: ALL conditions in a row must be met simultaneously (AND logic, not OR).

#### Acceptance Criteria

- AC-1: Each divergence record includes all required fields: `coin_symbol`, `type`, `description`, `confidence` (integer 0–100), `supporting_data_json` (with at least 2 cited data points including source URLs), and `detected_at` timestamp.
- AC-2: Divergence detection uses a 3-calendar-day rolling window.
- AC-3: Divergences with confidence < 30 are not persisted.
- AC-4: Maximum 4 divergences stored per daily run.
- AC-5: Phase 1 only fires Bullish Divergence and Bearish Divergence types.
- AC-6: Dashboard shows an empty-state card ("No divergences detected today") when zero divergences exist, not a blank section.

### 5.3 Confidence Scoring

Every insight includes a confidence score reflecting **data quality, not prediction certainty**.

#### Phase 1 Scoring Algorithm (Rule-Based)

The confidence score is an integer 0–100 computed by summing points across four dimensions:

| Dimension | Max Points | Scoring Rules |
|---|---|---|
| **Source count** | 30 | 5 points per active source (CoinCap, Reddit, CoinDesk, CoinTelegraph, Decrypt, Etherscan, Fear & Greed). Max 30. |
| **Category coverage** | 30 | 10 points each for: price data present, sentiment data present (Reddit + news), on-chain data present. Max 30. |
| **Data recency** | 25 | 25 if all data < 6h old. 15 if all data < 12h old. 10 if all data < 24h old. 0 if any data > 24h old. |
| **Cross-source agreement** | 15 | 15 if sentiment direction agrees across Reddit + news. 8 if partial agreement. 0 if contradictory. |

**Label mapping**: High = 80–100, Medium = 50–79, Low = 0–49.

**Hard ceiling rule**: If any entire data category (price, sentiment, or on-chain) is completely missing from the pipeline run, confidence cannot exceed 79 (Medium), regardless of other scores.

#### Phase 2 Weighted Formula

30% data volume + 25% source diversity + 25% historical accuracy + 20% recency. Requires 30+ days of historical data to calibrate the accuracy component.

#### Acceptance Criteria

- AC-1: Confidence score is computed using the Phase 1 point-based algorithm above and stored as an integer 0–100 in the `confidence_score` column.
- AC-2: Label is derived from the integer (High/Medium/Low) and displayed on the dashboard using the colour-coded badge.
- AC-3: If any entire data category is missing, score is capped at 79 regardless of other inputs.
- AC-4: Score breakdown (source count, category coverage, recency, agreement) is stored in `daily_briefs.confidence_breakdown_json` for tooltip display.

### 5.4 Sentiment Analysis

#### Sentiment Scale

All sentiment scores use a **-1.0 to +1.0 float scale**:

| Range | Label | Meaning |
|---|---|---|
| +0.3 to +1.0 | Bullish | Clearly positive sentiment |
| -0.3 to +0.3 | Neutral | Mixed or insufficient signal |
| -1.0 to -0.3 | Bearish | Clearly negative sentiment |

Claude Haiku classifies each scraped post/article on this scale. Per-coin daily sentiment is the **mean of all classified items** for that coin that day.

#### Divergence Thresholds

Divergence thresholds reference **absolute changes on the -1 to +1 scale** over the 3-day lookback window. For example, a sentiment change of +0.2 means sentiment moved from, say, +0.1 to +0.3 over 3 days. This replaces the ambiguous "percentage" notation in the divergence table.

#### Article Deduplication (P1)

Before sentiment analysis, a deduplication step groups articles by title similarity (> 80% fuzzy match using Levenshtein distance). Each cluster is processed once, preventing the same story from inflating sentiment signal when it appears on CoinDesk, CoinTelegraph, and Decrypt simultaneously.

### 5.5 Web Scraping Pipeline

Market Sentinel scrapes live websites to gather data that isn't available through free APIs. All scraping happens inside n8n using its native nodes — no external scripts, no Python.

| Source | n8n Method | Data Extracted | Phase |
|---|---|---|---|
| **Reddit** (r/cryptocurrency, r/bitcoin, r/ethtrader) | HTTP Request node → Reddit JSON API (OAuth for rate limits) | Post titles, scores, comment counts, created timestamps | P0 |
| **CoinDesk** | RSS Read → HTTP Request (fetch full article) → Code node (cheerio) | Headlines, article full text, coin mentions | P0 |
| **CoinTelegraph** | RSS Read → HTTP Request → Code node (cheerio) | Headlines, article full text, coin mentions | P0 |
| **Decrypt** | RSS Read → HTTP Request → Code node (cheerio) | Headlines, article full text, coin mentions | P0 |
| **Etherscan** | HTTP Request → Etherscan free API | Whale wallet movements, large transactions, exchange flows | P1 |
| **Alternative.me** | HTTP Request → API endpoint | Fear & Greed Index daily value | P0 |
| **Twitter/X** | HTTP Request → nitter instances (primary), fallback to Twitter embed API | Crypto-related tweets, mention volume, engagement metrics | P2 |

#### Scraping Success Thresholds

| Source | OK | Partial | Failed |
|---|---|---|---|
| Reddit | >= 30 posts | 10–29 posts | < 10 posts |
| News (combined) | >= 5 articles across all sources | 2–4 articles | < 2 articles |
| Etherscan | >= 1 whale transaction logged | API returned data but 0 large txns (normal) | API error or timeout |
| Twitter/X | >= 20 tweets | 5–19 tweets | < 5 tweets or error |

#### Acceptance Criteria

- AC-1: Each scraping workflow logs `records_fetched`, `records_expected`, `duration_seconds`, and `status` (OK / Partial / Failed) to `workflow_logs` table.
- AC-2: Status thresholds follow the table above. "Partial" and "Failed" trigger distinct log entries.
- AC-3: Failed scraping workflows do not block downstream workflows (sentiment analysis, brief generation). The pipeline continues with available data.
- AC-4: Reddit uses OAuth authentication for higher rate limits (60 req/min).

---

## 6. Tracked Coins

### Phase 1 Coin List (Fixed)

| Symbol | Name | Primary Price Source | Notes |
|---|---|---|---|
| BTC | Bitcoin | CoinCap | Always tracked |
| ETH | Ethereum | CoinCap | Always tracked, also used for on-chain (Etherscan) |
| SOL | Solana | CoinCap | |
| AVAX | Avalanche | CoinCap | |
| ADA | Cardano | CoinCap | |
| DOT | Polkadot | CoinCap | |

### Configuration

The coin list is stored in a `tracked_coins` table in SQLite:

```
coin_symbol | coin_name | is_active | added_at
```

Phase 1: populated via a migration script; changes made by manual SQL UPDATE. Phase 2 (roadmap item): admin UI for adding/removing coins.

All n8n workflows read from this table to determine which coins to fetch data for, rather than hardcoding symbols.

---

## 7. On-Chain Data: Whale Wallets (P1)

### Wallet Selection

Etherscan monitoring tracks the **top 10 non-exchange ETH wallets by balance**, refreshed monthly. Exchange wallets (Binance, Coinbase, Kraken hot/cold wallets) are excluded using a known-exchange-addresses list maintained in a `known_exchanges` SQLite table.

### Transaction Thresholds

| Coin | "Large transaction" threshold | Notes |
|---|---|---|
| ETH | > 100 ETH per transaction | Filters out normal DeFi activity |
| BTC | > 10 BTC per transaction | Tracked via Etherscan for wrapped BTC (WBTC) only in Phase 1 |

### Whale Activity Signals

- **Accumulation**: Net inflow to tracked wallets > threshold in 24h window.
- **Distribution**: Net outflow from tracked wallets to exchange addresses > threshold in 24h window.
- **Exchange flow direction**: Tracked wallets sending to known exchange addresses = distribution signal. Withdrawing from exchanges = accumulation signal.

---

## 8. Graceful Degradation

### 8.1 Minimum Data Quorum

Brief generation requires a **minimum quorum** of data. If quorum is not met, the pipeline skips AI steps and logs the day as a missed brief.

| Quorum Level | Required Data | Pipeline Behaviour |
|---|---|---|
| **Full** | Price data + Reddit sentiment + at least 1 news source + Fear & Greed | Normal pipeline: sentiment analysis → divergence detection → full AI brief |
| **Partial** | Price data + at least 1 sentiment source (Reddit OR news) | Reduced pipeline: sentiment analysis on available data → divergence detection → AI brief with confidence capped at Medium (79) |
| **Insufficient** | Only price data, or no price data | Skip AI steps entirely. Log as missed day. Dashboard shows "Insufficient data for today's brief" with stale data warning. Send Telegram alert. |

### 8.2 API Budget Protection

Before each AI workflow step, a **pre-flight budget check** runs:

1. Read cumulative monthly spend from `workflow_logs`.
2. If remaining budget < $1.00: switch Sonnet brief generation to Haiku (cheaper but lower quality). Log the downgrade.
3. If remaining budget < $0.20: skip all AI steps. Generate a "data-only" brief (prices + raw sentiment counts, no AI synthesis). Log as budget-limited.
4. If budget is $0.00 (hard limit hit): pipeline collects and stores data but produces no brief. Dashboard shows "Brief generation paused — monthly API budget reached. Resumes [1st of next month]." Send Telegram alert.

### 8.3 Stale Data Warning

The dashboard displays a prominent amber warning banner if the most recent brief in `daily_briefs` is **> 36 hours old**:

> "Data may be stale — last brief generated [timestamp]. Check system health."

### 8.4 Health-Check Dead Man's Switch

The health-check workflow sends a daily "all clear" Telegram message at 08:00 AM, even when everything is healthy. If Alex doesn't receive this message for 48+ hours, something is wrong with the health-check itself or the VPS.

### 8.5 Twitter/X as Best-Effort Source (Phase 2)

Twitter is classified as a **best-effort data source**. If unavailable for 3+ consecutive days, the confidence scoring algorithm removes it from the source count denominator rather than penalising every brief. The system logs it as a degraded capability and continues normally.

### 8.6 Price Variance Handling

When CoinCap and Binance prices disagree:

| Variance | Action |
|---|---|
| <= 2% | Normal. Use CoinCap price. Log variance for monitoring. |
| > 2% and <= 5% | Use average of both sources. Flag in brief: "Price data showed [X]% variance between sources for [coin]." |
| > 5% | Exclude coin from the brief for that day. Log as error. Send Telegram alert. |

---

## 9. Error Handling & Retry Policy

### Retry Logic

All n8n workflows use the same retry policy for HTTP requests and API calls:

| Attempt | Delay | Action on Failure |
|---|---|---|
| 1st retry | 10 seconds | Retry same request |
| 2nd retry | 30 seconds | Retry same request |
| 3rd retry | 90 seconds | Retry same request |
| After 3 failures | — | Mark workflow as **Failed**, log error to `workflow_logs`, proceed to next scheduled workflow |

### Error Classification

| Status | Meaning | Dashboard Display |
|---|---|---|
| **OK** | All records fetched within expected range | Green checkmark |
| **Partial** | < 50% of expected records fetched, but > 0 | Amber warning |
| **Failed** | 0 records fetched or API error after 3 retries | Red X |

### Workflow Isolation

Each workflow is self-contained. If `scrape-reddit` fails, `scrape-news` still runs on schedule. Downstream workflows (`analyse-sentiment`, `detect-divergences`, `generate-brief`) operate on whatever data is available. The brief's confidence score automatically reflects missing data through reduced source count and category coverage scores.

---

## 10. Existing Infrastructure (Leverage, Don't Rebuild)

| Asset | What It Is | How Market Sentinel Uses It |
|---|---|---|
| **Hostinger VPS** | Shared hosting with Docker | Runs n8n, SQLite, and the Node.js app |
| **n8n (Docker)** | Workflow automation platform | Orchestrates all data collection, scraping, and analysis triggers |
| **catcheroo.com** | Node.js website | Hosts the Market Sentinel dashboard at `/sentinel` |

> **Phase 2**: Qdrant (Docker) for vector-based semantic search. Not part of Phase 1 — see Future Roadmap.

---

## 11. Data Sources & Cost

### Price Data (Free APIs — No Scraping Needed)

| Source | Data | Cost | Rate Limit | Phase |
|---|---|---|---|---|
| **CoinCap API** | Real-time prices, volume, market cap (top 2000 coins) | Free | Unlimited (REST), WebSocket available | P0 (primary) |
| **Binance Public API** | Price, volume, order book (no API key for public endpoints) | Free | 1200 req/min | P1 (cross-validation) |
| **CoinPaprika API** | Price, volume, market data, coin details | Free tier | 25,000 calls/month | P2 (tertiary backup) |

CoinCap is the primary source. Binance is added in P1 for cross-source price validation. CoinPaprika is a P2 backup.

### Scraped Data (Free — Collected via n8n Workflows)

| Source | Data | n8n Nodes Used | Rate Limit | Phase |
|---|---|---|---|---|
| **Reddit** | Posts, sentiment, mentions from crypto subreddits | HTTP Request → Code node (parse JSON) → SQLite | 60 req/min (with OAuth) | P0 |
| **News sites** | Article headlines, full text, coin mentions | RSS Read → HTTP Request (fetch page) → Code node (cheerio) → SQLite | 2s delay between fetches | P0 |
| **Etherscan** | Whale wallet balances, large transactions | HTTP Request → Code node (filter large txns) → SQLite | 5 req/sec | P1 |
| **Twitter/X** | Tweet volume, engagement, hashtags | HTTP Request (nitter primary, embed API fallback) → Code node | Varies | P2 |

### AI Processing Cost

| Task | Model | Est. Cost/Day | Phase |
|---|---|---|---|
| Sentiment classification (batched posts + articles) | Claude Haiku | ~$0.02 | P0 |
| Daily brief synthesis | Claude Sonnet | ~$0.05 | P0 |
| Divergence analysis | Claude Haiku | ~$0.02 | P0 |
| **Total estimated** | | **~$0.09/day ($2.70/month)** | |

**Cost control mechanisms**: Batch inputs into single API calls. Use Haiku for classification, Sonnet only for final synthesis. Cache results aggressively. Hard monthly budget alert at $10 via Anthropic dashboard. Pre-flight budget checks before each AI workflow step (see Section 8.2).

---

## 12. Dashboard — Look & Feel (catcheroo.com/sentinel)

The dashboard is integrated into the existing catcheroo.com Node.js application as a `/sentinel` route. It should feel like a **clean, professional fintech tool** — information-dense but uncluttered.

### 12.1 Design Principles

- **Information density without clutter** — Every pixel earns its place. No decorative elements.
- **Scan-friendly** — A user should get the key takeaway within 5 seconds of loading.
- **Mobile-responsive** — Responsive breakpoint at **768px**. All layouts must work from 375px width up.
- **Dark theme** — Standard for fintech/crypto dashboards. Dark background (#0f1117), light text (#e1e4e8), accent colours for signals.

### 12.2 Colour System

| Colour | Hex | Usage |
|---|---|---|
| Background | #0f1117 | Page and card backgrounds |
| Surface | #161b22 | Cards, panels, elevated elements |
| Border | #30363d | Card borders, dividers |
| Text Primary | #e1e4e8 | Headlines, body text |
| Text Secondary | #8b949e | Labels, timestamps, metadata |
| Bullish / Green | #3fb950 | Positive price changes, bullish signals, high confidence |
| Bearish / Red | #f85149 | Negative price changes, bearish signals, risk alerts |
| Caution / Amber | #d29922 | Medium confidence, narrative shifts, warnings, stale data |
| Accent / Blue | #58a6ff | Links, interactive elements, active states |

### 12.3 Typography

- **Headings**: Inter (or system font stack) — 600 weight, sizes 24/20/16px
- **Body**: Inter — 400 weight, 14px, line-height 1.6
- **Data/Numbers**: JetBrains Mono (monospace) — prices, percentages, scores. This gives numbers a "terminal" feel that crypto audiences expect.

### 12.4 Page Layouts

> **A full interactive HTML mockup is included as a separate file (`dashboard-mockup.html`).** Open it in a browser to see the exact look and feel. Below are detailed specs for each page.

#### PAGE 1: Main Dashboard (`/sentinel`)

The main page is a single scrollable view with five stacked sections. No sidebar, no tabs — everything visible by scrolling down.

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  ┌─ HEADER BAR ────────────────────────────────────────────────┐ │
│  │  ◆ MARKET SENTINEL                    Updated 07:32 AM EST │ │
│  │  [Dashboard]  [History]  [About]               [System ↗]  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ STALE DATA WARNING (conditional) ────────────────────────┐  │
│  │  ⚠ Data may be stale — last brief generated Feb 11, 2026  │  │
│  │  07:35 AM EST. Check system health.                        │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ SECTION 1: TODAY'S BRIEF ──────────────────────────────────┐ │
│  │                                                             │ │
│  │  February 12, 2026                                          │ │
│  │  ┌──────────────┐                                           │ │
│  │  │ HIGH  78%    │  ← Confidence badge (green pill)          │ │
│  │  └──────────────┘                                           │ │
│  │                                                             │ │
│  │  MARKET OVERVIEW                                            │ │
│  │  ┌────────────────────────────────────────────────────────┐ │ │
│  │  │ Bitcoin dropped 3.2% overnight to $67,450 amid profit │ │ │
│  │  │ taking following last week's rally to $72K. The Fear & │ │ │
│  │  │ Greed Index sits at 72 (Greed), down from 78. Ethereum │ │ │
│  │  │ bucked the trend with a 5.1% gain...                   │ │ │
│  │  └────────────────────────────────────────────────────────┘ │ │
│  │                                                             │ │
│  │  OPPORTUNITIES                                              │ │
│  │  ┌────────────────────────────────────────────────────────┐ │ │
│  │  │ 1. BTC showing bullish divergence: price -3.2% while  │ │ │
│  │  │    Reddit sentiment surged +0.22 and 3 whale wallets   │ │ │
│  │  │    accumulated 1,200 BTC in the last 12 hours...       │ │ │
│  │  │ 2. SOL accumulation pattern detected...                │ │ │
│  │  │ 3. AVAX narrative shift: mentions +68%...              │ │ │
│  │  └────────────────────────────────────────────────────────┘ │ │
│  │                                                             │ │
│  │  RISKS & CAUTION                                            │ │
│  │  ┌────────────────────────────────────────────────────────┐ │ │
│  │  │ ETH showing bearish divergence: price rising while     │ │ │
│  │  │ sentiment deteriorates and exchange inflows increase... │ │ │
│  │  └────────────────────────────────────────────────────────┘ │ │
│  │                                                             │ │
│  │  Data sources: 7  ·  Pipeline time: 32 min  ·  Cost: $0.08 │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ SECTION 2: DIVERGENCE ALERTS ──────────────────────────────┐ │
│  │                                                             │ │
│  │  ┌──── DIVERGENCE CARD (collapsed) ────────────────────┐   │ │
│  │  │ 🟢 BTC  Bullish Divergence          [HIGH 82%]     │   │ │
│  │  │ Price: -3.2%  ·  Sentiment: +0.22  ·  Whales: ↑    │   │ │
│  │  │                                         [▼ Expand]  │   │ │
│  │  └─────────────────────────────────────────────────────┘   │ │
│  │                                                             │ │
│  │  ┌──── EMPTY STATE (when no divergences) ─────────────┐   │ │
│  │  │  No divergences detected today.                     │   │ │
│  │  │  Markets showed strong alignment between price      │   │ │
│  │  │  and sentiment across all tracked coins.            │   │ │
│  │  └─────────────────────────────────────────────────────┘   │ │
│  │                                                             │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ SECTION 3: MARKET SNAPSHOT TABLE ──────────────────────────┐ │
│  │                                                             │ │
│  │  Coin        Price        24h      7d Trend   Sentiment    │ │
│  │  ──────────────────────────────────────────────────────     │ │
│  │  ₿ BTC    $67,450.00    -3.2%    ╱╲╱──╲    ▲ Bullish     │ │
│  │  ◆ ETH     $3,245.80    +5.1%    ──╱╱╲╱    ▼ Bearish     │ │
│  │  ◎ SOL      $148.23     +1.8%    ╱╱──╱╱    ▲ Bullish     │ │
│  │  ▲ AVAX      $42.15     +0.3%    ──────╱    → Neutral     │ │
│  │  ● ADA       $0.72      -1.1%    ╲──╲──    → Neutral     │ │
│  │  ◈ DOT      $11.88      -2.4%    ╲╲──╲╲    ▼ Bearish     │ │
│  │                                                             │ │
│  │  Prices in monospace font (JetBrains Mono)                  │ │
│  │  Green/red text for 24h change                              │ │
│  │  7d Trend: tiny Chart.js sparkline (Phase 2)                │ │
│  │  Sentiment: coloured arrow + word                           │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ SECTION 4: PRICE vs SENTIMENT CHART (Phase 2) ────────────┐ │
│  │                                                             │ │
│  │  Price ──── vs Sentiment ┈┈┈┈  (14 days, dual Y-axis)      │ │
│  │                                                             │ │
│  │  $70K │                    ╱╲                        │ +0.8 │ │
│  │       │              ╱╲╱╱    ╲                       │      │ │
│  │  $68K │         ╱╱╱╱           ╲╲                    │ +0.4 │ │
│  │       │ ┈┈┈╱┈┈╱┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈╲┈┈┈┈              │      │ │
│  │  $66K │╱╱╱                          ╲               │  0.0 │ │
│  │       │                              ┈┈┈┈╲┈┈┈       │      │ │
│  │  $64K │                                    ╲╲       │ -0.4 │ │
│  │       └──────────────────────────────────────────    │      │ │
│  │        Jan 29  Jan 31  Feb 2  Feb 4  Feb 6  Feb 8   │      │ │
│  │                                                             │ │
│  │  Green line = BTC price (left axis)                         │ │
│  │  Blue dashed line = aggregate sentiment (right axis, -1→+1) │ │
│  │  Divergence zones highlighted in amber background           │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ SECTION 5: FEAR & GREED INDEX ────────────────────────────┐ │
│  │                                                             │ │
│  │  FEAR & GREED INDEX                                         │ │
│  │                                                             │ │
│  │  ┌────────────────────────────────────────────────────┐     │ │
│  │  │████████████████████████████████░░░░░░░░░░░░░░░░░░│     │ │
│  │  └────────────────────────────────────────────────────┘     │ │
│  │   Extreme Fear    Fear    Neutral    Greed    Extreme Greed │ │
│  │                                       ▲                     │ │
│  │                                    72 (Greed)               │ │
│  │                                                             │ │
│  │  Today: 72 (Greed)  ·  Yesterday: 68  ·  Last week: 55     │ │
│  │  Last month: 48  ·  Classification: Greed                   │ │
│  │                                                             │ │
│  │  Gradient bar: Red → Orange → Yellow → Light Green → Green  │ │
│  │  Pointer arrow marks current position                       │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ FOOTER ───────────────────────────────────────────────────┐ │
│  │  Market Sentinel · Built by Alex · GitHub · Blog            │ │
│  │  Data refreshed daily at 07:00 AM EST                       │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Mobile layout (≤ 768px breakpoint)**: Sections stack vertically full-width. Market snapshot table becomes horizontally scrollable. Divergence cards take full width. Chart scales to fit. Navigation becomes a hamburger menu.

#### PAGE 2: History (`/sentinel/history`) — P1

```
┌──────────────────────────────────────────────────────────────────┐
│  ◆ MARKET SENTINEL  ·  History                                   │
│                                                                  │
│  ┌─ FILTERS ──────────────────────────────────────────────────┐ │
│  │  Date: [Feb 1 ▼] to [Feb 12 ▼]   Coin: [All ▼]           │ │
│  │  Divergence: [All ▼]              Sort: [Newest first ▼]  │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ BRIEF ENTRY ─────────────────────────────────────────────┐ │
│  │  Feb 12, 2026        [HIGH 78%]        ╱╲╱──╲ (sparkline) │ │
│  │  Top signal: BTC Bullish Divergence                        │ │
│  │  "Bitcoin dropped 3.2% overnight amid profit taking..."    │ │
│  │                                               [▼ Expand]  │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ... more entries (14 per page) ...                              │
│                                                                  │
│  [← Previous]                               [Next →]            │
└──────────────────────────────────────────────────────────────────┘
```

Each entry shows: date, confidence badge, BTC sparkline (7-day), top divergence signal, first sentence of brief. Click to expand the full brief + divergences + market table for that day. Paginated at **14 entries per page** (2 weeks of briefs).

#### PAGE 3: System Health (`/sentinel/system`) — P1, Owner-Only

**Authentication**: HTTP Basic Auth. Credentials stored in environment variables (`SENTINEL_ADMIN_USER`, `SENTINEL_ADMIN_PASS`). Unauthenticated requests receive a 401 response with `WWW-Authenticate: Basic` header.

```
┌──────────────────────────────────────────────────────────────────┐
│  ◆ MARKET SENTINEL  ·  System Health           🔒 Authenticated  │
│                                                                  │
│  ┌─ PIPELINE STATUS ─────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Workflow              Last Run     Status    Runtime      │  │
│  │  ──────────────────────────────────────────────────────   │  │
│  │  collect-prices        07:00 AM     ✅ OK     3.2s        │  │
│  │  scrape-reddit         07:05 AM     ✅ OK     8.1s        │  │
│  │  scrape-news           07:05 AM     ✅ OK     12.4s       │  │
│  │  scrape-twitter        07:10 AM     ⚠️ Partial 15.3s      │  │
│  │  collect-onchain       07:10 AM     ✅ OK     2.8s        │  │
│  │  collect-fear-greed    07:10 AM     ✅ OK     1.1s        │  │
│  │  analyse-sentiment     07:20 AM     ✅ OK     22.6s       │  │
│  │  detect-divergences    07:30 AM     ✅ OK     5.4s        │  │
│  │  generate-brief        07:35 AM     ✅ OK     18.2s       │  │
│  │  health-check          07:40 AM     ✅ OK     1.0s        │  │
│  │                                                           │  │
│  │  Total pipeline: 32 min  ·  Success rate (7d): 94%        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ DATA FRESHNESS ──────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Source          Last Updated    Records Today  Status     │  │
│  │  ──────────────────────────────────────────────────────   │  │
│  │  CoinCap         07:00 AM       6 coins         ✅ Fresh  │  │
│  │  Reddit (API)    07:05 AM       142 posts       ✅ Fresh  │  │
│  │  News (RSS)      07:05 AM       18 articles     ✅ Fresh  │  │
│  │  Twitter          07:10 AM      23 tweets       ⚠️ Low    │  │
│  │  Etherscan        07:10 AM       4 wallets      ✅ Fresh  │  │
│  │  Fear & Greed     07:10 AM       1 reading      ✅ Fresh  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ API COST TRACKER ────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  Today:      $0.08    ████░░░░░░░░░░░░  (budget: $0.50)  │  │
│  │  This week:  $0.52    ████░░░░░░░░░░░░  (budget: $3.50)  │  │
│  │  This month: $2.14    ████████░░░░░░░░  (budget: $10.00) │  │
│  │                                                           │  │
│  │  Breakdown:                                               │  │
│  │  Haiku (sentiment):   $0.02/day  ·  62 calls today       │  │
│  │  Haiku (divergence):  $0.01/day  ·  6 calls today        │  │
│  │  Sonnet (brief):      $0.05/day  ·  1 call today         │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ ERROR LOG (last 7 days) ─────────────────────────────────┐  │
│  │                                                           │  │
│  │  Feb 12 07:10  ⚠️ scrape-twitter: Rate limited, got 23/  │  │
│  │                   50 tweets. Continued with partial data.  │  │
│  │  Feb 10 07:05  ❌ scrape-news: CoinTelegraph RSS timeout. │  │
│  │                   Retried 3x, used CoinDesk + Decrypt.    │  │
│  │  Feb 8  07:00  ⚠️ collect-prices: Binance validation      │  │
│  │                   showed 1.3% variance on SOL. Flagged.   │  │
│  └───────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

#### PAGE 4: About / How It Works (`/sentinel/about`) — P2, Public

```
┌──────────────────────────────────────────────────────────────────┐
│  ◆ MARKET SENTINEL  ·  How It Works                              │
│                                                                  │
│  ┌─ HERO ────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  An AI-powered crypto intelligence platform that scrapes  │  │
│  │  data from 5+ sources, detects divergences between price  │  │
│  │  and sentiment, and generates daily market briefs with     │  │
│  │  confidence-scored insights.                               │  │
│  │                                                           │  │
│  │  Built for < $10/month  ·  Runs autonomously every day    │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ ARCHITECTURE DIAGRAM (Mermaid rendered) ─────────────────┐  │
│  │  [Data Sources → n8n Workflows → SQLite → Dashboard]      │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ PIPELINE STEPS (expandable sections) ────────────────────┐  │
│  │  [1] Data Collection → [2] AI Sentiment Analysis →        │  │
│  │  [3] Divergence Detection → [4] Brief Generation          │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ TECH STACK ──────────────────────────────────────────────┐  │
│  │  n8n · Node.js · Claude AI · SQLite · Chart.js            │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Built by Alex · alex.dutier@gmail.com                           │
└──────────────────────────────────────────────────────────────────┘
```

### 12.5 Key UI Components (Detailed Specs)

**Confidence Badge**
- Shape: Pill / rounded rectangle (border-radius: 12px), height 24px, padding 4px 12px
- Font: JetBrains Mono 12px bold
- High (80+): Background `#3fb950` at 20% opacity, text `#3fb950`, border 1px solid `#3fb950`
- Medium (50–79): Background `#d29922` at 20% opacity, text `#d29922`, border 1px solid `#d29922`
- Low (< 50): Background `#f85149` at 20% opacity, text `#f85149`, border 1px solid `#f85149`
- Content: "HIGH 78%" or "MED 62%" or "LOW 34%"
- Hover state: Shows tooltip with 4-bar breakdown (source count, category coverage, recency, agreement)

**Divergence Card**
- Container: `#161b22` background, 1px `#30363d` border, border-radius 8px, padding 16px
- Left border: 3px solid coloured accent (green for bullish, red for bearish, amber for narrative shift)
- Header row: Signal icon (coloured circle) + coin name (16px bold) + divergence type (14px) + confidence badge (right-aligned)
- Summary row: "Price: -3.2% · Sentiment: +0.22 · Whales: ↑" in `#8b949e` secondary text
- Expand button: "▼ Expand" right-aligned, `#58a6ff` link colour
- Expanded state: Additional sections with description paragraph, source links (clickable), confidence breakdown bars

**Market Snapshot Table**
- Header row: `#8b949e` uppercase 11px, bottom border
- Data rows: Alternating `#0f1117` / `#161b22` backgrounds for readability
- Coin column: Symbol icon (Unicode ₿ ◆ ◎) + ticker (14px bold)
- Price column: JetBrains Mono 14px, right-aligned
- 24h change: JetBrains Mono, green (`#3fb950`) for positive, red (`#f85149`) for negative, includes + or - prefix
- Sparkline: 80px × 32px Chart.js line, no labels/axes, just the curve. Green if uptrend, red if downtrend (Phase 2)
- Sentiment: Coloured arrow (▲▼→) + word (Bullish/Bearish/Neutral)

**Fear & Greed Gauge**
- Full-width horizontal bar with gradient: `#f85149` → `#d29922` → `#3fb950`
- Pointer triangle below bar marking current value
- Labels below: "Extreme Fear — Fear — Neutral — Greed — Extreme Greed"
- Below the bar: current value (large, 24px JetBrains Mono) + yesterday/last week comparison
- Height: ~100px total including labels

**Stale Data Banner** (conditional)
- Full-width amber (#d29922) background at 15% opacity, 1px solid #d29922 border
- Icon: ⚠ warning triangle
- Text: "Data may be stale — last brief generated [timestamp]. Check system health."
- Appears when most recent brief is > 36 hours old

**Empty State Card** (divergences)
- Same container styling as divergence card but with `#30363d` left border (neutral)
- Text: "No divergences detected today. Markets showed strong alignment between price and sentiment across all tracked coins."

#### Dashboard Acceptance Criteria

- AC-1: Dashboard shows the most recent brief by default. If today's brief hasn't generated yet, show yesterday's with a "Last updated" timestamp.
- AC-2: Stale data warning banner appears when most recent brief is > 36 hours old.
- AC-3: History page displays 14 results per page with Previous/Next pagination.
- AC-4: System Health page returns 401 for unauthenticated requests (HTTP Basic Auth).
- AC-5: All pages render without JavaScript errors in Chrome 120+ and Safari 17+.
- AC-6: Mobile-responsive layout triggers at ≤ 768px breakpoint.
- AC-7: Divergence section shows empty-state card when zero divergences exist.
- AC-8: Dashboard loads in < 3 seconds on a standard broadband connection.

---

## 13. Technical Architecture

### 13.1 n8n Does Everything (Except the Dashboard)

Market Sentinel has a clean two-part architecture: **n8n handles all data collection, scraping, AI analysis, and storage**. **Node.js (catcheroo.com) only serves the dashboard** by reading from SQLite. No Python scripts, no external processes — n8n is the entire backend.

| Layer | Technology | What It Does |
|---|---|---|
| **Data collection & scraping** | n8n workflows | HTTP Request nodes (APIs, page fetching), RSS Read nodes (news feeds), Code nodes (JavaScript + cheerio for HTML parsing) |
| **AI analysis** | n8n workflows | HTTP Request nodes calling Claude API (Haiku for classification, Sonnet for synthesis). Prompts stored in n8n workflow notes. |
| **Structured data storage** | n8n SQLite nodes | n8n writes structured data (prices, sentiment, logs) directly to SQLite |
| **Workflow orchestration** | n8n scheduler | Cron triggers, error workflows, retry logic (3 retries, exponential backoff), conditional branching |
| **Web dashboard** | Node.js (catcheroo.com) | Express server reads from same SQLite file, renders EJS templates, serves Chart.js charts |

```
┌─────────────────── Hostinger VPS (Docker) ───────────────────────┐
│                                                                  │
│  ┌──────────────────────────┐   ┌─────────────────────────────┐  │
│  │        n8n               │   │      catcheroo.com          │  │
│  │     (container)          │   │    (Node.js + Express)      │  │
│  │                          │   │                             │  │
│  │  ALL data work:          │   │  READS from SQLite:         │  │
│  │                          │   │                             │  │
│  │  HTTP Request nodes      │   │  /sentinel     Dashboard    │  │
│  │  → CoinCap, Binance     │   │  /sentinel/history  (P1)    │  │
│  │  → Reddit JSON API      │   │  /sentinel/system   (P1)    │  │
│  │  → Etherscan API (P1)   │   │  /sentinel/about    (P2)    │  │
│  │  → News article pages   │   │  /sentinel/api/*  JSON API  │  │
│  │  → Claude AI API        │   │                             │  │
│  │                          │   │  Chart.js, EJS templates    │  │
│  │  RSS Read nodes          │   │  Dark theme CSS             │  │
│  │  → CoinDesk, CoinTele.. │   │  Inter + JetBrains Mono     │  │
│  │                          │   │                             │  │
│  │  Code nodes (JS)         │   └──────────────┬──────────────┘  │
│  │  → cheerio HTML parsing  │                  │ reads            │
│  │  → Data transformation   │                  │                  │
│  │  → Confidence scoring    │                  │                  │
│  │                          │                  │                  │
│  │  SQLite nodes            │                  │                  │
│  │  → Write structured ─────┼──────────────────┤                  │
│  │    data                  │                  ▼                  │
│  │                          │   ┌─────────────────────────────┐  │
│  └──────────────────────────┘   │    SQLite Database (WAL)     │  │
│                                 │  market_data                 │  │
│                                 │  sentiment_data              │  │
│                                 │  scraped_articles            │  │
│                                 │  daily_briefs                │  │
│                                 │  divergences                 │  │
│                                 │  workflow_logs               │  │
│                                 │  tracked_coins               │  │
│                                 │  known_exchanges             │  │
│                                 └─────────────────────────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
           │
           ▼ External Data (all via n8n HTTP Request / RSS nodes)
   ┌──────────┬──────────┬──────────┬──────────┐
   │ CoinCap  │  Reddit  │  News    │ Alt.me   │
   │  (API)   │  (API)   │ (RSS +   │ (F&G)    │
   │   [P0]   │  [P0]    │  HTTP)   │  [P0]    │
   │          │          │  [P0]    │          │
   └──────────┴──────────┴──────────┴──────────┘
   ┌──────────┬──────────┬──────────┐
   │ Binance  │ Etherscan│ Twitter/ │
   │  (API)   │  (API)   │ X (HTTP) │
   │  [P1]    │  [P1]    │  [P2]    │
   └──────────┴──────────┴──────────┘
           │
           ▼ AI (via n8n HTTP Request node)
   ┌──────────────────────────────────────────────────────────┐
   │  Anthropic Claude API                                    │
   │  • Haiku  → sentiment classification, divergence checks  │
   │  • Sonnet → daily brief synthesis (1 call/day)           │
   └──────────────────────────────────────────────────────────┘
```

### 13.2 SQLite Configuration

SQLite must run in **WAL (Write-Ahead Logging) mode** to support concurrent reads from the Node.js dashboard while n8n writes data during pipeline execution.

```sql
PRAGMA journal_mode=WAL;
PRAGMA busy_timeout=5000;
```

The Node.js `db.js` module must open the database in read-only mode (`readonly: true` in better-sqlite3) and set `busy_timeout` to handle any brief lock contention.

### 13.3 n8n Workflow Inventory

Each workflow is a self-contained pipeline. If one fails, the others continue. All workflows use the standard retry policy (Section 9).

| Workflow | Trigger | Key Nodes | Output | Phase |
|---|---|---|---|---|
| `collect-prices` | Cron 07:00 | HTTP Request (CoinCap, reads `tracked_coins` table) → SQLite (insert market_data) | 6 coin price rows | P0 |
| `scrape-reddit` | Cron 07:05 | HTTP Request (Reddit JSON API, 3 subreddits) → Code (parse posts, extract scores) → SQLite (scraped_articles + sentiment_data) | ~150 posts | P0 |
| `scrape-news` | Cron 07:05 | RSS Read (3 feeds) → HTTP Request (fetch each article URL) → Code (cheerio parse, extract text + coin mentions) → SQLite (scraped_articles) | ~20 articles | P0 |
| `collect-fear-greed` | Cron 07:10 | HTTP Request (Alternative.me) → SQLite (sentiment_data) | 1 index reading | P0 |
| `analyse-sentiment` | Cron 07:20 | Pre-flight budget check → SQLite (read today's scraped_articles) → Code (deduplicate articles P1, batch into groups of 10) → HTTP Request (Claude Haiku API) → Code (parse scores, -1.0 to +1.0) → SQLite (update sentiment_data) | Sentiment scores | P0 |
| `detect-divergences` | Cron 07:30 | Pre-flight budget check → SQLite (read 3-day prices + sentiment) → Code (calculate trends, apply thresholds) → HTTP Request (Claude Haiku) → SQLite (divergences, max 4, min confidence 30) | 0–4 divergences | P0 |
| `generate-brief` | Cron 07:35 | Pre-flight budget check + quorum check → SQLite (read all today's data + divergences) → Code (format prompt) → HTTP Request (Claude Sonnet) → Code (parse JSON, validate schema) → SQLite (daily_briefs) | 1 daily brief | P0 |
| `health-check` | Cron 07:40 | SQLite (read workflow_logs) → Code (check all workflows ran, compute costs) → IF (failures) → HTTP Request (Telegram Bot API alert). Also sends daily "all clear" at 08:00. | Status log | P0 |
| `validate-prices` | Cron 07:02 | HTTP Request (Binance) → SQLite (read today's CoinCap prices) → Code (compare, flag variance per Section 8.6 rules) → SQLite (update market_data with variance flag) | Validation flags | P1 |
| `collect-onchain` | Cron 07:10 | HTTP Request (Etherscan API, wallets from `known_exchanges` exclusion list) → Code (filter large txns per Section 7 thresholds) → SQLite (sentiment_data) | Whale activity | P1 |
| `scrape-twitter` | Cron 07:10 | HTTP Request (nitter primary, embed API fallback) → Code (parse tweets, extract engagement) → SQLite (scraped_articles) | ~50 tweets | P2 |

### 13.4 Node.js Dashboard Structure (added to catcheroo.com)

```
catcheroo.com/
├── routes/
│   └── sentinel.js              # Express router for /sentinel/*
├── views/
│   └── sentinel/
│       ├── layout.ejs           # Dark theme base layout
│       ├── index.ejs            # Main dashboard
│       ├── history.ejs          # Brief history + filters (P1)
│       ├── system.ejs           # Health monitoring, basic auth (P1)
│       ├── about.ejs            # How it works page (P2)
│       └── partials/
│           ├── confidence-badge.ejs
│           ├── divergence-card.ejs
│           ├── empty-state.ejs      # No-divergences card
│           ├── stale-warning.ejs    # Stale data banner
│           ├── market-table.ejs
│           ├── fear-greed.ejs
│           └── sparkline.ejs        # Phase 2
├── public/
│   └── sentinel/
│       ├── css/
│       │   └── sentinel.css     # Dark theme styles (CSS custom properties)
│       └── js/
│           ├── charts.js        # Chart.js: price vs sentiment, sparklines
│           └── sentinel.js      # Expand/collapse cards, tooltips, filters
├── lib/
│   └── sentinel/
│       ├── db.js                # better-sqlite3 connection (readonly, WAL), query helpers
│       ├── brief.js             # Read daily_briefs, format for templates
│       └── divergence.js        # Read divergences, format for templates
```

### 13.5 Database Schema

#### SQLite Schema (structured data)

**tracked_coins** — Configurable coin list
```
coin_symbol TEXT PRIMARY KEY | coin_name TEXT | is_active INTEGER DEFAULT 1 | added_at TEXT
```

**known_exchanges** — Exchange wallet addresses to exclude from whale tracking (P1)
```
address TEXT PRIMARY KEY | exchange_name TEXT | chain TEXT | added_at TEXT
```

**market_data** — Price snapshots from CoinCap/Binance
```
id INTEGER PRIMARY KEY | date TEXT | coin_symbol TEXT | coin_name TEXT | price_usd REAL | market_cap REAL | volume_24h REAL | price_change_24h REAL | price_change_7d REAL | binance_variance REAL | created_at TEXT
```

**sentiment_data** — Aggregated sentiment per coin per day
```
id INTEGER PRIMARY KEY | date TEXT | coin_symbol TEXT | reddit_mentions INTEGER | reddit_sentiment_score REAL | news_mentions INTEGER | news_sentiment_score REAL | twitter_mentions INTEGER | fear_greed_index INTEGER | created_at TEXT
```
> Note: `reddit_sentiment_score` and `news_sentiment_score` use the -1.0 to +1.0 float scale.

**scraped_articles** — Raw scraped news and social content
```
id INTEGER PRIMARY KEY | source TEXT | url TEXT | title TEXT | summary TEXT | coin_mentions TEXT | sentiment_raw REAL | scraped_at TEXT | dedup_cluster_id INTEGER
```
> Note: `dedup_cluster_id` groups duplicate articles (P1). NULL in Phase 1.

**daily_briefs** — Generated intelligence
```
id INTEGER PRIMARY KEY | brief_date TEXT | market_overview TEXT | opportunities_json TEXT | risks TEXT | confidence_score INTEGER | confidence_breakdown_json TEXT | data_sources_count INTEGER | quorum_level TEXT | created_at TEXT
```
> Note: `confidence_breakdown_json` stores the 4-dimension score breakdown for tooltip display. `quorum_level` is "full", "partial", or "insufficient".

**divergences** — Detected divergence events
```
id INTEGER PRIMARY KEY | coin_symbol TEXT | type TEXT | description TEXT | confidence INTEGER | supporting_data_json TEXT | detected_at TEXT | brief_id INTEGER
```

**workflow_logs** — Pipeline execution history
```
id INTEGER PRIMARY KEY | workflow_name TEXT | started_at TEXT | completed_at TEXT | status TEXT | records_fetched INTEGER | records_expected INTEGER | duration_seconds REAL | error_message TEXT | api_cost_usd REAL | created_at TEXT
```

### n8n Workflow Schedule

| Time | Workflow | Description | Phase |
|---|---|---|---|
| 07:00 | `collect-prices` | CoinCap API → fetch prices for tracked coins | P0 |
| 07:02 | `validate-prices` | Binance API → cross-validate prices, flag variance | P1 |
| 07:05 | `scrape-reddit` | Reddit JSON API → top 50 posts from 3 subreddits | P0 |
| 07:05 | `scrape-news` | RSS feeds + article scraping → CoinDesk, CoinTelegraph, Decrypt | P0 |
| 07:10 | `scrape-twitter` | nitter / embed endpoints → crypto tweets | P2 |
| 07:10 | `collect-onchain` | Etherscan API → whale wallet movements | P1 |
| 07:10 | `collect-fear-greed` | Alternative.me API → Fear & Greed Index | P0 |
| 07:20 | `analyse-sentiment` | Budget check → batch scraped content → Claude Haiku → scores (-1 to +1) | P0 |
| 07:30 | `detect-divergences` | Budget check → compare 3-day price vs sentiment trends → Claude Haiku | P0 |
| 07:35 | `generate-brief` | Budget check + quorum check → all data → Claude Sonnet → daily brief | P0 |
| 07:40 | `health-check` | Verify all workflows ran, compute costs, alert on failure | P0 |
| 08:00 | `health-check` | Daily "all clear" Telegram message (dead man's switch) | P0 |

---

## 14. Requirement Prioritisation

### P0 — Must-Have for Phase 1 Launch

Without these, the product doesn't function.

| ID | Requirement | Acceptance Criteria Reference |
|---|---|---|
| P0-01 | Price data collection (CoinCap) for 6 tracked coins | Section 5.5 AC-1 |
| P0-02 | Reddit scraping + sentiment analysis (-1 to +1 scale) | Sections 5.4, 5.5 |
| P0-03 | News RSS + article scraping (at least 2 of 3 sources) | Section 5.5 |
| P0-04 | Fear & Greed Index collection | Section 5.5 |
| P0-05 | Sentiment classification via Claude Haiku | Section 5.4 |
| P0-06 | Daily brief generation via Claude Sonnet | Section 5.1 AC-1 through AC-7 |
| P0-07 | Divergence detection (Bullish + Bearish types only) | Section 5.2 AC-1 through AC-6 |
| P0-08 | Confidence scoring (rule-based, 0–100 integer) | Section 5.3 AC-1 through AC-4 |
| P0-09 | SQLite schema + WAL mode + data storage | Section 13.5 |
| P0-10 | Main dashboard page (`/sentinel`) rendering daily brief | Section 12.4, Dashboard AC-1 through AC-8 |
| P0-11 | Health-check workflow with Telegram alerting + dead man's switch | Sections 8.4, 13.3 |
| P0-12 | Graceful degradation (quorum checks, budget protection) | Section 8 |
| P0-13 | Pipeline runs autonomously for 7 consecutive days | Section 15 |
| P0-14 | Stale data warning on dashboard (> 36h) | Section 8.3, Dashboard AC-2 |
| P0-15 | Empty-state handling for zero divergences | Section 5.2 AC-6, Dashboard AC-7 |
| P0-16 | Error retry policy (3 retries, exponential backoff) | Section 9 |

### P1 — Should-Have (add within 2 weeks of launch)

| ID | Requirement |
|---|---|
| P1-01 | Etherscan on-chain data collection (whale wallets) |
| P1-02 | Narrative Shift + Smart Money Split divergence types |
| P1-03 | History page with filters and pagination (14/page) |
| P1-04 | System Health page (pipeline status, cost tracking, basic auth) |
| P1-05 | Article deduplication across news sources |
| P1-06 | Binance cross-source price validation with variance rules |
| P1-07 | Mobile-responsive layout (≤ 768px breakpoint) |
| P1-08 | Divergence card expand/collapse with source citations |

### P2 — Nice-to-Have (Phase 2+)

| ID | Requirement |
|---|---|
| P2-01 | Twitter/X scraping (nitter primary, embed API fallback) |
| P2-02 | Qdrant vector storage + semantic search (requires full spec: embedding model, UI, cost) |
| P2-03 | Price vs Sentiment chart (Chart.js dual-axis, 14-day) |
| P2-04 | Sparkline mini-charts in market table |
| P2-05 | About / How It Works page |
| P2-06 | Weighted confidence formula (needs 30+ days historical data) |
| P2-07 | CoinPaprika as tertiary price backup |
| P2-08 | n8n-MCP integration for AI-assisted workflow debugging |

---

## 15. Success Metrics

### Phase 1 — It Works

- System runs **7 consecutive days** without manual intervention
- Daily brief generated before 8:00 AM every day (when quorum is met)
- At least **4 data sources** active per day (CoinCap + Reddit + 1 news source + Fear & Greed)
- Total monthly cost **under $10**
- Dashboard loads in **< 3 seconds**
- Confidence scores correctly reflect data quality (no "High" confidence when a data category is missing)
- Graceful degradation handles source failures without pipeline crashes

### Phase 2 — It's Smart

- Divergence detection catches **at least 1 meaningful signal per week** (validated manually)
- Confidence scores correlate with actual data quality across 30+ days
- Historical briefs searchable and filterable on dashboard
- Price vs sentiment chart renders correctly
- Article deduplication reduces duplicate processing by >= 30%

### Phase 3 — It's Impressive

- Telegram notification for high-confidence divergences (>= 80)
- Interactive price vs sentiment overlay chart
- Public access mode with 24h-delayed data (no login required)
- "How It Works" page explaining architecture
- Semantic search across historical briefs via Qdrant

---

## 16. What This Is NOT

- **Not a trading bot** — It provides intelligence, not trade execution.
- **Not real-time** — Daily cadence is intentional (reduces cost, matches the persona's use case).
- **Not a production SaaS** — It's a single-user intelligence tool. Architectural decisions favour simplicity and low cost over multi-tenant scalability.
- **Not using paid data sources** — Every data source must be free (APIs) or scrapeable (websites).

---

## 17. Open Questions

| # | Question | Owner | Impact |
|---|---|---|---|
| OQ-1 | Should the Qdrant semantic search be fully specced for Phase 2 now, or deferred until Phase 1 is stable? | Product | Determines whether Qdrant Docker container is deployed from day 1 |
| OQ-2 | Are there specific whale wallets Alex already tracks that should seed the `known_exchanges` table? | Alex | Affects quality of Phase 1+ on-chain data |
| OQ-3 | Should the daily "all clear" Telegram message include a cost summary, or just a success/fail status? | Alex | Low effort to add, useful for budget awareness |
| OQ-4 | What timezone should all timestamps use? UTC internally with EST display, or EST throughout? | Engineering | Affects all cron schedules and data storage |

---

## 18. Future Roadmap

Beyond the initial 8-week build, these are planned enhancements:

1. **Qdrant semantic search** — Full vector search across briefs, articles, and divergence history. Requires speccing: embedding model (likely `all-MiniLM-L6-v2` self-hosted to avoid cost), n8n embedding workflow, dashboard search UI.
2. **Automated social distribution** — Generate and post daily market insights to Twitter/X automatically. n8n workflows format the daily brief into tweet threads, with Claude generating platform-appropriate copy.
3. **Email newsletter** — Automated daily or weekly email digest sent to subscribers with key insights, divergence alerts, and market summary. n8n handles scheduling and delivery via SMTP or a transactional email service (SendGrid free tier, Resend, etc.).
4. **Multi-coin watchlists** — Admin UI for adding/removing tracked coins (currently manual SQL).
5. **Intra-day alerts** — Move from daily cadence to event-driven alerts for high-confidence divergences.
6. **Historical accuracy tracking** — Compare past divergence signals against actual price outcomes to refine detection and calibrate the weighted confidence formula.
7. **Expanded data sources** — Add DeFi protocol metrics (TVL changes), GitHub commit activity for tracked projects, and exchange order book depth.
8. **Weekly and monthly digests** — Automated summaries spanning longer time windows for trend analysis.
9. **API access** — Expose Market Sentinel data via REST endpoints for integration with other tools (Notion, Slack, Telegram bots).
10. **Multi-agent architecture** — Specialised analyst agents (sentiment, technical, risk) feeding into a synthesis agent for deeper analysis.
