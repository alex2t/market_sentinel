# Market Sentinel — Prompt Library

> All prompts used in Market Sentinel's n8n workflows. Each prompt is called via HTTP Request node → Anthropic Claude API. Prompts are stored here as the single source of truth and referenced in n8n workflow notes.

---

## Prompt Design Principles

- **Structured output**: Every prompt requests JSON output with a defined schema. This makes parsing in n8n Code nodes reliable and eliminates brittle string parsing.
- **Cost-aware model routing**: Haiku handles classification and scoring tasks (cheap, fast). Sonnet handles synthesis tasks that require reasoning across multiple data types (1 call/day).
- **Batch inputs**: Where possible, multiple items are sent in a single API call to reduce cost and latency. Sentiment classification batches 10 posts per call; news articles batch 5 per call.
- **Explicit confidence reasoning**: Every prompt asks the model to explain its confidence level, not just output a score. This makes debugging easier and builds trust in the output.

---

## 1. Sentiment Classification (Claude Haiku)

**Used in**: `analyse-sentiment` workflow (Cron 07:20)
**Batching**: 10 posts/articles per API call
**Cost**: ~$0.02/day

```
You are a crypto market sentiment analyst. Classify the sentiment of each post or article below on a scale from -1.0 (extremely bearish) to +1.0 (extremely bullish). A score of 0.0 means neutral.

For each item, return:
- sentiment_score: float between -1.0 and +1.0
- confidence: float between 0.0 and 1.0 (how confident you are in this classification)
- reasoning: one sentence explaining why

Consider:
- Explicit bullish/bearish language
- Fear, uncertainty, doubt (FUD) indicators
- Hype, FOMO, euphoria indicators
- Factual vs opinion content (factual = closer to neutral)
- Spam or low-quality content (flag as confidence: 0.1)

Input posts:
{posts_json}

Respond with valid JSON only:
{
  "classifications": [
    {
      "id": "{post_id}",
      "sentiment_score": 0.0,
      "confidence": 0.0,
      "reasoning": ""
    }
  ]
}
```

**Notes**: The `{posts_json}` placeholder is populated by the n8n Code node that batches scraped_articles into groups of 10. Each post includes: id, source, title, summary (first 500 chars).

---

## 2. Divergence Classification (Claude Haiku)

**Used in**: `detect-divergences` workflow (Cron 07:30)
**Input**: 3-day price trends + 3-day sentiment trends per coin
**Cost**: ~$0.02/day

```
You are a crypto market divergence analyst. Given the price and sentiment data below for {coin_symbol}, determine if a meaningful divergence exists.

Divergence types:
1. BULLISH_DIVERGENCE: Price dropping or flat, but sentiment turning positive and/or accumulation signals. Price change: -5% to +2% AND sentiment change: +10%+.
2. BEARISH_DIVERGENCE: Price rising, but sentiment souring and/or distribution signals. Price change: +5%+ AND sentiment change: -10%+.
3. NARRATIVE_SHIFT: Price flat (±3%), but sudden surge in social mentions (+50%+) — something is brewing.
4. SMART_MONEY_SPLIT: Retail sentiment (Reddit) bullish but on-chain shows large wallet distribution, or vice versa.
5. NONE: No meaningful divergence detected.

3-day price data:
{price_data_json}

3-day sentiment data:
{sentiment_data_json}

On-chain signals (if available):
{onchain_data_json}

Respond with valid JSON only:
{
  "coin_symbol": "{coin_symbol}",
  "divergence_type": "NONE",
  "confidence": 0,
  "description": "",
  "supporting_evidence": [
    {
      "source": "",
      "data_point": "",
      "relevance": ""
    }
  ]
}

If no divergence exists, set divergence_type to "NONE" and confidence to 0. Only flag divergences you are genuinely confident about — false positives erode trust.
```

**Notes**: This prompt runs once per tracked coin (6–15 coins). At 6 coins, that's 6 Haiku calls. At 15 coins, batch into groups of 3 to keep calls manageable.

---

## 3. Daily Brief Synthesis (Claude Sonnet)

**Used in**: `generate-brief` workflow (Cron 07:35)
**Input**: All today's data — prices, sentiment, divergences, Fear & Greed, on-chain
**Cost**: ~$0.05/day (single call)

```
You are Market Sentinel, an AI-powered crypto intelligence analyst. Generate today's daily market brief based on the data below.

The brief has 3 sections:

1. MARKET OVERVIEW (150–200 words): What moved in the last 24h and why. Cover BTC, ETH, and the most notable altcoins. Reference the Fear & Greed Index. Be specific with numbers — prices, percentages, volumes. Write in a direct, analytical tone. No hype, no hedging.

2. OPPORTUNITIES (100–150 words): Top 3 signals worth watching. Lead with divergences if any were detected. For each opportunity, cite the specific data points that support it. If fewer than 3 strong signals exist, say so — don't pad.

3. RISKS_AND_CAUTION (80–120 words): Key risk factors today. Bearish divergences, deteriorating sentiment, on-chain distribution patterns. Be specific and cite evidence.

Also provide:
- confidence_score: integer 0–100 reflecting data quality (NOT prediction certainty). Score based on: number of data sources available, data freshness, cross-source agreement, and coverage completeness.
- confidence_reasoning: one sentence explaining the score.
- data_sources_count: how many distinct sources contributed to this brief.

Today's data:

PRICES:
{prices_json}

SENTIMENT (aggregated per coin):
{sentiment_json}

DIVERGENCES DETECTED:
{divergences_json}

FEAR & GREED INDEX:
{fear_greed_json}

ON-CHAIN SIGNALS:
{onchain_json}

Respond with valid JSON only:
{
  "brief_date": "{date}",
  "market_overview": "",
  "opportunities_json": [
    {
      "rank": 1,
      "coin": "",
      "signal": "",
      "evidence": "",
      "confidence": 0
    }
  ],
  "risks": "",
  "confidence_score": 0,
  "confidence_reasoning": "",
  "data_sources_count": 0
}

Write for a crypto investor who wants a 2-minute morning read. Be direct. Cite data. No disclaimers or legal hedging — this is intelligence, not financial advice.
```

