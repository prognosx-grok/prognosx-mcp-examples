# Evaluating Five Frontier Large Language Models Against Pre-Match Prediction Markets in Live Sports Forecasting

**Authors:** PrognosX Research  
**Date:** December 21, 2026  
**Version:** 1.0.0  
**License:** CC-BY-4.0  
**Live Public Ledger:** https://prognosx.com/en/ai-record  
**Open Data & MCP Interface:** https://prognosx.com/en/mcp (`https://prognosx.com/mcp`)  
**Code & Dataset Repository:** https://github.com/prognosx-grok/prognosx-mcp-examples  

---

## Abstract

Most commercial AI sports-prediction claims rely on cherry-picked screenshots or retroactive backtests without pre-match timestamps. We present an open, publicly audited benchmark evaluating five frontier large language models — **ChatGPT, Claude, DeepSeek, Grok, and Gemini** — against **Polymarket** pre-match probability snapshots across **1,667 settled sporting events** (440 three-way football matches and 1,227 two-way matches across Basketball, NBA, Hockey, NHL, Tennis, and Esports), supplemented by a 133-match identical-slate **5-AI Football Leaderboard** (December 13–21, 2026). All model probability vectors and picks are frozen before kick-off and graded using proper scoring rules (**Brier score** and **log loss**). Our results reveal strong sport-specific heterogeneity: while Polymarket remains better calibrated than every individual LLM in three-way football (`+0.010` to `+0.066` Brier) and esports (`+0.014` to `+0.099` Brier), frontier LLMs beat Polymarket on proper scoring rules in **Hockey** (all five models, led by Grok at `-0.052` Brier), **NBA** (four of five models, led by ChatGPT at `-0.014` Brier), **Tennis** (ChatGPT at `-0.022` Brier), and **NHL** (Claude at `-0.004` Brier).

---

## 1. Methodology & Audit Rules

1. **Strict Pre-Match Freeze:** Every model generates its outcome probabilities and pick from live pre-match context (lineups, injuries, recent form, and match statistics) before kick-off/tip-off. Predictions are locked in the public ledger and never edited retroactively.
2. **Vig-Removed Market Baseline:** For each match with an active Polymarket contract, a pre-match price snapshot is recorded and normalized so outcome probabilities sum to 1.0.
3. **Matched-Pair Evaluation:** A model and the market are compared strictly on identical matched games where both a frozen AI forecast and a confirmed pre-match market snapshot exist. Slices with fewer than 30 pairs are flagged as small-sample.
4. **Proper Scoring Rules:**
   - **Brier Score:** $\text{Brier} = \sum_{k} (p_k - y_k)^2 \in [0, 2]$ (lower is better).
   - **Log Loss:** $\text{logLoss} = -\ln(\text{clip}(p_{\text{actual}}, 0.01, 0.99))$ (lower is better).
   - **Delta:** $\Delta = \text{Score}_{\text{model}} - \text{Score}_{\text{market}}$. Negative values indicate that the AI model outperformed the prediction market.

---

## 2. Head-to-Head 5-AI Football Leaderboard (133 Identical Matches)

Window: **December 13–21, 2026** (all five models scored on the exact same 133 settled football matches):

| Rank | Model | Correct / Total | Win Rate | vs Market Favourite |
|---:|---|---:|---:|---:|
| #1 | ChatGPT | 73 / 133 | 54.9% | +1 |
| #2 | Claude | 71 / 133 | 53.4% | -2 |
| #2 | DeepSeek | 71 / 133 | 53.4% | -4 |
| #4 | Grok | 70 / 133 | 52.6% | -2 |
| #5 | Gemini | 68 / 133 | 51.1% | -5 |

On the 76 matches with confirmed pre-match market snapshot timestamps, the market favourite won 47/76 (61.8%). Across the broader PrognosX AI analyst public ledger (since October 16, 2026), settled picks stand at **1,827 / 3,052 won (59.9%)** all-time and **1,334 / 2,251 won (59.3%)** over the last 30 days.

