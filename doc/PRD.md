# Product Requirements Document: Market Sentinel
## Crypto Market Intelligence Platform

---

# 1. PRODUCT VISION

## 1.1 Executive Summary
**Market Sentinel** is an AI-powered crypto intelligence platform that transforms fragmented market data into actionable investment insights. By synthesizing price movements, social sentiment, news narratives, and on-chain activity, it identifies divergences and opportunities that individual investors typically miss.

## 1.2 Problem Statement
Crypto investors face three critical challenges:
1. **Information Overload**: Thousands of data points across multiple platforms (Twitter, Reddit, news sites, price trackers)
2. **Signal vs Noise**: Difficulty distinguishing meaningful trends from market noise
3. **Missed Opportunities**: Lack of tools to detect divergences (e.g., price rising while smart money exits)

## 1.3 Solution Overview
Market Sentinel acts as an institutional-grade research analyst, available 24/7, delivering:
- **Daily Intelligence Briefs**: Synthesized market analysis in plain English
- **Divergence Alerts**: Automated detection of price/sentiment misalignments
- **Historical Context**: RAG-powered semantic search across past market conditions
- **Confidence-Scored Insights**: Every recommendation includes data quality assessment

## 1.4 Success Metrics
- **User Engagement**: Daily active users checking morning brief
- **Actionability**: 70%+ of users report taking investment action based on insights
- **Accuracy**: Divergence alerts correlate with 60%+ price movements within 7 days
- **Portfolio Growth**: Users demonstrate insights inform investment decisions

---

# 2. USER PERSONAS

## Primary Persona: "Active Alex"
- **Profile**: Individual crypto investor, 3-5 years experience
- **Investment Style**: Holds 5-10 positions, rebalances monthly
- **Pain Points**: 
  - Spends 2+ hours daily consuming crypto content
  - Misses early signals buried in social media noise
  - Uncertain when divergences are significant vs. random
- **Goals**: 
  - Reduce research time to 30 minutes daily
  - Identify opportunities before mainstream awareness
  - Validate investment theses with data-backed confidence

## Secondary Persona: "Research Rachel"
- **Profile**: Deep-dive researcher, investigates 1-2 coins thoroughly before investing
- **Investment Style**: High-conviction, long-term holds
- **Pain Points**:
  - Needs historical context ("What happened last time BTC had this pattern?")
  - Struggles to connect narrative shifts with price action
  - Wants data provenance and confidence levels
- **Goals**:
  - Query historical sentiment around key events
  - Understand WHY divergences matter
  - Access institutional-quality research without $10K/month subscriptions

---

# 3. CORE FEATURES (End-State Product)

## 3.1 Automated Executive Summaries
**What**: Daily 3-paragraph intelligence brief synthesizing 24-hour market activity

**User Experience**:
- User opens app/email at 8:00 AM
- Sees structured brief:
  - **Paragraph 1**: Market overview (fear/greed, macro trends, dominant narratives)
  - **Paragraph 2**: Top 3 opportunities with rationale (e.g., "ETH showing bullish divergence: price -3%, social sentiment +22%, whale accumulation detected")
  - **Paragraph 3**: Risk factors and caution areas
- Each insight tagged with confidence score (e.g., "Confidence: 78% - High data volume, consistent cross-source signals")

**Business Value**:
- Replaces 2 hours of manual research
- Actionable insights without technical jargon
- Clear decision framework (opportunities vs. risks)

**Data Requirements**:
- 24-hour price movements (top 50 coins)
- Social sentiment deltas (Reddit, Twitter volume + tone)
- News headline analysis (CoinDesk, Cointelegraph)
- Fear & Greed Index
- On-chain metrics (whale wallet activity)

---

## 3.2 Divergence Detection System
**What**: Automated alerts when price action contradicts sentiment, social activity, or on-chain behavior

**User Experience**:
- User receives push notification: "🚨 BTC Negative Divergence Detected"
- Opens alert detail:
  - **Signal**: "Price +5.2% (24h) | Sentiment -18% | Whale Wallets: Net Selling"
  - **Historical Context**: "Last 3 occurrences of this pattern preceded -8% correction within 5 days"
  - **Confidence Score**: "82% - Strong historical correlation, high-quality data"
  - **Recommended Action**: "Consider taking profits or tightening stop-loss"

