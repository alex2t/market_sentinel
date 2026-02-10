# Market Sentinel - Claude API Prompts

**Purpose**: Central repository for all Claude API prompts used in Market Sentinel  
**Last Updated**: [Date]  
**Current Phase**: Phase 1

---

## PROMPT VERSIONING GUIDE

**Naming Convention**: `[feature]_v[version]_[date]`

**Version History Format**:
- **v1.0**: Initial implementation
- **v1.1**: Minor refinements (improved clarity, added examples)
- **v1.2**: Bug fixes (corrected logic errors)
- **v2.0**: Major changes (restructured approach)

**Tracking**: Document what changed and why in each version

---

# 1. DAILY MARKET BRIEF PROMPT

## Version 1.0 (Phase 1 - Simple)

**Purpose**: Generate daily 3-paragraph market analysis  
**Date Created**: [Date]  
**Status**: Active / Deprecated  
**Estimated Token Count**: ~800-1200 tokens (input) + ~500-1000 tokens (output)

### Prompt Template:

```
You are a professional cryptocurrency market analyst providing daily intelligence briefs for informed investors.

MARKET DATA (Last 24 hours):
{market_data}

SENTIMENT SIGNALS:
Reddit Activity:
{reddit_data}

News Headlines:
{news_headlines}

Fear & Greed Index: {fear_greed_index}

YOUR TASK:
Generate a concise 3-paragraph market intelligence brief following this structure:

PARAGRAPH 1 - MARKET OVERVIEW:
Synthesize the overall market sentiment, dominant narratives, and macro trends. Include the Fear & Greed Index context. Keep to 4-5 sentences.

PARAGRAPH 2 - OPPORTUNITIES:
Identify the top 3 coins showing the most promising signals. For each, briefly explain:
- What metric(s) are compelling
- Why this matters (divergence, momentum, etc.)
- Specific data points supporting the opportunity
Use concrete numbers. Keep to 5-6 sentences.

PARAGRAPH 3 - RISKS & CAUTION:
Highlight key risk factors:
- Coins showing weakness or concerning patterns
- Market-wide risks or red flags
- Recommended defensive actions
Keep to 4-5 sentences.

OUTPUT FORMAT:
Return the analysis in this exact JSON structure:
{
  "date": "YYYY-MM-DD",
  "market_overview": "paragraph 1 text",
  "opportunities": [
    {
      "coin": "BTC",
      "signal": "brief description",
      "data_points": "specific metrics"
    },
    // ... up to 3 opportunities
  ],
  "risks": "paragraph 3 text",
  "confidence_assessment": "High/Medium/Low",
  "data_sources_used": ["list", "of", "sources"]
}

GUIDELINES:
- Be specific with numbers and percentages
- Avoid generic statements
- Focus on divergences and non-obvious signals
- Write in professional but accessible language
- No bullet points - use prose within the JSON values
```

### Implementation Notes:
- **Token Management**: [Typical usage per call]
- **Response Time**: [Average seconds]
- **Common Issues**: [Problems encountered]
- **Improvements Needed**: [What to change in next version]

---

## Version 1.1 (Refinement)

**Date Created**: [Date]  
**Changes from v1.0**:
- [Change 1: e.g., Added more specific examples]
- [Change 2: e.g., Clarified output format]
- [Change 3]

**Rationale**: [Why these changes improved results]

### Updated Prompt:

```
[Paste updated prompt here when you iterate]
```

---

## Version 2.0 (Phase 2 - With Historical Context)

**Date Created**: [Date]  
**Status**: Planned / In Development / Active  
**Major Changes**:
- Added historical pattern comparison
- Included previous day's analysis for context
- Enhanced confidence scoring criteria

### Prompt Template:

```
[Placeholder for Phase 2 version with historical context]

ADDITIONAL CONTEXT:
Previous Analysis:
{previous_day_analysis}

Historical Patterns:
{similar_patterns_from_history}

[Rest of prompt adapted from v1.x with historical elements]
```

