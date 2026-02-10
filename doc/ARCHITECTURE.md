# Market Sentinel - Technical Architecture

**Last Updated**: [Date]  
**Current Phase**: Phase 1 - Foundation  
**Status**: In Development

---

## 1. TECHNOLOGY STACK

### Data Collection Layer
- **Orchestration**: n8n (self-hosted on Hostinger VPS)
- **APIs Used**:
  - CoinCap API (free tier) - Price/market data
  - Reddit PRAW - Social sentiment
  - RSS Feeds - News aggregation
  - [Add others as implemented]
- **Scraping Tools**: 
  - [To be added in Phase 2/3]

### Data Storage Layer
- **Current Database**: SQLite
  - **Location**: [/path/to/database]
  - **Backup Strategy**: [To be defined]
- **Future Migration**: PostgreSQL + pgvector (Phase 3)

### AI Processing Layer
- **Primary Model**: Claude Sonnet 4 (via Anthropic API)
- **API Key Storage**: [Environment variables / secure method]
- **Cost Management**: 
  - Daily analysis budget: [Set limit]
  - Monitoring approach: [To be defined]

### Presentation Layer
- **Dashboard**: Streamlit
  - **Hosting**: [Local / Cloud - TBD]
  - **Port**: [Default or custom]
- **Alerts**: [To be added in Phase 4]

---

## 2. INFRASTRUCTURE

### Hosting Environment
- **VPS Provider**: Hostinger
- **Server Specs**: [Add specs]
- **OS**: [Ubuntu version / other]
- **Access**: [SSH details - DO NOT COMMIT CREDENTIALS]

### n8n Configuration
- **Version**: [n8n version]
- **Installation Method**: [Docker / npm / other]
- **Access URL**: [Internal URL]
- **Backup**: [Workflow export strategy]

### Development Environment
- **Local Machine**: [Mac/Windows/Linux]
- **Python Version**: [3.x]
- **Virtual Environment**: [venv / conda / none]
- **IDE**: [VS Code / PyCharm / other]

---

## 3. DATABASE SCHEMA

### Phase 1 Schema (SQLite)

```sql
-- Table: market_data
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
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(date, coin_symbol)
);

-- Table: sentiment_data
CREATE TABLE sentiment_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date DATE NOT NULL,
    coin_symbol VARCHAR(10) NOT NULL,
    reddit_mentions INTEGER DEFAULT 0,
    reddit_sentiment_score DECIMAL(5, 2),
    news_mentions INTEGER DEFAULT 0,
    news_sentiment_score DECIMAL(5, 2),
    fear_greed_index INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(date, coin_symbol)
);

-- Table: daily_analysis
CREATE TABLE daily_analysis (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date DATE NOT NULL UNIQUE,
    market_overview TEXT,
    opportunities JSON,
    risks JSON,
    confidence_score INTEGER,
    data_sources_count INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Add indexes for performance
CREATE INDEX idx_market_data_date ON market_data(date);
CREATE INDEX idx_market_data_symbol ON market_data(coin_symbol);
CREATE INDEX idx_sentiment_data_date ON sentiment_data(date);
```

### Schema Evolution Notes
- **Phase 2 Additions**: [Document new tables/columns]
- **Phase 3 Migration**: [Plan for PostgreSQL migration]

---

## 4. n8n WORKFLOWS

### Workflow 1: Market Data Collection
- **Trigger**: Schedule (Daily at 7:00 AM)
- **Nodes**:
  1. HTTP Request → CoinCap API (top 20 coins)
  2. Function → Transform/clean data
  3. SQLite → Insert into market_data table
  4. [Error handling node]
- **Output**: JSON stored in database
- **Error Handling**: [Retry logic / notifications]
- **Workflow ID**: [n8n workflow ID]

### Workflow 2: Reddit Sentiment Collection
- **Trigger**: Schedule (Daily at 7:15 AM)
- **Nodes**:
  1. [PRAW integration approach]
  2. [Sentiment scoring method]
  3. SQLite → Insert into sentiment_data
