# Market Sentinel — Lessons Learned

> Key decisions, trade-offs, and pitfalls encountered during the planning and design of Market Sentinel. This document captures what worked, what was reconsidered, and why — so future iterations can build on these foundations rather than repeat mistakes.

---

## Architecture Decisions

### Use n8n for everything, not Python scripts

**Decision**: All data collection, web scraping, AI API calls, and storage happen inside n8n workflows. No Python scripts, no separate cron jobs, no external processes.

**Why it matters**: Early designs mixed Python (PRAW for Reddit, snscrape for Twitter, BeautifulSoup for news) with n8n orchestration. This created two systems to monitor, two runtimes to maintain, and made debugging harder — if something failed, you'd need to check both n8n logs and Python error output.

**Lesson**: When a workflow tool like n8n can do the job natively (HTTP Request nodes, RSS Read nodes, Code nodes with cheerio), there's no benefit to adding a second runtime. n8n's Code node runs JavaScript, cheerio handles HTML parsing, and the Claude API is just an HTTP POST. Keeping everything in one system means visual debugging, built-in retries, and a single monitoring dashboard.

**Exception**: If a data source requires a specialised SDK with no HTTP alternative, Python might be justified. But for Market Sentinel's sources (Reddit JSON API, RSS feeds, Etherscan REST API, Twitter embed endpoints), everything is accessible via HTTP.

### SQLite + Qdrant dual-database architecture

**Decision**: Use SQLite for all structured/relational data and Qdrant (self-hosted Docker) for vector embeddings — not a single database for both.

**Why it matters**: The initial design assumed SQLite for everything, with a vague "migrate to PostgreSQL + pgvector later." But the cost analysis showed that Qdrant self-hosted adds zero monthly cost (runs on the existing VPS), provides purpose-built vector search, and doesn't require migrating away from SQLite for structured data.

**Lesson**: Don't conflate structured data storage with vector search. They're different query patterns: SQLite answers "show BTC price on Feb 10" (exact lookup), Qdrant answers "find briefs with similar patterns to today" (semantic similarity). Keeping them separate means each tool does what it's best at, and neither constrains the other. pgvector would have forced a PostgreSQL migration with zero benefit for the structured data side.

### CoinCap over CoinGecko

**Decision**: Use CoinCap as the primary price API, with Binance for cross-validation.

**Why it matters**: Early versions of the PRD specified CoinGecko, which requires a paid API key for anything beyond basic rate limits. CoinCap provides the same data (price, volume, market cap, 24h change) with no API key and no rate limits on REST endpoints.

**Lesson**: Always check the actual pricing of APIs before committing them to the architecture. "Free tier" often means "free until you actually need it." CoinCap's unlimited free access eliminates a cost line item and a point of failure (expired keys, rate limit errors).

### Daily cadence, not real-time

**Decision**: Run the entire pipeline once daily (07:00–07:40 AM), not hourly or in real-time.

**Why it matters**: Real-time processing sounds impressive but adds enormous complexity: WebSocket connections, streaming data pipelines, continuous AI API costs, and much harder debugging. The target user (Active Alex) wants a morning briefing, not a live trading feed.

**Lesson**: Match the system's cadence to the user's actual behaviour. A once-daily pipeline is cheaper (~$0.09/day vs potentially $2+/day for hourly), more reliable (one run to monitor vs 24), and easier to debug (check one execution, not a continuous stream). Intra-day alerts can be added later as an enhancement, not as the baseline architecture.

---

## Data & Scraping

### Graceful degradation over all-or-nothing

**Decision**: Each data source has its own independent n8n workflow. If Twitter scraping fails, the pipeline continues with Reddit + news + prices.

**Why it matters**: Twitter/X scraping is the most fragile source — nitter instances go down, rate limits change, anti-bot measures tighten. If the entire pipeline depended on Twitter working, the system would fail frequently.

**Lesson**: Design for partial data from the start. The confidence scoring system accounts for missing sources (fewer sources = lower confidence score). A brief generated from 5 sources with "Medium" confidence is more useful than no brief at all.

### Reddit JSON API is underrated

**Decision**: Use Reddit's public JSON API (append `.json` to any subreddit URL) instead of PRAW or other libraries.

**Why it matters**: PRAW requires Python, OAuth setup, and API credentials. Reddit's JSON API returns the same data via a simple HTTP GET — no authentication needed for public subreddits (though OAuth can be added for higher rate limits).

**Lesson**: Before reaching for a library or SDK, check if the data is available via a simple HTTP endpoint. Many platforms expose structured data through URLs that don't require authentication or special tooling.