**Divergence Types**:
1. **Bullish Divergence**: Price declining + Sentiment improving + Accumulation increasing
2. **Negative Divergence**: Price rising + Sentiment deteriorating + Distribution increasing
3. **Narrative Shift**: Price flat + Social mentions surging (early momentum indicator)
4. **Smart Money Split**: Retail bullish + Whale wallets selling

**Business Value**:
- Prevents emotional FOMO buying at tops
- Identifies accumulation zones before breakouts
- Quantifies "gut feeling" with data

**Technical Requirements**:
- Real-time sentiment scoring algorithm
- Price momentum calculation (vs. 7-day, 30-day baselines)
- On-chain transaction monitoring (large wallet movements)
- Pattern matching against historical divergences (min. 90 days history)

---

## 3.3 Semantic Search (RAG-Powered)
**What**: Natural language queries across historical market data and sentiment

**User Experience**:
- User types: *"What were people saying about Ethereum before the merge last year?"*
- System returns:
  - **Timeline View**: Sentiment score graph (July-Sept 2024)
  - **Top Themes**: Extracted from Reddit/Twitter (e.g., "Energy efficiency", "Validator fears", "Deflationary narrative")
  - **Price Correlation**: Did sentiment predict price movement?
  - **Comparison**: "Current ETH sentiment is 32% more bullish than pre-merge period"

**Use Cases**:
- Research historical context for investment decisions
- Validate if current narrative is unique or repeating pattern
- Compare sentiment around similar events (e.g., "All Bitcoin halvings sentiment analysis")

**Business Value**:
- Institutional-grade research capability for retail users
- Data-driven contrarian indicators (inverse crowd sentiment)
- Educational: Learn what signals preceded past moves

**Technical Requirements**:
- Vector database storing embedded historical data (price, sentiment, news)
- Minimum 12 months historical data for pattern recognition
- Embedding model for semantic similarity matching
- RAG pipeline connecting user query → relevant context → AI synthesis

---

## 3.4 Confidence Scoring Framework
**What**: Every insight includes transparency about data quality and reliability

**Scoring Methodology**:
```
Confidence Score = f(Data Volume, Source Diversity, Historical Accuracy, Recency)

High Confidence (80-100%):
- 5+ data sources agreeing
- High historical correlation (70%+ accuracy)
- Fresh data (<6 hours old)

Medium Confidence (50-79%):
- 3-4 data sources
- Moderate historical correlation (50-69%)
- Recent data (<24 hours)

Low Confidence (0-49%):
- <3 data sources
- Limited historical precedent
- Stale data (>24 hours)
```

**User Experience**:
- Every insight displays confidence badge (color-coded: Green/Yellow/Red)
- Hover tooltip explains: *"75% Confidence - Based on 4 data sources (Reddit, CoinDesk, on-chain, price). Historical pattern matched 8/11 times."*
- Low-confidence insights flagged: *"⚠️ Limited Data - Proceed with caution"*

**Business Value**:
- Builds user trust (no "black box" recommendations)
- Reduces liability (users understand uncertainty)
- Demonstrates analytical rigor (enterprise credibility)

---

# 4. PRODUCT ROADMAP (12 Weeks)

## Phase 1: Foundation (Weeks 1-2)
**Objective**: Prove core value with minimal viable product

### Deliverables:
1. **Daily Market Brief** (v0.1)
   - Single daily analysis of top 20 coins
   - Basic sentiment scoring from Reddit r/cryptocurrency
   - 3-paragraph executive summary
   - Simple confidence scoring (High/Medium/Low)

2. **Data Pipeline** (n8n workflows)
   - Scheduled daily data collection (7:00 AM)
   - CoinCap API for prices
   - Reddit PRAW for social sentiment
   - RSS feeds for news headlines
   - SQLite database for storage

3. **Basic Dashboard** (Streamlit)
   - Display today's brief
   - Show top 5 opportunities
   - List identified risks
   - Simple UI: Title, date, analysis sections

