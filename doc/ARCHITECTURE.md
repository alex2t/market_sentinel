# Market Sentinel — Architecture Decision Record

> All decisions optimise for: **low cost, reliability, and leveraging existing infrastructure.**

---

## Infrastructure Map

Everything runs on your existing Hostinger VPS inside Docker containers. No new servers, no cloud services, no monthly bills beyond what you already pay.

```
┌─────────────────── Hostinger VPS (Docker) ───────────────────┐
│                                                              │
│  ┌────────────────┐       ┌─────────────────────────────┐    │
│  │     n8n        │       │     catcheroo.com           │    │
│  │  (container)   │       │     (Node.js + Express)     │    │
│  │                │       │                             │    │
│  │  Scraping &    │──────▶│  /sentinel      Dashboard   │    │
│  │  collection    │  SQL  │  /sentinel/history          │    │
│  │  workflows     │  +    │  /sentinel/system (auth)    │    │
│  │                │ vector│  /sentinel/about            │    │
│  └───────┬────────┘       └──────────┬──────────────────┘    │
│          │                           │                       │
│          ▼                           ▼                       │
│  ┌────────────────────────────────────────────────────┐      │
│  │              SQLite Database                       │      │
│  │  market_data | sentiment_data | scraped_articles | │      │
│  │  daily_briefs | divergences | workflow_logs       │      │
│  └────────────────────────────────────────────────────┘      │
│                                                              │
│  ┌────────────────────────────────────────────────────┐      │
│  │              Qdrant (Docker container)              │      │
│  │  Vector embeddings for semantic search across       │      │
│  │  briefs, articles, and sentiment data               │      │
│  │  REST API on port 6333                              │      │
│  └────────────────────────────────────────────────────┘      │
│                                                              │
│  ┌────────────────────────────────────────────────────┐      │
│  │  n8n-MCP Server (development aid)                  │      │
│  │  Claude Code ←→ n8n workflow creation & debugging  │      │
│  └────────────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────────┘
          │
          ▼ External Data Sources (scraped + API)
  ┌──────────┬──────────┬──────────┬──────────┬──────────┐
  │ CoinCap  │  Reddit  │ Twitter/ │  News    │ Etherscan│
  │  (API)   │  (API)   │ X (HTTP) │ (RSS +   │  (API)   │
  │          │          │          │  HTTP)   │          │
  └──────────┴──────────┴──────────┴──────────┴──────────┘
          │
          ▼ AI API
  ┌──────────────────────────────────────────────────────────┐
  │  Anthropic Claude API                                    │
  │  • Haiku  → sentiment classification, divergence checks  │
  │  • Sonnet → daily brief synthesis (1 call/day)           │
  └──────────────────────────────────────────────────────────┘
```

---

## Key Architecture Decisions

### Decision 1: SQLite for Structured Data (+ Qdrant for Vector Search)

**Chosen**: SQLite for all structured/relational data, Qdrant (self-hosted) for vector embeddings
**Rejected**: PostgreSQL, PostgreSQL + pgvector as a single-database solution

**Why**: Market Sentinel uses two databases, each handling a different type of query. SQLite stores all structured data — prices, sentiment scores, scraped articles, daily briefs, divergences, and workflow logs. These are queried with exact SQL: "show BTC price on Feb 10" or "list divergences from last week." At ~100–200 rows/day, SQLite handles this trivially for years.

Qdrant (see Decision 8) stores vector embeddings of briefs, articles, and divergence descriptions — enabling semantic queries like "find past briefs with a similar pattern to today." It doesn't replace SQLite; it adds a meaning-based search layer on top.

PostgreSQL + pgvector could handle both in one database, but would require migrating away from SQLite and adding a heavier Docker container for zero structured-data benefit at this scale. Keeping them separate means each tool does what it's best at.

**Upgrade path**: If scaling to multiple concurrent users or needing complex relational queries, migrate structured data to PostgreSQL. Qdrant stays independent regardless.

### Decision 2: catcheroo.com over Streamlit

**Chosen**: Integrate into existing Node.js site
**Rejected**: Streamlit dashboard, standalone React app

**Why**: catcheroo.com is already deployed and running Node.js. Adding a `/sentinel` route extends the existing codebase rather than spinning up a standalone tool. It also avoids running another process on a constrained VPS.