**Notes**: This is the only Sonnet call in the daily pipeline. All input data is pre-formatted by the n8n Code node that precedes this HTTP Request. The response JSON is parsed by a subsequent Code node and inserted into `daily_briefs`.

---

## 4. News Article Extraction (n8n Code Node — No AI)

**Used in**: `scrape-news` workflow (Cron 07:05)
**Method**: cheerio HTML parsing in n8n Code node (no Claude API call)

```javascript
// This runs in n8n's Code node, not as a Claude prompt.
// cheerio parses the fetched HTML and extracts article content.

const cheerio = require('cheerio');
const html = $input.first().json.data; // HTML from HTTP Request node
const $ = cheerio.load(html);

// Remove noise
$('script, style, nav, footer, aside, .ad, .sidebar').remove();

// Extract article body (adjust selectors per source)
const title = $('h1').first().text().trim();
const paragraphs = $('article p, .post-content p')
  .map((i, el) => $(el).text().trim())
  .get()
  .filter(p => p.length > 50);

const summary = paragraphs.slice(0, 3).join(' ');

// Detect coin mentions
const coins = ['bitcoin', 'btc', 'ethereum', 'eth', 'solana', 'sol',
               'cardano', 'ada', 'polkadot', 'dot', 'avalanche', 'avax'];
const textLower = (title + ' ' + summary).toLowerCase();
const mentions = coins.filter(c => textLower.includes(c));

return [{
  json: {
    title,
    summary: summary.substring(0, 1000),
    coin_mentions: [...new Set(mentions)].join(','),
    full_text_length: paragraphs.join(' ').length
  }
}];
```

**Notes**: This is not an AI prompt — it's JavaScript running in n8n's Code node. Included here because it's a core part of the data extraction pipeline. Selectors may need updating when news sites change their HTML structure.

---

## 5. Embedding Generation (Claude API or Lightweight Model)

**Used in**: `embed-and-store` workflow (runs after `generate-brief`)
**Target**: Qdrant vector database (REST API on port 6333)
**Cost**: ~$0.50–1.00/month

```
Generate a vector embedding for the following text. This embedding will be used for semantic similarity search — finding briefs, articles, or divergences with similar meaning or market patterns.

Text to embed:
{text_content}

Metadata to store alongside the vector:
{metadata_json}
```

**Notes**: The embedding approach depends on the chosen model. Options include Claude's embedding endpoint (if available), or a lightweight open-source model like `all-MiniLM-L6-v2` running locally. The n8n workflow generates the embedding, then POSTs it to Qdrant's REST API:

```
POST http://localhost:6333/collections/{collection_name}/points
{
  "points": [
    {
      "id": "{uuid}",
      "vector": [0.1, 0.2, ...],
      "payload": {
        "date": "2026-02-12",
        "type": "brief",
        "coin_symbols": ["BTC", "ETH"],
        "confidence_score": 78
      }
    }
  ]
}
```

Three Qdrant collections are used: `briefs_vectors`, `articles_vectors`, `divergences_vectors`. Each stores embeddings with relevant metadata as payload for filtered semantic search.

---

## 6. Semantic Search Query (Qdrant)

**Used in**: Node.js dashboard (`/sentinel/api/search?q=...`)
**Method**: Generate embedding for query text, then search Qdrant

```
POST http://localhost:6333/collections/briefs_vectors/points/search
{
  "vector": [0.1, 0.2, ...],
  "limit": 5,
  "filter": {
    "must": [
      {
        "key": "confidence_score",
        "range": { "gte": 50 }
      }
    ]
  },
  "with_payload": true
}
```

**Notes**: The dashboard generates an embedding for the user's search query, sends it to Qdrant, and displays the top 5 semantically similar briefs/articles. Filters can narrow results by date, coin, confidence level, or divergence type.

---

## Prompt Versioning

| Prompt | Current Version | Last Updated | Change Log |
|---|---|---|---|
| Sentiment Classification | v1.0 | Initial build | Baseline prompt |
| Divergence Classification | v1.0 | Initial build | Baseline prompt |
| Daily Brief Synthesis | v1.0 | Initial build | Baseline prompt |
| News Extraction (cheerio) | v1.0 | Initial build | Baseline selectors |
| Embedding Generation | v1.0 | Initial build | Approach TBD (Claude embeddings vs local model) |
| Semantic Search Query | v1.0 | Initial build | Baseline Qdrant query structure |

**Update process**: When a prompt changes, update this file first, then update the corresponding n8n workflow. This file is the canonical reference — n8n workflows should match what's documented here.
