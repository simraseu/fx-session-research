# FX Session Research

Independent, hypothesis-driven research into intraday structure in the foreign exchange market, with a focus on how the Asian, European and US sessions interact.

Each study starts from a specific, testable hypothesis, defines every rule before it is run, compares results against a null baseline, and reports what was found, including when a hypothesis is rejected.

**Author:** Simon Rasmussen · [X-Profile](https://x.com/SAR_Trading) 

---

## Why this repository exists

Over five years of discretionary FX trading, I have noticed recurring patterns in how the trading sessions interact, such as how price behaves around the Asian range and the Frankfurt and London opens. This repository explores those patterns systematically: each one is formulated as a testable hypothesis and examined against data, to understand when and why it holds.

---

## Studies

| # | Study | Question | Status | Key finding |
|---|-------|----------|--------|-------------|
| 00 | [Defining the Asian Range](00-asia-range-definition/) | When does Asian-session activity begin and end, measured by tick volume and realised volatility? | 🟡 In progress | – |
| 01 | Asian Range Predictive Power | Does the direction of the first London/Frankfurt break of the Asian range predict the daily close? | ⚪ Planned | – |
| 02 | Breakout → 50% Retrace Continuation | After a breakout, does a 50% retrace into the range offer a positive-expectancy continuation entry? | ⚪ Planned | – |
| 03 | Failed Breakout Reversal | After a breakout closes back inside the range, does price tend to reverse to the range midpoint or the opposite extreme? | ⚪ Planned | – |

Status: ⚪ Planned · 🟡 In progress · 🟢 Complete

---

## Research standards

Every study follows the same rules:

1. **Definitions before data.** Session times, breakout criteria, entries, exits and parameters are written down before any results are seen.
2. **A null baseline.** Results are compared against what chance would produce (e.g. a 50% random-walk baseline, randomised ranges or random-direction entries), not judged in isolation.
3. **Statistical honesty.** Sample sizes and 95% confidence intervals are reported alongside every probability or expectancy.
4. **Out-of-sample testing.** Rules are developed on one period and validated once on a held-out period.
5. **Realistic costs.** Trading studies include spread and slippage, using session-appropriate assumptions.
6. **Limitations stated.** Every paper includes known weaknesses in the data or the method.
7. **Null results are results.** A rejected hypothesis is published with the same care as a confirmed one.

---

## Conventions

- **Timezone:** All times are in **UTC** unless stated otherwise. CET/CEST equivalents are given in parentheses where helpful. Note that Europe observes daylight saving time while Japan does not.
- **Instruments:** Major and cross FX pairs, listed in each study.
- **Volume:** Spot FX has no centralised volume, so "volume" means **tick volume** from the TradingView data feed and is treated as a proxy.

---

## Repository structure

```
fx-session-research/
├── README.md                      ← this file: overview and index
├── 00-asia-range-definition/
│   ├── README.md                  ← the paper
│   ├── *.pine                     ← TradingView Pine Script used in the study
│   ├── results/                   ← exported data (CSV)
│   └── figures/                   ← charts used in the paper
├── 01-.../
└── ...
```

Each study's `README.md` follows the same format:
Abstract → Motivation → Hypothesis → Data & Definitions → Method → Results → Robustness → Limitations → Conclusion & Learnings.

---

## Tools

- **TradingView Pine Script v6** for event detection, backtesting and visual validation
- *(Planned)* **Python** for statistical testing on exported data

---

## Disclaimer

This is independent research for educational purposes. Nothing here is investment advice.