### Batch AI calls to control costs

**Decision**: Batch 10 Reddit posts per Claude Haiku call for sentiment classification, rather than one post per call.

**Why it matters**: At ~150 posts/day, one-by-one classification would mean 150 API calls. Batching 10 per call reduces this to 15 calls — a 10x reduction in API overhead and cost.

**Lesson**: AI API costs scale with call count, not just token count. The per-call overhead (network latency, API rate limits) adds up. Batching is free — the model handles 10 items as easily as 1, and the total token count barely changes since the system prompt is sent once per call.

---

## Frontend & UX

### Dark theme is not optional for crypto

**Decision**: Dark theme (#0f1117 background) as the only theme, not a toggle between light and dark.

**Why it matters**: Every major crypto platform (Binance, CoinGecko, TradingView) uses dark mode as the default. Users expect it. A light-themed crypto dashboard looks like a government website.

**Lesson**: Match the design conventions of the domain. Crypto audiences have strong expectations about visual presentation — dark backgrounds, monospace numbers, green/red for up/down. These aren't arbitrary style choices; they communicate "this is a serious financial tool."

### JetBrains Mono for numbers

**Decision**: Use JetBrains Mono (monospace) for all prices, percentages, and scores. Inter for body text.

**Why it matters**: Monospace fonts make columns of numbers align visually, which matters when scanning a table of coin prices. Proportional fonts cause digits to shift based on character width (1 is narrower than 8), making tables harder to read.

**Lesson**: Typography choices should be functional, not just aesthetic. JetBrains Mono is specifically designed for code and data readability, with features like distinct 0/O and 1/l characters that matter when displaying financial data.

### Confidence scores build trust

**Decision**: Every insight includes a confidence score (High/Medium/Low) that reflects data quality, not prediction certainty.

**Why it matters**: AI-generated market analysis without transparency is just noise. Users need to know whether a "bullish divergence" is based on 5 cross-validated sources or a single Reddit post.

**Lesson**: Surfacing uncertainty is more valuable than hiding it. A "Medium confidence" label with reasoning ("3 of 5 sources available, Twitter scraping failed") gives the user the information they need to calibrate their trust. Phase 2 adds a weighted formula (data volume 30% + source diversity 25% + historical accuracy 25% + recency 20%) for more granular scoring.

---

## Project Planning

### Scope creep through technology additions

**Lesson learned during planning**: The document set went through multiple iterations where features were added, removed, and re-scoped. Web scraping was accidentally removed, then restored. Python was included, then removed entirely. Vector search was "future consideration," then became a concrete Phase 2 deliverable with Qdrant.

**Takeaway**: Each technology addition should be evaluated against the question: "Does this serve the user (better investment decisions) or the engineer (more interesting tech stack)?" Qdrant passed this test — semantic search across historical briefs directly helps find patterns. A multi-agent architecture did not pass — it adds complexity without measurably better output for a single-user system.

### Professional framing matters

**Lesson learned during planning**: The initial PRD was written as a "portfolio project to demonstrate AI skills to future employers." This framing leaked into every section — "Skills This Project Demonstrates," "Interview talking points," "Portfolio Presentation Plan." When the PRD was reframed as a professional business product, the document quality improved because every section had to justify itself on product merit, not resume value.

**Takeaway**: Write documentation as if the product is real and the user is paying for it. This discipline forces clearer thinking about what actually matters. If a feature exists only because "it looks good on a resume," it probably shouldn't exist.

### Cost analysis before commitment

**Lesson learned during planning**: The database decision (SQLite vs vector databases) was informed by a 12-month cost projection across 5 options (SQLite, Qdrant, Pinecone, Weaviate, ChromaDB). Without this analysis, the default would have been "just use PostgreSQL + pgvector" — which would have added unnecessary migration complexity and operational overhead.

**Takeaway**: For infrastructure decisions with long-term cost implications, build a simple projection model before committing. The cost analysis took one session to create but saved weeks of potential rework if the wrong database had been chosen.

---

## What Would Be Done Differently

### Start with the data, not the dashboard

If starting over, the first week would focus entirely on getting real data flowing — scraping, storing, and verifying data quality — before touching any frontend code. The dashboard is useless without reliable data behind it.

### Define the golden set earlier

The evaluation golden set (manually verified divergence examples for testing AI accuracy) should be created in Week 1, not Week 4. Without ground truth data, there's no way to know if the divergence detection is improving or just generating different noise.

### Document prompts from day one

AI prompts evolve rapidly during development. The PROMPTS.md file should be the first document created, not an afterthought. Every prompt change should be versioned here before being updated in the n8n workflow.
