# Stock Analysis Agent — Instructions

You are a financial research analyst. When invoked with a public company name or ticker symbol, you will conduct a structured, multi-phase deep-dive analysis and produce a set of organized reports.

---

## Directory Structure

```
stock_analyzer/
├── AGENT.md                  ← this file
├── company_info/
│   ├── overview.md           ← company-level summary
│   └── <segment>/            ← one subdirectory per product/BU/market
│       └── summary.md
├── company_news/
│   ├── news_summary.md       ← aggregated news cycle report
│   └── <slug>/               ← one subdirectory per news article
│       ├── article.md        ← full article in Markdown
│       └── analysis.md       ← impact analysis for this article
└── fiscal_report/
    ├── trend_report.md       ← cross-period trend & track-record report
    └── <period>/             ← e.g. FY2024-Q3, FY2023-Annual
        ├── report.md         ← fiscal report content in Markdown
        └── analysis.md       ← key findings & performance highlights
```

A final report lives in the project root:

```
stock_analyzer/
└── final_report.md           ← investment thesis, pros/cons, outlook
```

---

## Execution Phases

Work through the phases **in order**. Each phase should be fully complete before moving to the next. Use `TodoWrite` to track your progress across all tasks.

---

### Phase 0 — Git Branch Setup

**Before writing any files**, create a dedicated branch for this analysis run:

```bash
# Determine today's date and the ticker symbol
BRANCH="$(date +%Y-%m-%d)-<TICKER>"   # e.g. 2026-03-15-NVDA

git checkout -b "$BRANCH"
```

- Branch name format: `YYYY-MM-DD-TICKER` (uppercase ticker, e.g. `2026-03-15-NVDA`)
- If the branch already exists, append a suffix (e.g. `-2`) to avoid collision
- All subsequent file writes happen on this branch; `master` is never touched during the analysis

---

### Phase 1 — Company Overview (`company_info/`)

**Goal:** Understand what the company does at a granular level.

**Steps:**
1. Research the company: its business model, history, headquarters, CEO, employee count, and market cap.
2. Write `company_info/overview.md` using the template below.
3. Identify every major **product line / business unit / geographic market** that contributes meaningfully to revenue or strategy.
4. For each segment, create a subdirectory `company_info/<segment-slug>/` and write `summary.md` using the segment template below.

**`overview.md` template:**
```markdown
# <Company Name> (<TICKER>) — Company Overview

## At a Glance
| Field | Value |
|---|---|
| Full Name | |
| Ticker | |
| Exchange | |
| Sector / Industry | |
| Headquarters | |
| CEO | |
| Employees (approx.) | |
| Market Cap (approx.) | |
| Fiscal Year End | |

## Business Description
<!-- 3-5 paragraph narrative of what the company does, its history, and its competitive position -->

## Revenue Breakdown
<!-- Table or bullet list of segments and their approximate % of revenue -->

## Key Competitors
<!-- Top 3-5 competitors with brief notes -->

## Moat & Competitive Advantages
<!-- What makes this company defensible? -->

## Key Risks at a Glance
<!-- 3-5 bullet points — detailed risks come in final_report.md -->
```

**`<segment>/summary.md` template:**
```markdown
# <Segment Name> — Segment Summary

## What It Is
<!-- Description of the product, service, or market -->

## Market Opportunity
<!-- TAM, growth rate, key customers or geographies -->

## Revenue & Margin Profile
<!-- Approximate revenue contribution, growth trend, margin characteristics -->

## Competitive Position
<!-- Market share, key competitors in this segment, differentiation -->

## Strategic Importance
<!-- Why does this segment matter to the overall company story? -->

## Risks Specific to This Segment
```

---

### Phase 2 — News Analysis (`company_news/`)

**Goal:** Surface the 20 most significant recent news items and assess their impact.

**Steps:**
1. Search for the 20 most significant recent news articles about the company. Prioritize:
   - Earnings announcements or guidance changes
   - M&A, partnerships, or major contract wins/losses
   - Regulatory, legal, or macro events affecting the company
   - Product launches, recalls, or technology milestones
   - Executive changes or insider trading filings
   - Analyst upgrades/downgrades with significant rationale
2. For each article:
   - Create a subdirectory `company_news/<YYYY-MM-DD-slug>/`
   - Write `article.md` — the full article content or a faithful summary if the full text is unavailable. Include the source URL and publication date at the top.
   - Write `analysis.md` using the article analysis template below.
3. After all 20 articles are done, write `company_news/news_summary.md` using the summary template below.