**Upgrade path**: If the dashboard needed more interactive features (e.g., real-time charts, complex filtering), a React SPA could be added as a build step while keeping the same Express backend.

### Decision 3: Haiku + Sonnet Model Routing

**Chosen**: Claude Haiku for classification, Claude Sonnet for synthesis
**Rejected**: Single model for everything, multi-provider (OpenAI + Claude)

**Why**: Haiku costs ~20x less than Sonnet. Sentiment classification and divergence checks are simple enough for Haiku. Only the final daily brief synthesis — which requires reasoning across multiple data types — needs Sonnet. This keeps daily cost under $0.10.

Adding a second provider (e.g., GPT-4o-mini) would complicate the codebase with multiple API clients and key management for marginal savings.

### Decision 4: n8n for Orchestration

**Chosen**: n8n workflows
**Rejected**: Python cron jobs, Airflow, Prefect

**Why**: n8n is already running on the VPS. It provides visual workflow editing, built-in retry logic, error handling, and a UI for monitoring. The n8n-MCP integration enables AI-assisted workflow creation and debugging via the emerging MCP protocol.

Python cron jobs would be simpler but offer no visibility. n8n workflows are visual, debuggable, and monitorable through the built-in UI.

### Decision 5: Web Scraping + Free APIs (Not Paid Data Providers)

**Chosen**: Direct scraping via n8n workflows (HTTP Request, RSS Read, Code nodes with cheerio) + free APIs (CoinCap, Binance public, Alternative.me)
**Rejected**: Paid data APIs (CoinGecko Pro, LunarCrush, Santiment, CryptoCompare), external Python scripts

**Why**: Every dollar matters on a constrained budget. Scraping via n8n workflows keeps the entire pipeline in one system: HTTP handling, HTML parsing with cheerio in Code nodes, rate limiting via workflow delays, and graceful degradation when sources change. Everything is visual, debuggable, and monitorable from n8n's UI.

**Trade-off**: Paid APIs (CoinGecko Pro, LunarCrush) would provide cleaner data with less maintenance. But the scraping approach keeps data costs at $0 and gives full control over what gets collected and how.

### Decision 6: n8n for Everything (Not Python Scripts)

**Chosen**: All data collection, scraping, AI analysis, and storage done inside n8n workflows
**Rejected**: Python scripts triggered by n8n, separate cron jobs

**Why**: Keeping everything inside n8n means: (1) one place to monitor and debug, (2) visual workflow editing, (3) built-in retry logic, (4) n8n-MCP integration lets Claude Code create and modify workflows directly. External Python scripts add deployment complexity, a second runtime to maintain, and make debugging harder.

n8n's Code node runs JavaScript natively, and cheerio (for HTML parsing) works in Code nodes. The Claude API is a standard HTTP POST — no SDK needed.

**Trade-off**: Python scripts would offer more library support (pandas, PRAW SDK). But keeping everything in n8n means a single system to monitor, visual debugging, and built-in retries — a more maintainable architecture for a solo-operated system.

### Decision 7: Daily Cadence (Not Real-Time)

**Chosen**: Once-daily analysis pipeline (07:00–07:40)
**Rejected**: Hourly updates, streaming/real-time

**Why**: Daily cadence matches the user persona (morning briefing), minimises API costs, and avoids the complexity of real-time data processing. It also makes the system far more reliable — a single daily pipeline is easier to monitor and debug than continuous processing.

### Decision 8: Qdrant Self-Hosted for Vector Search

**Chosen**: Qdrant (self-hosted Docker container on Hostinger VPS)
**Rejected**: Pinecone (managed), Weaviate (managed/self-hosted), ChromaDB (embedded), pgvector

**Why**: Qdrant runs as a lightweight Docker container alongside the existing n8n and Node.js containers on the Hostinger VPS. It provides dedicated vector search without adding external costs or third-party dependencies. At Market Sentinel's scale (~220 vectors/day, ~80K vectors over 12 months), Qdrant's memory footprint stays under 600MB — well within VPS capacity.

Pinecone offers zero operational overhead but costs $70+/month on paid tiers and locks data into a managed service. Weaviate is more complex to configure and heavier on resources. ChromaDB works well for prototyping but lacks Qdrant's production features (snapshots, filtering, multi-tenancy readiness). pgvector would require migrating from SQLite to PostgreSQL — unnecessary overhead when the structured data layer works fine in SQLite.