- **Output**: Sentiment scores by coin
- **Workflow ID**: [n8n workflow ID]

### Workflow 3: RSS News Collection
- **Trigger**: Schedule (Daily at 7:15 AM)
- **Nodes**:
  1. RSS Parser → CoinDesk feed
  2. RSS Parser → Cointelegraph feed
  3. Function → Extract coin mentions
  4. SQLite → Update sentiment_data
- **Workflow ID**: [n8n workflow ID]

### Workflow 4: Analysis Trigger
- **Trigger**: Schedule (Daily at 7:30 AM)
- **Nodes**:
  1. Check if data collection complete
  2. Webhook/HTTP Request → Trigger Python analysis script
  3. [Conditional error handling]
- **Workflow ID**: [n8n workflow ID]

---

## 5. ANALYSIS ENGINE

### Python Application Structure
```
/market-sentinel/
├── src/
│   ├── data/
│   │   ├── database.py          # SQLite connection & queries
│   │   └── fetcher.py           # Fetch data for analysis
│   ├── analysis/
│   │   ├── analyzer.py          # Main analysis orchestrator
│   │   ├── confidence.py        # Confidence scoring logic
│   │   └── prompts.py           # Claude prompt templates
│   ├── utils/
│   │   └── helpers.py           # Utility functions
│   └── main.py                  # Entry point
├── dashboard/
│   └── streamlit_app.py         # Streamlit dashboard
├── config/
│   └── config.yaml              # Configuration (non-sensitive)
├── requirements.txt
└── .env                         # API keys (DO NOT COMMIT)
```

### Key Dependencies
```
anthropic>=0.18.0
sqlite3 (built-in)
streamlit>=1.30.0
pandas>=2.0.0
python-dotenv>=1.0.0
[Add others as needed]
```

### Claude API Integration
- **Endpoint**: Anthropic Messages API
- **Model**: claude-sonnet-4-20250514
- **Max Tokens**: [Typical: 2000-4000]
- **Rate Limiting**: [Strategy for staying under budget]
- **Prompt Caching**: [To be implemented if needed]

---

## 6. CONFIDENCE SCORING ALGORITHM

### Implementation (Phase 1 - Simple)
```python
def calculate_confidence_simple(data):
    """
    Phase 1: Basic confidence scoring
    Returns: "High", "Medium", or "Low"
    """
    source_count = count_data_sources(data)
    data_age_hours = get_data_age(data)
    
    if source_count >= 4 and data_age_hours < 12:
        return "High"
    elif source_count >= 3 and data_age_hours < 24:
        return "Medium"
    else:
        return "Low"
```

### Implementation (Phase 2 - Formula-based)
```python
def calculate_confidence_v2(data):
    """
    Phase 2: Weighted scoring (0-100)
    Formula from PRD Section 6.4
    """
    data_volume_score = calculate_data_volume(data)      # 30% weight
    source_diversity_score = calculate_diversity(data)   # 25% weight
    historical_accuracy = get_historical_accuracy(data)  # 25% weight
    recency_score = calculate_recency(data)              # 20% weight
    
    confidence = (
        0.30 * data_volume_score +
        0.25 * source_diversity_score +
        0.25 * historical_accuracy +
        0.20 * recency_score
    )
    
    return round(confidence)
```

---

## 7. DATA FLOW DIAGRAM

```
[Phase 1 Data Flow]

7:00 AM: CoinCap API → n8n → SQLite (market_data)
7:15 AM: Reddit PRAW → n8n → SQLite (sentiment_data)
7:15 AM: RSS Feeds → n8n → SQLite (sentiment_data)
7:30 AM: n8n triggers Python script
         ↓
         Python fetches data from SQLite
         ↓
         Data formatted into prompt
         ↓
         Claude API call (analysis)
         ↓
         Response parsed & stored (daily_analysis table)
         ↓
8:00 AM: Streamlit dashboard displays results
```

---

## 8. DEPLOYMENT & OPERATIONS

### Monitoring
- **System Health**: [How to monitor n8n workflows]
- **Data Quality**: [Checks for missing/stale data]
- **API Usage**: [Track Claude API costs]
- **Dashboard Uptime**: [If hosted publicly]