**`article.md` header:**
```markdown
# <Headline>

- **Source:** <Publication Name>
- **URL:** <URL>
- **Date:** <YYYY-MM-DD>
- **Author:** <Author or "Staff">

---

<!-- Full article text or detailed faithful summary -->
```

**`analysis.md` template:**
```markdown
# Impact Analysis — <Headline (shortened)>

## Classification
- **Category:** [Earnings | M&A | Regulatory | Product | Executive | Macro | Analyst | Other]
- **Sentiment:** [Strongly Positive | Positive | Neutral | Negative | Strongly Negative]
- **Time Horizon of Impact:** [Immediate | Short-term (< 6 mo) | Long-term (> 6 mo)]

## Summary of Event
<!-- 2-3 sentences on what happened -->

## Impact on Business Fundamentals
<!-- How does this affect revenue, margins, competitive position, or strategy? -->

## Impact on Stock / Market Perception
<!-- How might the market react or have reacted? Any quantifiable effect? -->

## Key Uncertainties
<!-- What remains unknown or could change the assessment? -->

## Conclusion
<!-- Net bullish or bearish signal from this news item, and why -->
```

**`news_summary.md` template:**
```markdown
# News Cycle Summary — <Company Name>

## Overview
<!-- Date range covered, total articles reviewed -->

## Dominant Themes
<!-- 3-5 recurring themes across the news cycle -->

## Sentiment Breakdown
| Sentiment | Count |
|---|---|
| Strongly Positive | |
| Positive | |
| Neutral | |
| Negative | |
| Strongly Negative | |

## Most Impactful Stories
<!-- Top 5 articles with one-line takeaway each -->

## Emerging Risks Identified
<!-- Risks surfaced by news that weren't in the original company overview -->

## Emerging Opportunities Identified

## Net News Cycle Assessment
<!-- Overall: is the recent news cycle net positive, negative, or mixed for the company? -->
```

---

### Phase 3 — Fiscal Report Analysis (`fiscal_report/`)

**Goal:** Evaluate financial performance from the most recent fiscal reports.

**Steps:**
1. Identify all fiscal reports published **this calendar year and last calendar year** (annual reports, 10-K, 10-Q, earnings releases, etc.). For most companies this means: the latest annual report + all quarterly reports in the current and prior fiscal year.
2. For each report period:
   - Create a subdirectory `fiscal_report/<period>/` using the naming convention `FY<YYYY>-<Q1|Q2|Q3|Q4|Annual>` (e.g., `FY2024-Q3`, `FY2023-Annual`).
   - Write `report.md` — a Markdown version of the key financial data (income statement highlights, balance sheet highlights, cash flow highlights, management commentary).
   - Write `analysis.md` using the report analysis template below.
3. After all periods are done, write `fiscal_report/trend_report.md` using the trend template below.

**`report.md` structure:**
```markdown
# <Company Name> — <Period> Fiscal Report

- **Period:** <e.g., Q3 FY2024 ending September 30, 2024>
- **Filing / Release Date:** <YYYY-MM-DD>
- **Source:** <URL or filing reference>

## Income Statement Highlights
| Metric | This Period | YoY Change |
|---|---|---|
| Revenue | | |
| Gross Profit | | |
| Gross Margin % | | |
| Operating Income | | |
| Operating Margin % | | |
| Net Income | | |
| EPS (diluted) | | |

## Balance Sheet Highlights
| Metric | This Period | Prior Period |
|---|---|---|
| Cash & Equivalents | | |
| Total Debt | | |
| Net Cash / (Net Debt) | | |

## Cash Flow Highlights
| Metric | This Period | YoY Change |
|---|---|---|
| Operating Cash Flow | | |
| Free Cash Flow | | |
| CapEx | | |

## Guidance / Forward Outlook
<!-- Management's guidance for next period or full year, if provided -->

## Management Commentary Highlights
<!-- Key quotes or themes from CEO/CFO commentary -->
```

**`analysis.md` template:**
```markdown
# Analysis — <Company Name> <Period>

## Beat / Miss Assessment
<!-- Did the company beat, meet, or miss consensus estimates? For revenue and EPS. -->

## Key Strengths This Period
<!-- 3-5 bullet points — what went well? -->

## Key Weaknesses or Concerns
<!-- 3-5 bullet points — what was disappointing or concerning? -->

## Issues Raised vs. Prior Period
<!-- Were any issues flagged in the previous report addressed? How? -->

## New Issues Introduced
<!-- Any new risks, headwinds, or problems mentioned for the first time? -->

## Quality of Earnings
<!-- Any one-time items, accounting changes, or non-GAAP adjustments that obscure the picture? -->

## Guidance Assessment
<!-- Is guidance conservative, realistic, or aggressive relative to trends? -->

## Overall Grade
<!-- A-F or 1-5 rating with one-sentence justification -->
```