### Success Criteria:
- ✅ System runs automatically daily without manual intervention
- ✅ Brief generated within 30 minutes of data collection
- ✅ User (you) finds at least 1 actionable insight per day
- ✅ Total cost <$20/month (only Claude API)

### User Flow (Phase 1):
```
7:00 AM → Data collected automatically (n8n)
7:30 AM → Analysis generated (Claude API)
8:00 AM → User opens Streamlit dashboard
         → Reads 3-paragraph brief
         → Reviews top opportunities
         → Checks confidence scores
         → Decides on action
```

---

## Phase 2: Intelligence Layer (Weeks 3-5)
**Objective**: Add memory and pattern recognition

### New Deliverables:
1. **Historical Context Engine**
   - Store 30 days of analysis in vector database
   - Simple comparisons: "This pattern last seen on [date]"
   - Track prediction accuracy (did divergences predict price moves?)

2. **Enhanced Divergence Detection**
   - Implement 4 divergence types (bullish, negative, narrative shift, smart money split)
   - Alert system (email or displayed prominently in dashboard)
   - Include historical win rate for each pattern

3. **Confidence Scoring v2**
   - Formula-based scoring (data volume + source diversity + recency)
   - Display detailed breakdown (tooltip showing contributing factors)
   - Track and display accuracy over time

4. **Expanded Data Sources**
   - Add Fear & Greed Index
   - Add Binance API for volume verification
   - Add on-chain data (Etherscan free tier - whale wallets)

### Success Criteria:
- ✅ Vector database stores and retrieves 30 days of data
- ✅ Divergence alerts trigger correctly (manually verify 10 test cases)
- ✅ Confidence scores correlate with actual outcome accuracy
- ✅ User can answer: "When did we last see this pattern?"

### User Flow (Phase 2):
```
Morning Routine:
→ Open dashboard
→ See today's brief WITH historical context
   "BTC bullish divergence detected (last seen Jan 15, resulted in +12% move)"
→ Check divergence alerts section
   "⚠️ 2 Active Divergences - ETH (negative), SOL (bullish)"
→ Review confidence scores
   "Today's analysis: 78% confidence (high data quality)"
→ Make investment decision
```

---

## Phase 3: Agent Architecture (Weeks 6-9)
**Objective**: Multi-agent analysis + semantic search capability

### New Deliverables:
1. **Specialized AI Agents**
   - **Sentiment Analyst Agent**: Focuses on social media + news tone
   - **Technical Analyst Agent**: Price patterns, volume, momentum
   - **Risk Manager Agent**: Identifies red flags, validates other agents
   - **Synthesizer Agent**: Combines findings into coherent narrative

2. **Semantic Search Interface**
   - Search bar: "What was sentiment before Bitcoin halving 2024?"
   - Returns: Timeline, sentiment graph, key themes, price outcome
   - Compare functionality: "Compare ETH merge vs Shanghai upgrade sentiment"

3. **Improved Data Quality**
   - Add Twitter/X scraping (via snscraper)
   - Add LunarCrush social metrics
   - Expand to top 50 coins (from 20)
   - 90-day historical data minimum

4. **Dashboard v2**
   - Add search interface
   - Agent breakdown view (see what each agent concluded)
   - Interactive charts (sentiment vs price overlay)

### Success Criteria:
- ✅ Agents produce distinct analyses (not redundant)
- ✅ Semantic search returns relevant results (80%+ user satisfaction)
- ✅ 90 days of data enables meaningful pattern detection
- ✅ Search queries return results in <5 seconds

### User Flow (Phase 3):
```
Research Mode:
→ User investigating Ethereum investment
→ Types: "ETH sentiment before major upgrades"
→ System returns:
   • Merge (Sept 2022): Sentiment +45%, Price +8% (7 days after)
   • Shanghai (Apr 2023): Sentiment +32%, Price +12% (7 days after)
   • Dencun (Mar 2024): Sentiment +28%, Price +5% (7 days after)
   
→ Current ETH sentiment: +38%
→ System suggests: "Historical pattern indicates moderate bullish opportunity"
→ Confidence: 71% (3 comparable events, consistent pattern)

Decision Mode:
→ Check agent breakdown:
   • Sentiment Agent: "Social volume +65%, positive tone"
   • Technical Agent: "Bullish momentum, volume confirming"
   • Risk Agent: "No major red flags, macro supportive"
→ Synthesizer summary: "Moderate conviction buy signal"
→ User makes informed decision
```