**How it fits**: SQLite continues to handle all structured data (prices, sentiment scores, workflow logs). Qdrant stores vector embeddings of daily briefs, scraped articles, and divergence descriptions — enabling semantic search like "find briefs where ETH had bullish divergence similar to today" or "show articles with similar sentiment patterns to last week."

**Architecture**:
- n8n generates embeddings via Claude API (or a lightweight embedding model) during the daily pipeline
- n8n writes vectors to Qdrant via HTTP Request node (Qdrant REST API on port 6333)
- Node.js dashboard queries Qdrant for semantic search results alongside SQLite for structured data
- Docker Compose manages both Qdrant and n8n containers

**Upgrade path**: If scaling to multi-user or needing managed infrastructure, migrate to Qdrant Cloud. The API is identical — only the connection endpoint changes.

---

## Web Scraping Architecture

### Scraping Pipeline Design

Each data source has its own n8n workflow. If one breaks, the others continue. The system degrades gracefully rather than failing completely. All scraping uses **n8n's native nodes** — no Python scripts, no external processes.

```
┌─────────────────────────────────────────────────────────┐
│              SCRAPING LAYER (all inside n8n)             │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │
│  │ Reddit      │  │ Twitter/X   │  │ RSS + cheerio   │ │
│  │ (n8n HTTP   │  │ (n8n HTTP   │  │ (n8n RSS Read + │ │
│  │  Request)   │  │  Request)   │  │  HTTP Request + │ │
│  │             │  │             │  │  Code node)     │ │
│  │ 3 subreddit │  │ nitter /    │  │ 3 news sites:   │ │
│  │ JSON API    │  │ embed API   │  │ CoinDesk        │ │
│  │ top 50 posts│  │ #bitcoin    │  │ CoinTelegraph   │ │
│  │ per sub     │  │ #crypto     │  │ Decrypt         │ │
│  └──────┬──────┘  └──────┬──────┘  └───────┬─────────┘ │
│         │                │                  │           │
│         ▼                ▼                  ▼           │
│  ┌────────────────────────────────────────────────────┐ │
│  │         scraped_articles table (raw data)          │ │
│  │  id | source | url | title | summary | coin_       │ │
│  │  mentions | sentiment_raw | scraped_at             │ │
│  └───────────────────────┬────────────────────────────┘ │
│                          │                              │
│                          ▼                              │
│  ┌────────────────────────────────────────────────────┐ │
│  │  Claude Haiku: Batch sentiment classification      │ │
│  │  (via n8n HTTP Request → Anthropic API)            │ │
│  │  Input: 10 posts/articles per call                 │ │
│  │  Output: sentiment score (-1 to +1) per item       │ │
│  └───────────────────────┬────────────────────────────┘ │
│                          │                              │
│                          ▼                              │
│  ┌────────────────────────────────────────────────────┐ │
│  │  sentiment_data table (aggregated per coin/day)    │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Scraper Resilience Patterns

**Retry with exponential backoff**: Every n8n HTTP Request node has "Retry On Fail" enabled — up to 4 retries (2s → 4s → 8s → 16s). After 4 failures, the Error Workflow logs the failure to `workflow_logs` and the pipeline continues with available data.

**Graceful degradation**: If Twitter scraping fails, the system still runs with Reddit + news + price data. Confidence score drops (fewer sources) but the brief still generates.

**Rate limiting**: Respectful delays between requests, handled via n8n's Wait node and workflow scheduling. Reddit JSON API: 60 req/min (public) or higher with OAuth. News sites: 2-second Wait node between page fetches. Etherscan: 5 req/sec limit enforced via Wait node.

**Modular design**: Each scraper is an independent n8n workflow. If CoinDesk changes their HTML structure, only the `scrape-news` workflow needs updating. No cascade failures.

---

## Frontend Architecture (catcheroo.com/sentinel)

### Technology Stack

- **Server**: Node.js + Express (existing catcheroo.com app)
- **Templating**: EJS (server-side rendered — no build step, no React, no webpack)
- **Styling**: Custom CSS with dark theme variables (PRD §7.2 colour system)
- **Charts**: Chart.js loaded from CDN (price vs sentiment overlay, sparklines)
- **Fonts**: Inter (headings/body), JetBrains Mono (numbers/data) from Google Fonts
- **Icons**: No icon library — use Unicode symbols (▲ ▼ → ↑ ↓) for minimal footprint

### Route Structure

| Route | Description | Auth | Template |
|---|---|---|---|
| `/sentinel` | Main dashboard: today's brief + divergences + market snapshot + Fear & Greed | None (public: 24h delay) | `sentinel/index.ejs` |
| `/sentinel/history` | Past briefs with filter/search | None | `sentinel/history.ejs` |
| `/sentinel/system` | Health status, cost tracker, API stats, error log | Basic auth (owner) | `sentinel/system.ejs` |
| `/sentinel/about` | Architecture diagram, pipeline explanation, GitHub link | None | `sentinel/about.ejs` |
| `/sentinel/api/brief/:date` | JSON API for brief data | None | — (JSON response) |
| `/sentinel/api/divergences` | JSON API for recent divergences | None | — (JSON response) |

### File Structure (added to existing catcheroo.com)

```
catcheroo.com/
├── routes/
│   └── sentinel.js          # Express router for /sentinel/*
├── views/
│   └── sentinel/
│       ├── layout.ejs        # Dark theme base layout
│       ├── index.ejs         # Main dashboard
│       ├── history.ejs       # Brief history + filters
│       ├── system.ejs        # Health monitoring (auth)
│       ├── about.ejs         # How it works page
│       └── partials/
│           ├── confidence-badge.ejs
│           ├── divergence-card.ejs
│           ├── market-table.ejs
│           └── fear-greed.ejs
├── public/
│   └── sentinel/
│       ├── css/
│       │   └── sentinel.css  # Dark theme styles
│       └── js/
│           ├── charts.js     # Chart.js initialisation
│           └── sentinel.js   # Expand/collapse, tooltips
├── lib/
│   └── sentinel/
│       ├── db.js             # SQLite connection + queries
│       ├── brief.js          # Brief data access layer
│       └── divergence.js     # Divergence data access layer
```

### CSS Architecture

Single CSS file with CSS custom properties for the theme:

```css
:root {
  --bg-primary: #0f1117;
  --bg-surface: #161b22;
  --border: #30363d;
  --text-primary: #e1e4e8;
  --text-secondary: #8b949e;
  --green: #3fb950;
  --red: #f85149;
  --amber: #d29922;
  --blue: #58a6ff;
}
```

Mobile-first responsive breakpoints: 375px → 768px → 1200px. Collapsible sections on mobile. No CSS framework — custom styles keep the bundle small.

---

## Data Flow: Daily Pipeline

```
07:00  ┌─ collect-prices ───────────────────────────────┐
       │  CoinCap API → BTC, ETH, SOL + 3 altcoins     │
       │  Binance API → same coins (cross-validation)   │
       │  Compare prices → flag if >1% variance          │
       │  Store → market_data table                      │
       └────────────────────────────────────────────────┘

