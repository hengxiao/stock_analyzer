# Stock Analyzer

An AI-agent–driven template for structured, multi-phase public company research. Each analysis is produced by following [AGENT.md](AGENT.md) and stored in a dedicated git branch, keeping `master` clean for the next run.

## How It Works

Invoke the agent with a company name or ticker (e.g., "Analyze SNPS") and it works through four sequential phases:

| Phase | Output |
|---|---|
| 1 — Company Overview | `company_info/overview.md` + one `summary.md` per business segment |
| 2 — News Analysis | 20 articles in `company_news/`, each with `article.md` + `analysis.md`, plus `news_summary.md` |
| 3 — Fiscal Reports | One subdirectory per reporting period in `fiscal_report/`, each with `report.md` + `analysis.md`, plus `trend_report.md` |
| 4 — Final Report | `final_report.md` — bull/bear thesis, key metrics, catalysts, and outlook |

## Directory Structure

```
stock_analyzer/
├── AGENT.md              ← agent prompt & report templates
├── README.md
├── LICENSE               ← GNU AGPL v3
├── company_info/
│   ├── overview.md
│   └── <segment>/
│       └── summary.md
├── company_news/
│   ├── news_summary.md
│   └── <YYYY-MM-DD-slug>/
│       ├── article.md
│       └── analysis.md
├── fiscal_report/
│   ├── trend_report.md
│   └── <FY####-[Q#|Annual]>/
│       ├── report.md
│       └── analysis.md
└── final_report.md
```

## Branch Convention

Each completed analysis lives on its own branch; `master` always holds only the clean template.

```
master              ← template only (AGENT.md + empty scaffold)
2026-02-26-SNPS     ← Synopsys analysis, February 2026
2026-03-15-NVDA     ← (example of a future analysis)
```

To start a new analysis:

```bash
git checkout master
# invoke the agent: "Analyze <TICKER>"
# when complete:
git checkout -b <YYYY-MM-DD-TICKER>
git reset --hard <template-commit>   # resets master back to the template
```

## Completed Analyses

| Branch | Company | Date |
|---|---|---|
| `2026-02-26-SNPS` | Synopsys, Inc. (SNPS) | 2026-02-26 |

## License

GNU Affero General Public License v3.0 — see [LICENSE](LICENSE) for details.
