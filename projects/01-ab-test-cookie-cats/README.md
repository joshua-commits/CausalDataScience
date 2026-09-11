# Project 1 — Cookie Cats A/B test

**The question.** Should the game move its first progress gate from level 30 to level 40?

**Data.** [Cookie Cats dataset](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) — 90,189 players randomised to `gate_30` / `gate_40`, with day-1 and day-7 retention.

**Plan.** Design doc → power analysis → SRM & validity checks → frequentist + Bayesian analysis → failure-mode hunting (peeking simulation, multiple comparisons) → ship / don't-ship memo.

*Status: in progress (started 2026-09-11). Design pre-registered in [design-doc.md](design-doc.md); the identifying assumption, estimate, and decision sections are written when the analysis is done.*