---

## Phase 4: Production Polish (Weeks 10-12)
**Objective**: Fully automated, publicly shareable, production-ready

### New Deliverables:
1. **Full Automation (n8n)**
   - All workflows orchestrated through n8n
   - Error handling and retry logic
   - Data quality monitoring (alert if sources fail)
   - Automatic recovery from API failures

2. **Alert System**
   - Telegram bot for divergence alerts
   - Email digest option (morning brief sent automatically)
   - Customizable alert thresholds (user sets minimum confidence level)

3. **Public Demo Version**
   - Clean, professional UI
   - Shareable dashboard URL
   - Demo mode (uses sample data, no API costs)
   - Portfolio piece for job applications

4. **Content Generation**
   - Auto-publish daily brief to blog (optional)
   - Twitter bot posting interesting divergences (optional)
   - Weekly summary report generation

5. **Documentation**
   - Technical architecture document
   - User guide
   - API documentation (if exposing endpoints)
   - Case studies (examples of successful predictions)

### Success Criteria:
- ✅ System runs 7 days without manual intervention
- ✅ <5% data collection failure rate
- ✅ Public demo receives positive feedback from 10+ reviewers
- ✅ Portfolio piece ready for job applications

### User Flow (Phase 4):
```
Automated Morning:
6:00 AM → n8n triggers data collection
6:45 AM → All agents complete analysis
7:00 AM → Brief generated and stored
7:05 AM → Email sent to user
7:05 AM → Telegram alerts sent (if divergences detected)

User Experience:
→ Wakes up to email: "Market Sentinel - Daily Brief"
→ Telegram notification: "🚨 BTC Negative Divergence - 85% Confidence"
→ Opens email/app at convenience
→ Reads synthesized brief (3 paragraphs)
→ Reviews agent analysis if deep-diving
→ Uses semantic search for historical context
→ Makes investment decision in <10 minutes

Passive Mode (No action needed):
→ System runs automatically
→ User only checks when divergence alerts trigger
→ Historical data accumulates for better pattern recognition
```

---

# 5. TECHNICAL ARCHITECTURE (High-Level)

## 5.1 Data Flow Architecture
```
[Data Sources] → [n8n Orchestration] → [Storage] → [AI Processing] → [Presentation]

Data Sources:
- CoinCap API (prices)
- Binance API (volume verification)
- Reddit PRAW (social sentiment)
- Twitter snscraper (social mentions)
- RSS Feeds (news)
- Fear & Greed Index
- Etherscan (on-chain)

n8n Workflows:
- Scheduled triggers (daily 7:00 AM)
- Error handling and retries
- Data transformation
- Webhook triggers for real-time alerts

Storage:
- SQLite (Phases 1-2)
- PostgreSQL + pgvector (Phases 3-4)
- Vector embeddings for semantic search

AI Processing:
- Claude Sonnet 4 (primary reasoner)
- Multi-agent orchestration (Phase 3+)
- RAG pipeline for semantic search
- Confidence scoring algorithm

Presentation:
- Streamlit dashboard
- Telegram bot
- Email templates
- Optional: Public web app
```

## 5.2 Data Schema (Conceptual)

### Core Tables:
1. **market_data**: Daily price, volume, market cap for all tracked coins
2. **sentiment_data**: Reddit mentions, Twitter volume, news mentions, sentiment scores
3. **on_chain_data**: Whale wallet movements, transaction volume, active addresses
4. **analysis_results**: Daily briefs, opportunities, risks, confidence scores
5. **divergences**: Detected divergences with type, confidence, historical comparison
6. **embeddings**: Vector representations of all text data (for semantic search)

### Relationships:
- Analysis results reference market_data + sentiment_data + on_chain_data
- Divergences link to specific coins and dates
- Embeddings enable cross-time similarity searches