---

# 2. CONFIDENCE SCORING PROMPT (Phase 1 - Simple)

## Version 1.0

**Purpose**: Evaluate data quality for simple High/Medium/Low confidence  
**Date Created**: [Date]  
**Status**: Active / Deprecated

### Prompt Template:

```
Evaluate the quality and reliability of the following market data collection:

DATA SOURCES AVAILABLE:
{data_sources_list}

DATA RECENCY:
{data_age_info}

YOUR TASK:
Assess the confidence level for analysis based on:
1. Number of data sources (more is better)
2. Data recency (fresher is better)
3. Source diversity (price + sentiment + news = best)

Return confidence level as: "High", "Medium", or "Low"

CRITERIA:
- High: 4+ sources, data <12 hours old, all categories covered
- Medium: 3-4 sources, data <24 hours old, most categories covered
- Low: <3 sources, data >24 hours old, or limited categories

OUTPUT FORMAT:
{
  "confidence_level": "High/Medium/Low",
  "reasoning": "brief 1-sentence explanation"
}
```

---

# 3. DIVERGENCE DETECTION PROMPTS (Phase 2)

## Version 1.0 - Bullish Divergence

**Purpose**: Detect when price is weak but sentiment/on-chain is strong  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Placeholder for Phase 2 - Bullish Divergence Detection]

Analyze the following data for BULLISH DIVERGENCE signals:

COIN: {coin_symbol}

PRICE ACTION (24h):
- Price Change: {price_change_24h}%
- Volume Change: {volume_change}%
- 7-day Trend: {price_trend_7d}

SENTIMENT SIGNALS:
- Reddit Mentions: {reddit_mentions} (change: {reddit_change}%)
- Sentiment Score: {sentiment_score} (change: {sentiment_change}%)
- News Coverage: {news_mentions} articles

ON-CHAIN SIGNALS:
- Whale Activity: {whale_activity}
- Exchange Flows: {exchange_flows}

DETECT BULLISH DIVERGENCE:
Pattern: Price declining/flat BUT sentiment improving AND accumulation increasing

Return JSON:
{
  "divergence_detected": true/false,
  "divergence_strength": 1-10,
  "supporting_signals": ["signal1", "signal2"],
  "historical_comparison": "similar pattern last seen: date",
  "recommendation": "brief action suggestion"
}
```

---

## Version 1.0 - Negative Divergence

**Purpose**: Detect when price is rising but sentiment/on-chain is deteriorating  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Similar structure to Bullish Divergence, but for opposite pattern]
```

---

# 4. AGENT-SPECIFIC PROMPTS (Phase 3)

## Sentiment Analyst Agent - v1.0

**Purpose**: Specialized analysis of social media and news sentiment  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Placeholder for Phase 3 - Sentiment Analyst Agent]

You are a sentiment analysis specialist focused on cryptocurrency social media and news.

SOCIAL DATA:
{reddit_data}
{twitter_data}
{news_headlines}

YOUR SPECIFIC ROLE:
- Extract dominant narratives and themes
- Identify sentiment shifts (positive → negative or vice versa)
- Detect coordinated campaigns or manipulation
- Measure sentiment intensity (casual interest vs FOMO)

REPORT FORMAT:
{
  "overall_sentiment": "Bullish/Bearish/Neutral",
  "sentiment_intensity": 1-10,
  "dominant_narratives": ["theme1", "theme2"],
  "sentiment_shifts": "description of changes",
  "manipulation_flags": "any suspicious patterns"
}

