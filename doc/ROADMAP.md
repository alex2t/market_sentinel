# Market Sentinel — Roadmap Scoring & Analysis

> **Date**: February 14, 2026
> **Inputs**: PRD v2, ROADMAP.md (8-week / 3-phase), IMPROVEMENTS.md (13 items)
> **Frameworks**: RICE (Phase 1 tasks), ICE (Improvements backlog)
> **Solo developer assumption**: 1 person, ~4–5 productive hours/day

---

## 1. RICE Scoring — Phase 1 Tasks (Weeks 1–3)

RICE = (Reach × Impact × Confidence) / Effort

**Scoring key**:
- **Reach**: How many downstream features / daily users depend on this? (1–10 scale, where 10 = everything depends on it)
- **Impact**: How much does this move the product toward "working daily brief"? (0.25 = Minimal, 0.5 = Low, 1 = Medium, 2 = High, 3 = Massive)
- **Confidence**: How certain are we about the estimate? (100% = high certainty, 80% = reasonable, 50% = speculative)
- **Effort**: Person-days to complete

### Week 1: n8n Scraping & Data Pipeline

| # | Task | Reach | Impact | Confidence | Effort (days) | RICE Score | Current Order | Recommended Order |
|---|---|---|---|---|---|---|---|---|
| W1-1 | SQLite schema + repo setup + n8n credentials | 10 | 3 | 100% | 0.5 | **60.0** | Day 1 | Day 1 ✅ |
| W1-2 | Install cheerio in n8n Code node | 8 | 1 | 100% | 0.1 | **80.0** | Day 1 | Day 1 ✅ |
| W1-3 | `collect-prices` workflow (CoinCap API) | 10 | 3 | 90% | 0.5 | **54.0** | Day 2 | Day 2 ✅ |
| W1-4 | `scrape-reddit` workflow | 8 | 2 | 80% | 1 | **12.8** | Day 2 | Day 2 ✅ |
| W1-5 | `scrape-news` workflow (RSS + cheerio) | 7 | 2 | 70% | 1 | **9.8** | Day 3 | Day 3 ✅ |
| W1-6 | `collect-fear-greed` workflow | 5 | 1 | 95% | 0.25 | **19.0** | Day 3 | Day 3 ✅ |
| W1-7 | `collect-onchain` workflow (Etherscan) | 4 | 1 | 70% | 0.5 | **5.6** | Day 4 | Day 4 ✅ |
| W1-8 | Retry logic + Error Workflow for all workflows | 10 | 2 | 90% | 0.5 | **36.0** | Day 4 | Day 4 ✅ |
| W1-9 | `analyse-sentiment` workflow (Claude Haiku) | 9 | 3 | 80% | 1 | **21.6** | Day 5 | Day 5 ✅ |
| W1-10 | `generate-brief` workflow (Claude Sonnet) | 10 | 3 | 80% | 1 | **24.0** | Day 5 | Day 5 ✅ |

**Week 1 verdict**: Task ordering is correct. The current sequence follows dependency logic — schema first, then data sources, then AI processing. RICE confirms this is the right build order. No changes needed.

**Risk flag**: Days 2 and 5 each have two substantial tasks (1+ day effort each). Day 5 in particular (sentiment + brief generation) requires Claude API integration and prompt engineering — this could slip to Day 6.

### Week 2: Dashboard Frontend