07:05  ┌─ scrape-reddit ────────────────────────────────┐
       │  n8n HTTP Request → Reddit JSON API              │
       │  r/cryptocurrency (top 50 hot+new)              │
       │  r/bitcoin (top 50), r/ethtrader (top 50)       │
       │  Code node → parse posts, extract data          │
       │  Store → scraped_articles + sentiment_data      │
       └────────────────────────────────────────────────┘

07:05  ┌─ scrape-news ─────────────────────────────────┐
       │  RSS → CoinDesk, CoinTelegraph, Decrypt        │
       │  For each article: HTTP fetch → cheerio parse   │
       │  Extract: title, summary, coin mentions         │
       │  Store → scraped_articles                       │
       └────────────────────────────────────────────────┘

07:10  ┌─ scrape-twitter ──────────────────────────────┐
       │  n8n HTTP Request → nitter / embed endpoints     │
       │  #bitcoin, #crypto, #ethereum                   │
       │  Code node → parse tweets, engagement, time     │
       │  Store → scraped_articles                       │
       └────────────────────────────────────────────────┘

07:10  ┌─ collect-onchain ─────────────────────────────┐
       │  Etherscan API → top whale wallets              │
       │  Track large transactions (>100 ETH, >1 BTC)   │
       │  Store → sentiment_data (on-chain column)       │
       └────────────────────────────────────────────────┘