---

# 6. KEY FEATURES BREAKDOWN

## 6.1 Executive Summary Feature

### Input Requirements:
- Last 24 hours of market data (all tracked coins)
- Last 24 hours of social sentiment
- Last 24 hours of news headlines
- Current fear & greed index
- Previous day's analysis (for comparison)

### Processing Logic:
1. **Sentiment Analyzer Agent** extracts dominant themes from social + news
2. **Technical Analyzer Agent** identifies price outliers and volume anomalies
3. **Risk Manager Agent** flags concerning patterns or macro risks
4. **Synthesizer Agent** combines findings into 3-paragraph narrative

### Output Format:
```
MARKET SENTINEL BRIEF - [Date]
Confidence: XX%

MARKET OVERVIEW
[Paragraph 1: Macro sentiment, fear/greed, dominant narratives, overall market direction]

OPPORTUNITIES
[Paragraph 2: Top 3 coins showing bullish signals with specific metrics and confidence levels]

RISKS & CAUTION
[Paragraph 3: Coins showing weakness, market-wide risks, recommended defensive actions]

---
Data Sources: 7 | Analysis Time: 45 seconds | Next Update: Tomorrow 8:00 AM
```

### User Value:
- 5-minute read replaces 2+ hours of research
- Clear action items (opportunities to investigate)
- Risk awareness (prevents blind FOMO)
- Daily habit formation (check brief over morning coffee)

---

## 6.2 Divergence Detection Feature

### Detection Logic:

#### Bullish Divergence:
- Price: Declining or flat (-5% to +2% range)
- Sentiment: Improving (+10% or more increase in positive mentions)
- On-Chain: Accumulation (large wallets buying)
- Volume: Increasing
- **Signal**: Smart money accumulating while retail fearful

#### Negative Divergence:
- Price: Rising (+5% or more)
- Sentiment: Deteriorating (-10% or more decrease, or rising FUD)
- On-Chain: Distribution (large wallets selling)
- Volume: Declining or fake (wash trading indicators)
- **Signal**: Retail FOMO while smart money exiting

#### Narrative Shift:
- Price: Relatively flat (±3%)
- Sentiment: Surging mentions (+50% or more)
- News: Increasing positive coverage
- **Signal**: Early momentum before price movement

### Alert Format:
```
🚨 DIVERGENCE ALERT

Coin: Bitcoin (BTC)
Type: Negative Divergence
Confidence: 82%

CURRENT STATE:
• Price: +5.2% (24h) | $67,450
• Sentiment: -18% (declining positive mentions)
• On-Chain: 3 whale wallets sold 2,400 BTC (last 12h)
• Volume: -12% (declining interest)

HISTORICAL CONTEXT:
Last 3 occurrences of this pattern:
• Jan 15, 2026: -8% correction within 5 days
• Dec 3, 2025: -12% correction within 7 days
• Nov 8, 2025: -6% correction within 3 days

Average outcome: -8.7% within 6 days

RECOMMENDATION:
Consider taking profits or tightening stop-loss to protect gains.

---
Alert Time: 2:34 PM | Data Sources: 5 | Next Check: 6:00 PM
```

### User Value:
- Prevents buying tops (emotional FOMO control)
- Identifies accumulation zones (contrarian opportunities)
- Quantified risk assessment (historical outcomes)
- Timely alerts (act before crowd realizes)

---

## 6.3 Semantic Search Feature

### Query Processing:
1. User enters natural language question
2. System converts to embedding vector
3. Searches vector database for similar historical contexts
4. Retrieves relevant data points (price, sentiment, news from that period)
5. Claude synthesizes findings into structured answer

### Example Queries & Responses:

**Query**: *"What were people saying about Ethereum before the merge last year?"*