---

## 3. Proper Scoring Rule Comparison vs Polymarket (1,667 Matches)

### 3.1 Football (Three-Way 1/X/2 — 440 Matches)

| Model | Pairs | Correct (Model / Mkt) | Brier (Model / Mkt) | Brier Diff | logLoss (Model / Mkt) | logLoss Diff |
|---|---:|---:|---:|---:|---:|---:|
| ChatGPT | 87 | 55 / 56 | 0.497 / 0.487 | +0.010 | 0.856 / 0.839 | +0.017 |
| Grok | 417 | 210 / 225 | 0.574 / 0.563 | +0.011 | 0.963 / 0.947 | +0.017 |
| Gemini | 428 | 206 / 224 | 0.587 / 0.565 | +0.022 | 0.981 / 0.949 | +0.031 |
| DeepSeek | 418 | 202 / 218 | 0.593 / 0.571 | +0.022 | 0.990 / 0.958 | +0.032 |
| Claude | 408 | 208 / 213 | 0.641 / 0.575 | +0.066 | 1.328 / 0.964 | +0.364 |

### 3.2 Selected Two-Way Sports Where LLMs Outperformed Polymarket

| Sport | Model | Pairs | Correct (Model / Mkt) | Brier (Model / Mkt) | Brier Diff | logLoss Diff |
|---|---|---:|---:|---:|---:|---:|
| Hockey (All, 88) | Grok | 44 | 22 / 18 | 0.514 / 0.567 | **-0.052** | **-0.054** |
| Hockey (All, 88) | Claude | 69 | 36 / 33 | 0.514 / 0.536 | **-0.022** | **-0.024** |
| Tennis (352) | ChatGPT | 59 | 30 / 29 | 0.490 / 0.512 | **-0.022** | **-0.024** |
| NBA (57) | ChatGPT | 44 | 28 / 28 | 0.450 / 0.464 | **-0.014** | **-0.015** |
| Hockey (All, 88) | DeepSeek | 62 | 28 / 30 | 0.525 / 0.537 | **-0.013** | **-0.014** |
| NBA (57) | Grok | 44 | 27 / 28 | 0.456 / 0.464 | **-0.008** | **-0.011** |
| NBA (57) | Claude | 44 | 28 / 28 | 0.460 / 0.464 | **-0.005** | **-0.007** |
| NHL (56) | Claude | 49 | 29 / 28 | 0.487 / 0.491 | **-0.004** | **-0.004** |
| NBA (57) | Gemini | 57 | 38 / 37 | 0.448 / 0.450 | **-0.002** | **-0.002** |

---

## 4. Discussion: Why Multi-Model Consensus Beats Single-Model Tipsters

1. **Calibration matters as much as hit rate:** In three-way football, Claude achieved a 51.0% raw hit rate (208/408), nearly identical to Grok (50.4%), yet suffered a `+0.364` logLoss penalty due to overconfident probability tails. Comparing all five models side-by-side immediately exposes single-model overconfidence.
2. **Sport-specific specialization:** No single model dominates every sport. ChatGPT leads in 3-way football calibration, NBA, and Tennis; Grok leads in Hockey; Claude leads in NHL; DeepSeek posted the highest raw hit count in overall Basketball (298/383 vs market 294/383).
3. **Open Verification via MCP:** Researchers and developers can query live Polymarket whale flows, pre-match odds moves, and daily public records programmatically via the free PrognosX remote MCP server at `https://prognosx.com/mcp` (documentation: https://prognosx.com/en/mcp).

---

## 5. Reproducibility & Data Availability

All raw CSV/JSON tables and the accompanying Jupyter notebook are distributed under **CC-BY-4.0** alongside this report and updated continuously at https://prognosx.com/en/ai-record.

*Disclaimer: This benchmark is published for empirical forecasting research and statistics only; it is not financial or betting advice.*