07:10  ┌─ collect-fear-greed ──────────────────────────┐
       │  Alternative.me API → Fear & Greed Index        │
       │  Store → sentiment_data                         │
       └────────────────────────────────────────────────┘

07:20  ┌─ analyse-sentiment ────────────────────────────┐
       │  Batch Reddit posts (10 per API call)           │
       │  → Claude Haiku: classify sentiment (-1 to +1)  │
       │  Batch news articles (5 per API call)           │
       │  → Claude Haiku: classify sentiment + extract    │
       │  Aggregate scores → sentiment_data               │
       └────────────────────────────────────────────────┘

07:30  ┌─ detect-divergences ───────────────────────────┐
       │  Compare: 3-day price trend vs 3-day sentiment  │
       │  Per coin: check 4 divergence types             │
       │  → Claude Haiku: classify divergence type       │
       │  Store → divergences table                      │
       └────────────────────────────────────────────────┘

07:35  ┌─ generate-brief ──────────────────────────────┐
       │  Gather: prices, sentiment, divergences,        │
       │          Fear & Greed, on-chain signals          │
       │  → Claude Sonnet: synthesise daily brief         │
       │  Store → daily_briefs table                      │
       └────────────────────────────────────────────────┘

07:40  ┌─ health-check ────────────────────────────────┐
       │  Verify: all workflows completed successfully    │
       │  Log: runtime, API costs, data freshness         │
       │  Alert: Telegram if any failure                  │
       └────────────────────────────────────────────────┘
```

---

## Database Schema (SQLite)

### Phase 1 Schema

```sql
CREATE TABLE market_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date DATE NOT NULL,
    coin_symbol VARCHAR(10) NOT NULL,
    coin_name VARCHAR(100),
    price_usd DECIMAL(18, 8),
    market_cap BIGINT,
    volume_24h BIGINT,
    price_change_24h DECIMAL(10, 4),
    price_change_7d DECIMAL(10, 4),
    price_validation_status VARCHAR(20) DEFAULT 'ok',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(date, coin_symbol)
);

CREATE TABLE sentiment_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date DATE NOT NULL,
    coin_symbol VARCHAR(10) NOT NULL,
    reddit_mentions INTEGER DEFAULT 0,
    reddit_sentiment_score DECIMAL(5, 2),
    twitter_mentions INTEGER DEFAULT 0,
    news_mentions INTEGER DEFAULT 0,
    news_sentiment_score DECIMAL(5, 2),
    fear_greed_index INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(date, coin_symbol)
);

CREATE TABLE scraped_articles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source VARCHAR(50) NOT NULL,
    url TEXT,
    title TEXT,
    summary TEXT,
    coin_mentions TEXT,
    sentiment_raw DECIMAL(5, 2),
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE daily_briefs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    brief_date DATE NOT NULL UNIQUE,
    market_overview TEXT,
    opportunities_json TEXT,
    risks TEXT,
    confidence_score INTEGER,
    data_sources_count INTEGER,
    raw_json TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE divergences (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    coin_symbol VARCHAR(10) NOT NULL,
    type VARCHAR(30) NOT NULL,
    description TEXT,
    confidence INTEGER,
    supporting_data_json TEXT,
    detected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    brief_id INTEGER REFERENCES daily_briefs(id)
);

CREATE TABLE workflow_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    workflow_name VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    runtime_seconds DECIMAL(8, 2),
    api_cost_usd DECIMAL(8, 4),
    error_message TEXT,
    executed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Phase 2 addition
CREATE TABLE weekly_summaries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    week_start DATE NOT NULL,
    week_end DATE NOT NULL,
    summary_json TEXT,
    divergences_count INTEGER,
    accuracy_notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_market_data_date ON market_data(date);