**Response**:
```
ETHEREUM PRE-MERGE SENTIMENT ANALYSIS
Period: July 1 - Sept 14, 2024

SENTIMENT TIMELINE:
Early July: Cautious optimism (Sentiment Score: +12%)
Mid-August: Peak excitement (Sentiment Score: +45%)
Week before merge: Nervous anticipation (Sentiment Score: +28%)

TOP THEMES (from Reddit + Twitter):
1. Energy efficiency narrative (+78% mentions)
2. Validator centralization concerns (-23% mentions)
3. Deflationary tokenomics (+65% mentions)
4. "Buy the rumor, sell the news" warnings (-15% mentions)

PRICE CORRELATION:
Pre-merge (60 days): ETH +22%
Post-merge (7 days): ETH -8% (sell-off)
Post-merge (30 days): ETH +12% (recovery)

CURRENT COMPARISON:
Today's ETH sentiment: +38%
vs. Pre-merge peak: -7% (less euphoric)
vs. Pre-merge average: +15% (more bullish)

INSIGHT:
Current sentiment is elevated but not at euphoric pre-merge levels. Historical pattern suggests potential for continued upside before major event, followed by short-term selloff.

Confidence: 74% (Strong historical data, but market conditions differ)
```

### User Value:
- Learn from history without manual research
- Validate current sentiment vs. past patterns
- Discover non-obvious correlations
- Build conviction or recognize warning signs

---

## 6.4 Confidence Scoring Feature

### Scoring Algorithm:

```
Confidence Score = Weighted Average of:

1. Data Volume Score (30% weight):
   - 5+ sources = 100 points
   - 3-4 sources = 70 points
   - 1-2 sources = 40 points

2. Source Diversity Score (25% weight):
   - All 4 categories covered (price, sentiment, news, on-chain) = 100 points
   - 3 categories = 75 points
   - 2 categories = 50 points
   - 1 category = 25 points

3. Historical Accuracy Score (25% weight):
   - Pattern matched 80%+ of time = 100 points
   - Pattern matched 60-79% = 75 points
   - Pattern matched 40-59% = 50 points
   - Pattern matched <40% or no history = 25 points

4. Data Recency Score (20% weight):
   - <6 hours old = 100 points
   - 6-24 hours = 75 points
   - 24-48 hours = 50 points
   - >48 hours = 25 points

Final Score = (0.30 × DS) + (0.25 × SS) + (0.25 × HA) + (0.20 × DR)
```

### Display Format:
```
Confidence: 78% ⬤⬤⬤⬤⬤⬤⬤○○○

Breakdown:
✓ Data Volume: Strong (5 sources)
✓ Source Diversity: Excellent (all categories)
✓ Historical Accuracy: Good (matched 7/10 times)
⚠ Data Recency: Moderate (18 hours old)

What this means:
This insight is based on robust, diverse data with proven historical patterns. 
The main limitation is data is not real-time, so very recent developments may not be reflected.
```

### User Value:
- Transparent decision-making (no black box)
- Risk calibration (adjust position size based on confidence)
- Trust building (honest about limitations)
- Learning tool (understand what makes insights reliable)

---

# 7. GO-TO-MARKET STRATEGY

## 7.1 Phase 1-2: Private Use (Weeks 1-5)
**Goal**: Validate product for personal use

- Build for yourself first
- Track daily usage and value derived
- Iterate based on what's actually useful
- Document interesting findings (prepare case studies)

## 7.2 Phase 3: Limited Beta (Weeks 6-9)
**Goal**: Get external validation

- Share with 5-10 crypto investors you know
- Collect feedback on feature priorities
- Measure engagement (how often do they check?)
- Refine UI based on user behavior

## 7.3 Phase 4: Public Portfolio Piece (Weeks 10-12)
**Goal**: Use for job applications

- Publish public demo version
- Write technical blog post about architecture
- Share on LinkedIn, Twitter (crypto + AI communities)
- Include in job applications as evidence of:
  - AI/ML product development
  - Enterprise-grade architecture thinking
  - Ability to ship complete products
  - Domain expertise (crypto + fintech)

## 7.4 Future Monetization (Post-Launch)
**Options**:
- Freemium model (basic brief free, advanced features paid)
- Subscription ($10-30/month for premium insights)
- API access for developers
- White-label solution for crypto platforms
- **Note**: Not the immediate goal, but demonstrates business thinking

---

# 8. SUCCESS METRICS (By Phase)