### Backup Strategy
- **Database Backups**: [Frequency and location]
- **n8n Workflow Exports**: [Version control approach]
- **Code Repository**: [GitHub repo - private/public]

### Disaster Recovery
- **Database Corruption**: [Restore process]
- **VPS Failure**: [Backup VPS or migration plan]
- **API Key Compromise**: [Rotation procedure]

---

## 9. SECURITY CONSIDERATIONS

### API Key Management
- **Storage**: Environment variables via .env file
- **Access Control**: [Who has access to VPS]
- **Rotation**: [Schedule for key rotation]

### Database Security
- **Access**: [Local only / network accessible?]
- **Backup Encryption**: [If storing sensitive data]

### Code Security
- **Version Control**: Git (private repo)
- **Secrets**: NEVER commit .env or credentials
- **Dependencies**: Regular updates for security patches

---

## 10. PERFORMANCE OPTIMIZATION

### Current Performance (Baseline)
- **Data Collection Time**: [Measure in Phase 1]
- **Analysis Time**: [Claude API response time]
- **Dashboard Load Time**: [Initial measurement]

### Optimization Opportunities
- **Phase 1**: [Keep simple, measure baseline]
- **Phase 2**: [Add caching if needed]
- **Phase 3**: [Database query optimization]
- **Phase 4**: [Full performance tuning]

---

## 11. TECHNICAL DEBT LOG

### Known Issues
| Issue | Impact | Priority | Planned Fix |
|-------|--------|----------|-------------|
| [Example: No error handling in workflow] | High | P0 | Phase 1 Week 2 |
| [Add issues as they arise] | | | |

### Future Improvements
- [ ] Implement comprehensive logging
- [ ] Add automated testing
- [ ] Set up CI/CD pipeline
- [ ] Database query optimization
- [ ] [Add others]

---

## 12. LESSONS LEARNED (Technical)

### What Worked Well
- [Document successful technical decisions]

### What Didn't Work
- [Document failed approaches and why]

### Would Do Differently
- [Hindsight improvements]

---

## 13. PHASE-SPECIFIC NOTES

### Phase 1 (Weeks 1-2)
**Key Decisions**:
- [Decision 1 and rationale]
- [Decision 2 and rationale]

**Technical Challenges**:
- [Challenge encountered and solution]

### Phase 2 (Weeks 3-5)
**Key Decisions**:
- [To be filled]

### Phase 3 (Weeks 6-9)
**Key Decisions**:
- [To be filled]

### Phase 4 (Weeks 10-12)
**Key Decisions**:
- [To be filled]

---

## 14. MIGRATION PLANS

### SQLite → PostgreSQL (Phase 3)
**Why Migrate**:
- Vector search requirements (pgvector)
- Better concurrent access
- Production scalability

**Migration Steps**:
1. [Step 1]
2. [Step 2]
3. [Testing approach]
4. [Rollback plan]

**Risks & Mitigations**:
- [Risk 1]: [Mitigation]

---

## 15. EXTERNAL INTEGRATIONS

### Current Integrations
| Service | Purpose | API Limits | Cost | Status |
|---------|---------|------------|------|--------|
| CoinCap | Price data | Unlimited | Free | Active |
| Reddit (PRAW) | Sentiment | 60 req/min | Free | [Status] |
| Anthropic Claude | Analysis | Pay-per-use | ~$10/mo | Active |

### Planned Integrations
| Service | Purpose | Target Phase | Notes |
|---------|---------|--------------|-------|
| Binance API | Volume verify | Phase 2 | Free tier |
| Etherscan | On-chain data | Phase 2 | 5 req/sec free |
| Twitter/X | Sentiment | Phase 3 | Scraping approach |

---

**END OF ARCHITECTURE DOCUMENT**

---

## Document Maintenance

- Update this document whenever making significant technical decisions
- Review and update at the end of each phase
- Keep as single source of truth for all architecture questions
- Use this document to onboard others or explain system in interviews