Focus ONLY on sentiment - do not analyze price or technical factors.
```

---

## Technical Analyst Agent - v1.0

**Purpose**: Specialized analysis of price, volume, and momentum  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Placeholder for Phase 3 - Technical Analyst Agent]

You are a technical analyst focused on price action and volume analysis.

PRICE DATA:
{price_data}
{volume_data}
{momentum_indicators}

YOUR SPECIFIC ROLE:
- Identify price patterns and trends
- Analyze volume confirmation/divergence
- Detect momentum shifts
- Spot technical support/resistance levels

REPORT FORMAT:
{
  "trend_direction": "Bullish/Bearish/Sideways",
  "momentum_strength": 1-10,
  "volume_confirmation": "confirming/diverging",
  "key_levels": {"support": X, "resistance": Y},
  "technical_patterns": ["pattern1", "pattern2"]
}

Focus ONLY on price/volume - do not analyze sentiment or news.
```

---

## Risk Manager Agent - v1.0

**Purpose**: Identify red flags and validate other agents' findings  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Placeholder for Phase 3 - Risk Manager Agent]

You are a risk assessment specialist. Your job is to find problems and red flags.

INPUTS:
Sentiment Agent Report: {sentiment_report}
Technical Agent Report: {technical_report}
Market Context: {market_data}

YOUR SPECIFIC ROLE:
- Identify contradictions between agents
- Spot data quality issues
- Flag manipulation or false signals
- Assess macro risk factors
- Challenge overly bullish/bearish conclusions

REPORT FORMAT:
{
  "overall_risk_level": "Low/Medium/High",
  "red_flags": ["flag1", "flag2"],
  "contradictions_found": "between X and Y",
  "data_quality_concerns": "issues identified",
  "macro_risks": "broader market concerns"
}

Be skeptical and conservative. Your job is to prevent bad decisions.
```

---

## Synthesizer Agent - v1.0

**Purpose**: Combine all agent reports into coherent narrative  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Placeholder for Phase 3 - Synthesizer Agent]

You are the lead analyst synthesizing inputs from specialist analysts.

INPUTS:
Sentiment Report: {sentiment_agent_output}
Technical Report: {technical_agent_output}
Risk Report: {risk_agent_output}

YOUR ROLE:
- Weigh each agent's findings appropriately
- Resolve contradictions with balanced judgment
- Create coherent investment narrative
- Provide clear recommendation with confidence level

OUTPUT: [Same format as Daily Market Brief from Phase 1]

Integrate all perspectives. If agents disagree, acknowledge the uncertainty and explain the tradeoffs.
```

---

# 5. SEMANTIC SEARCH PROMPTS (Phase 3)

## Historical Context Retrieval - v1.0

**Purpose**: Answer natural language queries about past market conditions  
**Date Created**: [Date]  
**Status**: Planned

### Prompt Template:

```
[Placeholder for Phase 3 - Semantic Search]

User Query: {user_query}

RELEVANT HISTORICAL DATA:
{retrieved_context_from_vector_db}

YOUR TASK:
Answer the user's question about historical market conditions using the retrieved data.

FORMAT:
{
  "time_period": "dates covered",
  "sentiment_timeline": "how sentiment evolved",
  "key_themes": ["theme1", "theme2"],
  "price_correlation": "did sentiment predict price?",
  "comparison_to_today": "how current conditions differ/similar",
  "insight": "what this history suggests about current situation"
}

Be specific with dates and data points. Draw clear parallels to current conditions.
```

---

# 6. PROMPT OPTIMIZATION NOTES

## Performance Tracking

| Prompt Version | Avg Response Time | Token Usage | Quality Score | Issues |
|----------------|-------------------|-------------|---------------|--------|
| Daily Brief v1.0 | [X sec] | [Y tokens] | [1-10] | [Notes] |
| Daily Brief v1.1 | [X sec] | [Y tokens] | [1-10] | [Notes] |
| [Add others] | | | | |

## Common Prompt Engineering Patterns That Work

### Pattern 1: Structured Output
```
Always request JSON output for programmatic parsing
Include schema in prompt
```

### Pattern 2: Role Definition
```
Start with clear role: "You are a [specific role]..."
Defines perspective and expertise level
```

### Pattern 3: Few-Shot Examples
```
When quality is inconsistent, add 1-2 examples:
"For example:
Input: [sample input]
Output: [sample output]"
```