## Phase 1 Success:
- [ ] System runs automatically 7 days straight
- [ ] User (you) checks brief 5/7 days
- [ ] At least 1 actionable insight per week
- [ ] Total monthly cost <$20

## Phase 2 Success:
- [ ] Divergence detection triggers 2-3 times per week
- [ ] 60%+ of divergences correlate with price moves (7-day window)
- [ ] Confidence scores accurate (high confidence = higher success rate)
- [ ] Historical context adds value in 50%+ of briefs

## Phase 3 Success:
- [ ] Semantic search returns relevant results 80%+ of time
- [ ] Beta users check product 3+ times per week
- [ ] Agent breakdown provides additional insight beyond summary
- [ ] 90 days of data enables pattern recognition

## Phase 4 Success:
- [ ] Zero manual intervention for 14 days
- [ ] Public demo receives 50+ views
- [ ] Positive feedback from 10+ external reviewers
- [ ] Used successfully in 2+ job applications

---

# 9. RISK MITIGATION

## Technical Risks:

**Risk**: Data sources become unavailable or change APIs
- **Mitigation**: Use multiple redundant sources; n8n error handling; fallback logic

**Risk**: Claude API costs exceed budget
- **Mitigation**: Cache analyses; batch processing; set hard spending limits

**Risk**: Vector database performance degrades with scale
- **Mitigation**: Start with SQLite; upgrade to PostgreSQL only when needed; implement data retention policies

## Product Risks:

**Risk**: Insights are too generic or obvious
- **Mitigation**: Focus on divergences (non-obvious signals); include confidence scoring; iterate based on usage

**Risk**: Users don't trust AI recommendations
- **Mitigation**: Full transparency (show data sources); confidence scoring; disclaimers; focus on "insight" not "advice"

**Risk**: Scope creep (trying to build too much)
- **Mitigation**: Strict phase deliverables; resist adding features until current phase complete

---

# 10. NEXT STEPS (Week 1 Action Plan)

## Day 1-2: Setup
- [ ] Set up development environment
- [ ] Create n8n instance (self-hosted or cloud)
- [ ] Set up Anthropic Claude API access
- [ ] Create SQLite database with initial schema
- [ ] Set up Streamlit development environment

## Day 3-4: Data Pipeline
- [ ] Build n8n workflow #1: CoinCap API data collection
- [ ] Build n8n workflow #2: Reddit sentiment collection
- [ ] Build n8n workflow #3: RSS news feed parsing
- [ ] Test workflows individually
- [ ] Verify data storage in SQLite

## Day 5-6: Analysis Engine
- [ ] Create Claude prompt template for daily analysis
- [ ] Build Python script to fetch data and call Claude
- [ ] Implement basic confidence scoring (high/medium/low)
- [ ] Test with manual data inputs
- [ ] Generate first complete analysis

## Day 7: Integration & Polish
- [ ] Build Streamlit dashboard (basic version)
- [ ] Connect n8n workflows to trigger Python analysis
- [ ] End-to-end test: data collection → analysis → display
- [ ] Document any issues/learnings
- [ ] Schedule first automated run for next morning

**Week 1 Goal**: Wake up on Day 8 to an automated brief waiting for you.

---

# 11. CONCLUSION

Market Sentinel transforms from a personal tool (Phase 1) into a portfolio-worthy product (Phase 4) while solving a real problem you face daily. The phased approach ensures:

1. **Quick wins**: Working product in 2 weeks
2. **Iterative learning**: Each phase builds on previous learnings
3. **Manageable scope**: Clear deliverables prevent overwhelm
4. **Career value**: Demonstrates full-stack AI product development

By Week 12, you'll have:
- A production-grade AI product
- Portfolio piece showcasing modern AI stack
- Real-world usage data and case studies
- Tangible evidence of enterprise architecture thinking
- Content for blog posts and social media

**Most importantly**: You'll have built something you actually use daily, solving your own information overload problem while developing the exact skills AI companies are hiring for.

---

**Document Version**: 1.0  
**Last Updated**: February 9, 2026  
**Owner**: Alex (Product Manager)  
**Status**: Ready for Development - Phase 1