CREATE INDEX idx_market_data_symbol ON market_data(coin_symbol);
CREATE INDEX idx_sentiment_data_date ON sentiment_data(date);
CREATE INDEX idx_scraped_articles_source ON scraped_articles(source);
CREATE INDEX idx_scraped_articles_date ON scraped_articles(scraped_at);
CREATE INDEX idx_divergences_coin ON divergences(coin_symbol);
CREATE INDEX idx_divergences_type ON divergences(type);
CREATE INDEX idx_workflow_logs_name ON workflow_logs(workflow_name);
```

---

## API Integration Details

### CoinCap (Primary Price Source)

```
GET https://api.coincap.io/v2/assets?ids=bitcoin,ethereum,solana,...
```
Returns price, volume, market cap, 24h change. One call covers all tracked coins. Free, no API key needed.

### Binance Public API (Cross-Validation)

```
GET https://api.binance.com/api/v3/ticker/24hr?symbol=BTCUSDT
```
Returns price, volume, 24h change. No API key for public endpoints. Used to validate CoinCap prices (flag >1% variance).

### Reddit (n8n HTTP Request → JSON API)

Reddit's public JSON API (append `.json` to any subreddit URL) returns structured data without authentication. OAuth can be added for higher rate limits (free Reddit app credentials).
- n8n node: HTTP Request → `https://www.reddit.com/r/cryptocurrency/hot.json?limit=50`
- Subreddits: r/cryptocurrency, r/bitcoin, r/ethtrader
- Pull: Top 50 posts from last 24h (hot + new)
- Extract via Code node: title, score, comment_count, created_utc

### News (n8n RSS Read → HTTP Request → Code node with cheerio)

RSS Read node for discovery, then HTTP Request node fetches each article page, and a Code node uses cheerio to parse the HTML and extract article text:
- CoinDesk: `https://www.coindesk.com/arc/outboundfeeds/rss/`
- CoinTelegraph: `https://cointelegraph.com/rss`
- Decrypt: `https://decrypt.co/feed`

### Twitter/X (n8n HTTP Request → nitter / embed endpoints)

n8n HTTP Request node hits nitter instances or Twitter embed API endpoints to fetch public tweets without an API key:
- Hashtags: #bitcoin, #crypto, #ethereum
- Extract via Code node: text, like_count, retweet_count, datetime
- Fallback: If nitter is down, use alternative public endpoints or skip (graceful degradation)

### Etherscan (Free API)

```
GET https://api.etherscan.io/api?module=account&action=txlist&address=WHALE_ADDRESS&apikey=FREE_KEY
```
Free tier: 5 req/sec, 100K calls/day. Track 5–10 known whale wallets.

### Alternative.me (Fear & Greed)

```
GET https://api.alternative.me/fng/?limit=1
```
Returns: value (0–100), value_classification.

---

## Monitoring & Alerting

| Check | Method | Alert |
|---|---|---|
| Workflow failures | n8n error workflow → Telegram bot | Immediate |
| Data freshness | health-check workflow | If any source > 12h stale |
| API cost | Log per-call cost in workflow_logs | If daily cost > $0.50 |
| Dashboard uptime | HTTP check in health-check workflow | If /sentinel returns non-200 |
| Scraper health | Check scraped_articles count per source | If Reddit < 10 posts or news < 5 articles |
| Price validation | CoinCap vs Binance variance check | If variance > 1% |
| Disk space | SQLite file size check | If > 500MB |
| Qdrant health | HTTP GET to Qdrant health endpoint | If Qdrant container down or unresponsive |

---

## Security & Privacy

- **API keys**: Stored as n8n credentials and `.env` file (never committed to git)
- **Database**: SQLite file permissions restricted on VPS
- **Public access**: Unauthenticated visitors see 24h-delayed data. `/sentinel/system` is behind basic auth.
- **No user data**: Market Sentinel processes only public market data. No PII.
- **Rate limiting**: All scrapers respect source rate limits via n8n Wait nodes. Reddit: 60 req/min. News: 2s delays. Etherscan: 5 req/sec.
- **Scraping ethics**: Only scrape publicly available data. Respect robots.txt. Use User-Agent headers.

---

## Future Considerations (Not Building Now)

These are evaluated but deferred enhancements — worth building when the core system is stable and the use case demands them:

- **Automated social distribution**: Generate and post daily market insights to Twitter/X, email newsletters, and other social platforms. n8n workflows can handle scheduling and formatting per platform, with Claude generating platform-appropriate copy from the daily brief.
- **Multi-agent architecture**: Separate analyst agents (sentiment, technical, risk) feeding into a synthesiser. Worth building when the daily brief needs more analytical depth.
- **Webhook API**: Let other tools (Notion, Slack) pull Market Sentinel data.
- **Multi-user support**: Auth, per-user coin watchlists, personalised briefs. Would require PostgreSQL migration.
- **Real-time alerts**: Move from daily cadence to event-driven alerts when significant divergences are detected intra-day.