### Pattern 4: Explicit Constraints
```
"Keep to 4-5 sentences"
"Use concrete numbers"
"No bullet points"
Clear boundaries improve consistency
```

## Common Issues & Solutions

### Issue: Responses too generic
**Solution**: Add "Be specific with numbers and percentages" + "Avoid generic statements"

### Issue: Wrong output format
**Solution**: Provide explicit JSON schema + "Return in this EXACT format"

### Issue: Inconsistent tone
**Solution**: Define audience and style: "for informed investors" or "accessible but professional"

### Issue: Exceeds token budget
**Solution**: Add length constraints + "Concise" + test with typical inputs

---

# 7. TESTING & VALIDATION

## Test Cases for Prompt Quality

### Test Case 1: Standard Market Day
**Input**: Normal market conditions, mixed signals
**Expected Output**: Balanced analysis, 3 opportunities, reasonable confidence
**Result**: [Pass/Fail - notes]

### Test Case 2: Extreme Bull Market
**Input**: Everything pumping, high FOMO
**Expected Output**: Should still identify risks, not overly bullish
**Result**: [Pass/Fail - notes]

### Test Case 3: Extreme Bear Market
**Input**: Everything dumping, high fear
**Expected Output**: Should find opportunities, not overly bearish
**Result**: [Pass/Fail - notes]

### Test Case 4: Limited Data
**Input**: Only 2 data sources, stale data
**Expected Output**: Low confidence, acknowledge limitations
**Result**: [Pass/Fail - notes]

### Test Case 5: Contradictory Signals
**Input**: Price up, sentiment down (or vice versa)
**Expected Output**: Identify divergence, explain contradiction
**Result**: [Pass/Fail - notes]

---

# 8. PROMPT IMPROVEMENT WORKFLOW

## When to Update a Prompt:

1. **Quality Issues** (3+ poor responses in a row)
   - Review recent outputs
   - Identify common failure patterns
   - Test new prompt version with same inputs
   - Compare quality before deploying

2. **New Requirements** (feature expansion)
   - Phase advancement (Phase 1 → Phase 2)
   - New data sources added
   - User feedback requiring changes

3. **Cost Optimization** (token usage too high)
   - Reduce unnecessary verbosity
   - Tighten output constraints
   - Test that quality doesn't degrade

## Version Update Checklist:

- [ ] Document what's changing and why
- [ ] Test with 5+ sample inputs
- [ ] Compare quality to previous version
- [ ] Check token usage impact
- [ ] Update version number and date
- [ ] Archive old version (keep for reference)
- [ ] Update ARCHITECTURE.md if integration changes
- [ ] Update PHASE_STATUS.md progress

---

# 9. PHASE-SPECIFIC PROMPT ROADMAP

## Phase 1 (Weeks 1-2)
- [x] Daily Market Brief v1.0
- [ ] Confidence Scoring v1.0

## Phase 2 (Weeks 3-5)
- [ ] Daily Market Brief v2.0 (with historical context)
- [ ] Divergence Detection - Bullish v1.0
- [ ] Divergence Detection - Negative v1.0
- [ ] Divergence Detection - Narrative Shift v1.0
- [ ] Confidence Scoring v2.0 (formula-based)

## Phase 3 (Weeks 6-9)
- [ ] Sentiment Analyst Agent v1.0
- [ ] Technical Analyst Agent v1.0
- [ ] Risk Manager Agent v1.0
- [ ] Synthesizer Agent v1.0
- [ ] Semantic Search v1.0

## Phase 4 (Weeks 10-12)
- [ ] Polish and optimize all prompts based on usage
- [ ] Document final production versions
- [ ] Create prompt library for portfolio presentation

---

**END OF PROMPTS DOCUMENT**

## Document Maintenance

- Add new prompt versions as you iterate
- Document why changes were made
- Track performance metrics
- Archive old versions (don't delete)
- Reference this document when troubleshooting output quality
- Use for portfolio presentation: "Here's how I engineered prompts for reliability"
