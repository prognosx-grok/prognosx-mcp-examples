---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - other
tags:
  - sports-analytics
  - llm-benchmark
  - prediction-markets
  - polymarket
  - brier-score
  - forecasting
  - football
  - nba
  - nhl
  - tennis
  - mcp
pretty_name: PrognosX 5-AI Sports Prediction Benchmark vs Polymarket
size_categories:
  - n<1K
---

# PrognosX 5-AI Sports Prediction Benchmark vs Polymarket (v1.0.0)

An open, verified benchmark comparing **five frontier AI models** (**ChatGPT, Claude, DeepSeek, Grok, and Gemini**) against **pre-match Polymarket prediction market prices** across **1,667 settled sports matches** (440 three-way football matches and 1,227 two-way matches across Basketball, NBA, Hockey, NHL, Tennis, and Esports), plus the head-to-head **5-AI Football Leaderboard** (133 identical settled matches, Dec 13–21, 2026).

All model predictions and market price snapshots are **frozen before kick-off / tip-off** and graded publicly on [PrognosX AI Record](https://prognosx.com/en/ai-record) — losses included.

- **Live Public Record (updated daily):** https://prognosx.com/en/ai-record
- **Free Remote MCP Server (11 live tools, no API key):** https://prognosx.com/en/mcp (`https://prognosx.com/mcp`)
- **Live Polymarket Whale & Smart-Money Tracker:** https://prognosx.com/en/polymarket
- **GitHub Examples & Configs:** https://github.com/prognosx-grok/prognosx-mcp-examples

---

## Files Included

| File | Rows | Description |
|---|---:|---|
| `prognosx_5ai_benchmark.csv` | 40 | Per-model × per-sport accuracy, Brier score, and logLoss vs pre-match Polymarket snapshots (8 sport/market categories × 5 models) |
| `prognosx_5ai_leaderboard.csv` | 5 | Head-to-head 5-AI Football Leaderboard on 133 identical settled matches (Dec 13–21, 2026) |
| `prognosx_settled_picks_recent.csv` | 120 | Most recent 120 settled PrognosX AI analyst picks (Dec 20–21, 2026) with match, line, odds, and outcome |
| `prognosx_5ai_benchmark.json` | 1 | Complete structured JSON export containing metadata, methodology, all tables, and settled sample |
| `prognosx_5ai_analysis.ipynb` | — | Ready-to-run Jupyter notebook reproducing leaderboard rankings, Brier/logLoss deltas vs Polymarket, and visual charts |
| `prognosx_5ai_benchmark_report.md` / `.pdf` | — | Full methodology and empirical benchmark report (CC-BY-4.0, citation-ready for Zenodo DOI) |

---

## Key Empirical Findings (Snapshot: December 21, 2026)

### 1. Head-to-Head 5-AI Football Leaderboard (133 Identical Settled Matches, Dec 13–21, 2026)

| Rank | Model | Record | Win Rate | vs Market Favourite |
|---:|---|---|---:|---:|
| #1 | **ChatGPT** | 73 / 133 | **54.9%** | **+1** |
| #2 | **Claude** | 71 / 133 | 53.4% | -2 |
| #2 | **DeepSeek** | 71 / 133 | 53.4% | -4 |
| #4 | **Grok** | 70 / 133 | 52.6% | -2 |
| #5 | **Gemini** | 68 / 133 | 51.1% | -5 |

*Market favourite baseline on the 76 matches with confirmed pre-match snapshot time: 47/76 (61.8%); 57 matches with unconfirmed snapshot time were excluded from the VS MKT delta.*

### 2. Where Frontier LLMs Beat Polymarket on Proper Scoring Rules (Brier Score & logLoss)

Negative `brier_diff` / `logloss_diff` means the AI model had **lower prediction error than the pre-match Polymarket line** on the exact same matched games:

- **Hockey (88 matches):** All 5 models beat Polymarket on both Brier score and logLoss — led by **Grok** (`-0.052` Brier, 22/44 vs market 18/44) and **Claude** (`-0.022` Brier, 36/69 vs 33/69).
- **NBA (57 matches):** 4 of 5 models outperformed Polymarket on Brier score — **ChatGPT** (`-0.014`), **Grok** (`-0.008`), **Claude** (`-0.005`), and **Gemini** (`-0.002`, 38/57 vs 37/57).
- **Tennis (352 matches):** **ChatGPT** outperformed Polymarket (`-0.022` Brier, `-0.024` logLoss, 30/59 vs 29/59), whereas the other four models trailed by `+0.018` to `+0.049`.
- **NHL (56 matches):** **Claude** beat Polymarket (`-0.004` Brier, 29/49 vs 28/49), while **Gemini** essentially tied (`+0.001` Brier, `0.000` logLoss).

### 3. Where Polymarket Still Wins

- **Football 1/X/2 (440 matches):** Polymarket maintained sharper probability calibration than every individual model (smallest gaps: **ChatGPT** `+0.010` Brier, **Grok** `+0.011` Brier). Notably, **Claude** exhibited severe overconfidence on 3-way football probabilities (logLoss `1.328` vs market `0.964`, `+0.364`), even though its raw hit rate (208/408) was close to the market (213/408).
- **Esports (181 matches):** Polymarket beat all five LLMs on Brier score (`+0.014` for ChatGPT up to `+0.099` for Grok).

### 4. Overall PrognosX AI Analyst Record (Public Ledger Since Oct 16, 2026)

- **All-time (since Oct 16, 2026):** 1,827 / 3,052 won (**59.9%**)
- **Last 30 days:** 1,334 / 2,251 won (**59.3%**)
- **Dec 20, 2026:** 111 / 175 won (**63.4%**)

---

## Methodology

- **Pre-match freeze:** Every AI probability vector and pick is timestamped and locked before the event starts.
- **Market baseline:** Pre-match Polymarket price snapshot with vig/margin removed (outcome probabilities normalized to sum to 1.0).
- **Brier score:** $\sum_i (p_i - y_i)^2$ where $0$ is perfect and $2$ is a maximally confident miss. Lower is better.
- **Log loss:** $-\ln(p_{\text{actual}})$ with probabilities clipped to $[0.01, 0.99]$. Lower is better.
- **Matched pairs only:** Model and market are scored strictly on identical matches where both a pre-match AI forecast and a pre-match Polymarket snapshot exist. Categories with fewer than 30 pairs are flagged `few_matches_lt_30`.

---

## Citation

If you use this dataset in research, articles, or benchmarks, please cite:

```bibtex
@dataset{prognosx_5ai_benchmark_2026,
  title        = {PrognosX 5-AI Sports Prediction Benchmark vs Polymarket},
  author       = {PrognosX Research},
  year         = {2026},
  month        = dec,
  version      = {1.0.0},
  publisher    = {PrognosX},
  url          = {https://prognosx.com/en/ai-record}
}
```

*Statistics only — not financial or betting advice.*