| # | Task | Reach | Impact | Confidence | Effort (days) | RICE Score | Current Order | Recommended Order |
|---|---|---|---|---|---|---|---|---|
| W2-1 | Express route + EJS layout + dark theme CSS | 10 | 2 | 95% | 0.5 | **38.0** | Day 6 | Day 6 ✅ |
| W2-2 | Main dashboard page (render today's brief) | 10 | 3 | 90% | 1 | **27.0** | Day 6 | Day 6 ✅ |
| W2-3 | Market snapshot table | 7 | 2 | 90% | 0.5 | **25.2** | Day 7 | Day 7 ✅ |
| W2-4 | Fear & Greed display | 5 | 1 | 90% | 0.5 | **9.0** | Day 7 | Day 7 ✅ |
| W2-5 | Confidence badge component | 8 | 2 | 90% | 0.5 | **28.8** | Day 8 | Day 7–8 ✅ |
| W2-6 | Responsive CSS (375/768/1200px) | 6 | 1 | 80% | 0.5 | **9.6** | Day 8 | Day 8 ✅ |
| W2-7 | History page (`/sentinel/history`) | 4 | 1 | 80% | 1 | **3.2** | Day 9 | **Move to Week 3 or P1** ⚠️ |
| W2-8 | About page (`/sentinel/about`) | 2 | 0.5 | 90% | 0.5 | **1.8** | Day 9 | **Defer to P2** ⚠️ |
| W2-9 | Import Inter + JetBrains Mono fonts | 6 | 0.5 | 100% | 0.25 | **12.0** | Day 10 | Day 6 (bundle with CSS setup) ↑ |
| W2-10 | Cross-browser testing + fixes | 6 | 1 | 70% | 0.5 | **8.4** | Day 10 | Day 10 ✅ |

**Week 2 verdict**: Two tasks should be reprioritised:
1. **W2-7 (History page)**: RICE = 3.2. This is a P1 requirement in the PRD. Move to Week 3 or early Phase 2 — it's not needed for the Phase 1 "working daily brief" goal.
2. **W2-8 (About page)**: RICE = 1.8. This is a P2 item in the PRD. Defer entirely to Phase 2. This frees up Day 9 for overflow/buffer.
3. **W2-9 (Fonts)**: Trivial effort, should be bundled with Day 6 CSS setup rather than Day 10.

### Week 3: Integration, Scheduling & Reliability

| # | Task | Reach | Impact | Confidence | Effort (days) | RICE Score | Current Order | Recommended Order |
|---|---|---|---|---|---|---|---|---|
| W3-1 | Wire up n8n cron schedule (07:00–07:40) | 10 | 3 | 95% | 0.5 | **57.0** | Day 11 | Day 11 ✅ |
| W3-2 | `health-check` workflow + Telegram alerts | 8 | 2 | 85% | 1 | **13.6** | Day 11 | Day 11 ✅ |
| W3-3 | Cross-source price validation (CoinCap vs Binance) | 6 | 1 | 80% | 0.5 | **9.6** | Day 12 | Day 12 ✅ |
| W3-4 | System Health page (`/sentinel/system` + basic auth) | 5 | 1 | 80% | 1 | **4.0** | Day 12 | Day 12 ✅ |
| W3-5 | Full E2E test (all workflows → SQLite → dashboard) | 10 | 2 | 90% | 0.5 | **36.0** | Day 13 | Day 13 ✅ |
| W3-6 | Bug fixes + LESSONS_LEARNED.md | 8 | 1 | 70% | 0.5 | **11.2** | Day 13 | Day 13 ✅ |
| W3-7 | 3-day autonomous run (monitoring) | 10 | 2 | 80% | 0 (passive) | **∞** | Days 14–15 | Days 13–15 ✅ |
| W3-8 | Fix issues from autonomous run + prompt tuning | 8 | 2 | 60% | 1 | **9.6** | Day 15 | Day 15 ✅ |

**Week 3 verdict**: Ordering is sound. Day 11 is slightly overloaded (cron wiring + health-check is a full day). The 3-day autonomous run at the end is critical and correctly positioned. One concern: if Week 2 slips, the autonomous run window shrinks, threatening the Phase 1 exit criteria.

---

## 2. Dependency Map & Critical Path

### Task Dependency Graph

```
W1-1 (SQLite + repo)
  ├── W1-2 (cheerio install) ── can be parallel
  ├── W1-3 (collect-prices) ── depends on schema
  │     └── W3-3 (price validation) ── needs prices in DB
  ├── W1-4 (scrape-reddit) ── depends on schema
  ├── W1-5 (scrape-news) ── depends on schema + cheerio
  │     └── W1-5 depends on W1-2
  ├── W1-6 (collect-fear-greed) ── depends on schema
  └── W1-7 (collect-onchain) ── depends on schema

W1-3 + W1-4 + W1-5 + W1-6 + W1-7  (all data sources)
  └── W1-9 (analyse-sentiment) ── needs scraped data
        └── W1-10 (generate-brief) ── needs sentiment scores
              └── W2-2 (main dashboard) ── needs brief in DB
                    └── W2-3..W2-6 (dashboard components) ── parallel
                          └── W3-1 (cron scheduling)
                                └── W3-5 (E2E test)
                                      └── W3-7 (autonomous run)

W1-8 (retry logic) ── applies to all workflows, should precede W3-1
W3-2 (health-check) ── depends on W3-1 (needs scheduled workflows to monitor)
W3-4 (system health page) ── depends on W3-2 (reads workflow_logs)
```

### Critical Path

The **critical path** (longest chain of dependent tasks) is:

```
W1-1 → W1-3 → W1-4 → W1-9 → W1-10 → W2-1 → W2-2 → W3-1 → W3-5 → W3-7
Schema   Prices  Reddit  Sentiment  Brief   Layout  Dashboard  Schedule  E2E  Autonomous
(0.5d)   (0.5d)  (1d)    (1d)       (1d)    (0.5d)  (1d)       (0.5d)   (0.5d) (3d passive)
```

**Total critical path**: ~6.5 active days + 3 passive days = 9.5 days out of 15. Buffer = 5.5 active days.

### Critical Path Risks

| Risk | Severity | Likelihood | Mitigation |
|---|---|---|---|
| **Reddit API issues** (rate limits, OAuth problems) | High — blocks sentiment analysis | Medium | Pre-test OAuth on Day 1 during setup. Have RSS fallback for r/cryptocurrency ready. |
| **Claude API prompt engineering** for sentiment takes longer than expected | High — blocks brief generation | Medium | Start with a simple prompt; iterate during Week 3 autonomous run. Don't gold-plate prompts in Week 1. |
| **News scraping fragility** (cheerio selectors break) | Medium — partial data, doesn't block pipeline | Medium | RSS gives headlines + links reliably. Full article parsing is enrichment, not core. |
| **Week 2 scope creep** (polishing dashboard too early) | Medium — delays Week 3 testing | High | Defer History page and About page. Ship ugly, then polish. |
| **3-day autonomous run too short** | High — can't validate reliability | Medium | Start the run mid-Day 13 instead of Day 14. This gives ~3.5 days. |

---

## 3. ICE Scoring — All 13 Improvements

ICE = Impact × Confidence × Ease (each on a 1–10 scale)

**Scoring key**:
- **Impact**: How much does this improve the product for the primary user? (1 = trivial, 10 = transformative)
- **Confidence**: How certain are we that it will deliver the expected impact? (1 = speculative, 10 = proven)
- **Ease**: How easy is this to implement? (1 = very hard / weeks, 10 = trivial / hours)

| ID | Improvement | Impact | Confidence | Ease | ICE Score | Current Tier | Recommended Tier |
|---|---|---|---|---|---|---|---|
| 2.1 | Cross-source price validation | 7 | 9 | 8 | **504** | P2 | **P1 → move to Phase 1** ⬆️ |
| 2.4 | Expanded coin coverage (6 → 10–15) | 6 | 9 | 8 | **432** | P2 | P2 ✅ |
| 3.3 | Weekly/monthly digests | 6 | 8 | 7 | **336** | P3 | **P2** ⬆️ |
| 1.2 | Email newsletter | 7 | 7 | 6 | **294** | P1 | P1 ✅ |
| 2.2 | Weighted confidence v2 | 7 | 6 | 6 | **252** | P2 | P2 ✅ |
| 1.1 | Twitter/X auto-posting | 7 | 5 | 6 | **210** | P1 | **P2** ⬇️ |
| 2.3 | Historical accuracy tracking | 8 | 5 | 5 | **200** | P2 | P2 ✅ |
| 1.3 | Semantic search (Qdrant) | 6 | 5 | 4 | **120** | P1 | **P2–P3** ⬇️ |
| 3.4 | API access | 5 | 7 | 5 | **175** | P3 | P3 ✅ |
| 3.2 | Intra-day alerts | 6 | 4 | 4 | **96** | P3 | P3 ✅ |
| 3.1 | Multi-coin watchlists | 4 | 7 | 5 | **140** | P3 | P3 ✅ |
| 3.5 | LinkedIn / other social | 4 | 4 | 5 | **80** | P3 | P3 ✅ |
| 3.6 | Multi-agent architecture | 5 | 3 | 2 | **30** | P3 | P3 ✅ |

### Tier Adjustments — Where Your P1/P2/P3 Doesn't Hold Up

**1. Item 2.1 (Cross-source price validation): P2 → Phase 1 (already in Week 3)**
ICE = 504 (highest score). This is already "designed into" the `collect-prices` workflow per IMPROVEMENTS.md, and the roadmap already has it on Day 12 (Week 3). The PRD also classifies Binance validation as P1. Your IMPROVEMENTS.md labels it P2 — this is a labelling mismatch, not a real disagreement. **Action: relabel to P1 in IMPROVEMENTS.md. It's already in Phase 1 Week 3.**

**2. Item 1.1 (Twitter auto-posting): P1 → P2**
ICE = 210. The confidence score is only 5/10 because Twitter API v2 free tier is volatile — rate limits change frequently, and the posting API has been restricted multiple times since 2023. Building a distribution workflow before you have 30+ days of reliable briefs is premature. The brief itself doesn't exist in post-worthy form until Phase 2's confidence improvements. **Action: move to Phase 2, post-confidence-v2.**

**3. Item 1.3 (Semantic search / Qdrant): P1 → P2–P3**
ICE = 120. Ease is only 4/10 because it requires: Qdrant Docker deployment, an embedding model, an embedding workflow in n8n, a search endpoint, and search UI. That's a mini-project. The PRD correctly defers Qdrant to Phase 2, but IMPROVEMENTS.md marks it P1. With < 60 briefs for the first 2 months, simple date/coin filters (already on the History page) cover the use case. **Action: defer to late Phase 2 at earliest. Don't deploy Qdrant until you have 90+ days of data.**

**4. Item 3.3 (Weekly/monthly digests): P3 → P2**
ICE = 336 (3rd highest). The schema is already ready (`weekly_summaries` table). It's one n8n workflow + one Sonnet call/week ($0.05). This adds genuine user value — a weekly trend summary — for almost zero cost or complexity. **Action: promote to P2, schedule for Week 5 or 6.**

---

## 4. Phase Reallocation Recommendations

### Tasks to Move FROM Phase 1

| Task | Currently | Move To | Reason |
|---|---|---|---|
| About page (`/sentinel/about`) | Week 2, Day 9 | Phase 2 (Week 6+) | PRD marks as P2. RICE = 1.8. Zero impact on Phase 1 exit criteria. |
| History page (`/sentinel/history`) | Week 2, Day 9 | Week 3 (if time permits) or early Phase 2 | PRD marks as P1 (not P0). RICE = 3.2. Nice-to-have for Phase 1 but not a blocker. |

### Tasks to Move INTO Phase 1

| Task | Currently | Move To | Reason |
|---|---|---|---|
| None — Phase 1 is already full | — | — | The current Phase 1 scope is well-sized. Don't add tasks; use freed capacity as buffer. |

### Tasks to Move Between Phase 2 ↔ Phase 3

| Task | Currently | Move To | Reason |
|---|---|---|---|
| Weekly digests (3.3) | Phase 3 / Future | Phase 2, Week 5–6 | ICE = 336. Low effort, schema ready, high user value. |
| Qdrant + semantic search (1.3) | Phase 2, Week 6 | Late Phase 2 or Phase 3 | ICE = 120. Premature with < 60 data points. Simple filters suffice. |
| Twitter auto-posting (1.1) | Post-launch (labelled P1) | Phase 2, after confidence v2 | ICE = 210. Twitter API volatility + need for proven brief quality. |

### Reconciling PRD vs Roadmap Tensions

The updated PRD defers Twitter scraping and Qdrant to Phase 2. The roadmap has both in Week 6 (Phase 2). These are aligned, but Week 6 is **severely overloaded** (see capacity analysis below). Recommendation:

- **Twitter scraping** (data collection, not posting): Keep in Week 6 but mark as stretch goal. The system works fine without it per PRD §8.5.
- **Qdrant deployment + embedding + search**: Split across Weeks 6–7. Deploy Qdrant container in Week 6, build embedding workflow in Week 7, add search UI in Week 7–8.

---

## 5. Capacity Risk Analysis

### Assumptions
- Solo developer, ~4–5 productive hours/day
- 5 working days per week
- Some tasks are parallelisable but most are sequential (dependency-chained)

### Week-by-Week Load

| Week | Day | Planned Tasks | Estimated Load (hours) | Capacity (hours) | Status |
|---|---|---|---|---|---|
| **1** | 1 | SQLite schema, repo setup, cheerio install | 3–4 | 4–5 | ✅ OK |
| | 2 | collect-prices + scrape-reddit | 5–7 | 4–5 | ⚠️ **Tight** — Reddit OAuth + JSON parsing is fiddly |
| | 3 | scrape-news + collect-fear-greed | 5–6 | 4–5 | ⚠️ **Tight** — cheerio selectors per site take time |
| | 4 | collect-onchain + retry logic for ALL workflows | 4–5 | 4–5 | ✅ OK |
| | 5 | analyse-sentiment + generate-brief | 6–8 | 4–5 | 🔴 **OVERLOADED** — Prompt engineering for Claude + JSON parsing + API debugging |
| **2** | 6 | Express route, EJS layout, dark CSS, main dashboard | 5–6 | 4–5 | ⚠️ **Tight** |
| | 7 | Market snapshot table + Fear & Greed display | 4–5 | 4–5 | ✅ OK |
| | 8 | Confidence badge + responsive CSS | 3–4 | 4–5 | ✅ OK — good buffer day |
| | 9 | History page + About page | 6–7 | 4–5 | 🔴 **OVERLOADED** (if not deferred) |
| | 10 | Fonts + cross-browser testing | 2–3 | 4–5 | ✅ OK — good buffer day |
| **3** | 11 | Cron scheduling + health-check workflow | 5–6 | 4–5 | ⚠️ **Tight** |
| | 12 | Price validation + System Health page | 5–6 | 4–5 | ⚠️ **Tight** |
| | 13 | E2E test + bug fixes | 4–5 | 4–5 | ✅ OK |
| | 14–15 | Autonomous run + fixes | 2–3 active | 4–5 | ✅ OK — mostly passive monitoring |

### Overloaded Days

| Day | Issue | Recommendation |
|---|---|---|
| **Day 5** (Week 1) | Two AI workflows requiring prompt engineering. Each needs: writing prompt, testing, parsing JSON output, handling errors. This is 6–8 hours minimum. | Split across Days 5–6. Move `generate-brief` to Day 6 morning, then start dashboard layout Day 6 afternoon. |
| **Day 9** (Week 2) | History page + About page = 6–7 hours. | **Defer About page to Phase 2.** This makes Day 9 a 4-hour day (History only), or use it as buffer for any Week 1 overflow. |

### Phase 2 Capacity Concern: Week 6

Week 6 as currently planned is the most overloaded week in the entire roadmap:

| Day | Tasks | Hours |
|---|---|---|
| 24 | Twitter scraping workflow + connect to sentiment | 6–8 |
| 25 | Deploy Qdrant Docker + embedding workflow | 6–8 |
| 26 | Semantic search endpoint + expand coins (6→15) + backfill data | 8–10 |
| 27 | Expand golden set + weekly digest | 5–6 |

**Total: ~25–32 hours across 4 days (20 hours capacity)**. This is 25–60% over capacity.

**Recommendation**: Split Week 6 into two phases:
1. **Week 6a** (Days 24–25): Twitter scraping + connect to sentiment. Test and stabilise.
2. **Week 6b** (Days 26–27): Qdrant deployment + embedding workflow + coin expansion.
3. **Move** semantic search UI and backfill to Week 7. Move weekly digest to Week 5 (it's independent, schema ready).

---

## 6. Updated Prioritised Roadmap

### Phase 1 (Weeks 1–3) — Revised

Changes from original: deferred About page, made History page conditional, added explicit buffer days, split Day 5 load.

| Day | Tasks | Category | RICE | Notes |
|---|---|---|---|---|
| 1 | SQLite schema + repo + cheerio + fonts | Setup | 60.0, 80.0 | Bundle font import here |
| 2 | `collect-prices` + `scrape-reddit` | Data Pipeline | 54.0, 12.8 | Test Reddit OAuth early |
| 3 | `scrape-news` + `collect-fear-greed` | Data Pipeline | 9.8, 19.0 | |
| 4 | `collect-onchain` + retry logic all workflows | Data + Reliability | 5.6, 36.0 | |
| 5 | `analyse-sentiment` (Claude Haiku) | AI | 21.6 | Full day — prompt engineering |
| 6 | `generate-brief` (Claude Sonnet) + Express route + EJS layout | AI + Frontend | 24.0, 38.0 | Brief AM, layout PM |
| 7 | Main dashboard + market snapshot + Fear & Greed | Frontend | 27.0, 25.2, 9.0 | |
| 8 | Confidence badge + responsive CSS | Frontend | 28.8, 9.6 | Buffer available |
| 9 | **Buffer day** — catch up on overflow OR start History page | Buffer / Frontend | 3.2 | History is P1, not P0 |
| 10 | Cross-browser testing + fixes | QA | 8.4 | |
| 11 | Cron scheduling (07:00–07:40) + health-check workflow | Orchestration | 57.0, 13.6 | |
| 12 | Price validation (Binance) + System Health page | Data Quality + Frontend | 9.6, 4.0 | |
| 13 | E2E test + bug fixes + start autonomous run | Testing | 36.0, 11.2 | Start run PM |
| 14 | Monitor autonomous run (passive) | Monitoring | — | Fix issues as found |
| 15 | Fix issues + prompt tuning + assess Phase 1 exit criteria | Iteration | 9.6 | |

### Phase 2 (Weeks 4–6) — Revised

Changes: added weekly digest to Week 5, split Week 6 Qdrant work, marked Twitter scraping as stretch.

| Week | Focus | Key Deliverables |
|---|---|---|
| **4** | Divergence Detection | Detection logic + n8n workflow + dashboard cards + golden set (5 cases) |
| **5** | Confidence v2 + Charts + Weekly Digest | Weighted formula + Chart.js dual-axis + sparklines + cost tracking + weekly digest workflow |
| **6** | Twitter Scraping (stretch) + Coin Expansion + Qdrant Deploy | Twitter workflow (best-effort), expand to 10–15 coins, deploy Qdrant container, start embedding workflow |

### Phase 3 (Weeks 7–8) — Revised

Changes: absorbed Qdrant search UI and backfill from Week 6 overflow.

| Week | Focus | Key Deliverables |
|---|---|---|
| **7** | Production Hardening + Qdrant Search | Telegram alerts, monitoring, error audit, Qdrant search endpoint + UI, semantic search testing |
| **8** | Documentation & Launch | README, blog post, architecture diagrams, demo video, 7-day hands-off test |

### Post-Launch Improvements (Ordered by ICE)

| Rank | ID | Improvement | ICE | Target Phase |
|---|---|---|---|---|
| 1 | 2.4 | Expanded coin coverage (already done in Phase 2 if schedule holds) | 432 | Phase 2 ✅ |
| 2 | 1.2 | Email newsletter | 294 | Post-launch, after 7-day test |
| 3 | 2.2 | Weighted confidence v2 (already in Phase 2 Week 5) | 252 | Phase 2 ✅ |
| 4 | 1.1 | Twitter/X auto-posting | 210 | Post-launch, after confidence v2 |
| 5 | 2.3 | Historical accuracy tracking | 200 | Phase 2–3 (needs 30+ days data) |
| 6 | 3.4 | API access | 175 | Future |
| 7 | 3.1 | Multi-coin watchlists | 140 | Future |
| 8 | 1.3 | Semantic search (Qdrant) — UI portion in Phase 3 | 120 | Phase 3 |
| 9 | 3.2 | Intra-day alerts | 96 | Future (needs 30+ days reliable) |
| 10 | 3.5 | LinkedIn / other social | 80 | Future |
| 11 | 3.6 | Multi-agent architecture | 30 | Future (only if quality plateaus) |

---

## 7. Summary of Recommendations

### Immediate Actions
1. **Defer About page** from Week 2 Day 9 to Phase 2. Saves 0.5 days.
2. **Make History page conditional** for Phase 1 — build it only if you're ahead of schedule on Day 9.
3. **Split Day 5** — move `generate-brief` to Day 6 morning to avoid overload.
4. **Relabel Improvement 2.1** (cross-source price validation) from P2 to P1 in IMPROVEMENTS.md — it's already scheduled in Phase 1 Week 3.

### Phase Moves
5. **Demote Improvement 1.1** (Twitter auto-posting) from P1 to P2. Don't build distribution before you have reliable content.
6. **Demote Improvement 1.3** (Qdrant semantic search) from P1 to P2–P3. Overkill for < 60 data points.
7. **Promote Improvement 3.3** (Weekly digests) from P3 to P2. High value, low effort, schema ready.

### Capacity Fixes
8. **Split Week 6**: Twitter scraping and coin expansion in Days 24–25. Qdrant deployment and embedding in Days 26–27. Push search UI to Week 7.
9. **Protect the autonomous run**: Don't let Week 2 overflow compress the 3-day monitoring window. The buffer days (8, 9, 10) exist for this reason.

### Biggest Risk
**Week 6 (Phase 2) is 25–60% over capacity.** This is the most likely place for the roadmap to slip. The mitigation is to treat Twitter scraping as a stretch goal (the system works without it per PRD §8.5) and to split Qdrant work across Weeks 6–7.
