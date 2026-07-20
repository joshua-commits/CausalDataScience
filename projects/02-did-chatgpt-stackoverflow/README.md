# Project 2 — Did ChatGPT kill Stack Overflow?

**The question.** What was the causal effect of ChatGPT's launch (30 Nov 2022) on Stack Overflow question volume?

**Data.** [Stack Exchange Data Explorer](https://data.stackexchange.com) — weekly question counts per tag, 2021–2024. Raw SQL extracts are committed under `data/`.

**Plan.** Treatment vs control tag selection → raw trends → two-way fixed effects (`linearmodels`) → event-study plot → placebo tests → Callaway–Sant'Anna re-estimation for staggered exposure (ChatGPT, then GPT-4).

*Status: not started.*