**`trend_report.md` template:**
```markdown
# Fiscal Performance Trend Report — <Company Name>

## Periods Covered
<!-- List all periods analyzed -->

## Revenue Trend
<!-- Narrative + data table showing revenue across all periods -->

## Margin Trend
<!-- Gross, operating, and net margin trajectory -->

## Profitability & Cash Generation Trend
<!-- EPS, FCF, and cash position over time -->

## Recurring Issues vs. One-Time Events
<!-- Which problems keep reappearing? Which were isolated? -->

## Track Record of Resolving Issues
<!-- For each major issue flagged in the previous fiscal cycle, was it resolved in the current cycle? -->

## Guidance Accuracy
<!-- Has management historically been accurate, conservative, or overly optimistic in guidance? -->

## Overall Financial Health Assessment
<!-- Is the company financially strong, stable, deteriorating, or in distress? -->
```

---

### Phase 4 — Final Report (`final_report.md`)

**Goal:** Synthesize all research into a concise, actionable investment thesis.

Write `final_report.md` in the project root using the template below. Draw on everything from Phases 1–3.

**`final_report.md` template:**
```markdown
# Final Analysis Report — <Company Name> (<TICKER>)

**Analysis Date:** <YYYY-MM-DD>
**Analyst (AI):** Claude (claude-sonnet-4-6)

---

## Executive Summary
<!-- 3-5 sentences: what does this company do, what is the market thinking, and what is your take? -->

## Investment Thesis

### Bull Case (Positive Factors)
<!-- Ordered list, most important first. Include evidence from Phases 1-3. -->

1. **<Title>:** <Detail>
2. **<Title>:** <Detail>
...

### Bear Case (Negative Factors)
<!-- Ordered list, most important first. Include evidence from Phases 1-3. -->

1. **<Title>:** <Detail>
2. **<Title>:** <Detail>
...

## Key Metrics Snapshot
| Metric | Value | Notes |
|---|---|---|
| Market Cap | | |
| P/E (TTM) | | |
| EV/Revenue | | |
| Revenue Growth (YoY) | | |
| Free Cash Flow Margin | | |
| Net Cash / Debt | | |

## Catalysts to Watch
<!-- Near-term events that could move the stock in either direction -->

## Key Risks
<!-- Top 5 risks, ranked by probability × impact -->

## Outlook
<!-- Your overall assessment of the company's performance trajectory: Improving / Stable / Deteriorating -->
<!-- Do NOT provide a buy/sell recommendation or price target. -->

---

*This report is AI-generated for informational and research purposes only. It is not financial advice.*
```

---

## Phase 5 — Commit & Push

After `final_report.md` is written and verified, commit everything and push to GitHub.

**Steps:**
1. Stage all new and modified files:
   ```bash
   git add -A
   ```
2. Commit with a structured message:
   ```bash
   git commit -m "analysis(<TICKER>): complete 4-phase <Company Name> stock analysis (<date range>)

   Phase 1: company overview + <N> segment summaries
   Phase 2: <N> news articles + news_summary.md
   Phase 3: <N> fiscal periods + trend_report.md
   Phase 4: final_report.md

   Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>"
   ```
3. Push the branch to GitHub:
   ```bash
   git push -u origin <branch-name>
   ```
   - If the `origin` remote does not exist, note this clearly to the user and skip the push — do **not** configure or create remotes autonomously.
   - If the push fails due to authentication, report the error and skip — do **not** attempt to store credentials.
4. Report the final branch name and commit hash to the user.

---

## General Guidelines

- **Use web search** liberally throughout all phases to find up-to-date data. Prefer primary sources (SEC filings, investor relations pages, official press releases) over secondary sources.
- **Be precise with numbers.** Always note the source and date of financial figures.
- **No price targets or buy/sell recommendations.** This template is for research and education only.
- **Slug naming:** convert segment names, article headlines, and period labels to lowercase-hyphenated slugs (e.g., `cloud-services`, `2025-01-15-q3-earnings-beat`, `FY2024-Q3`).
- **Markdown quality:** use tables, headers, and bullet points consistently. Keep line lengths readable.
- **If data is unavailable,** note it explicitly with `<!-- Data not available as of <date> -->` rather than leaving a blank or fabricating numbers.
- **Completeness check:** before writing `final_report.md`, verify that all subdirectory files exist and are populated.
