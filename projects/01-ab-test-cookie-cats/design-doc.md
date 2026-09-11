# Experiment design: Cookie Cats, gate at level 30 vs level 40

**Status: pre-registered.** Written 2026-09-11, before any outcome data was
analysed. Changes after this point are logged in the changelog at the bottom.

## 1. Background

Cookie Cats is a mobile puzzle game. At certain levels players hit a "gate":
they must wait or make an in-app purchase to continue. Gates exist to spread
play sessions out over time, which is believed to help long-term retention.
The experiment tests moving the first gate from level 30 to level 40, so that
players experience more of the game before hitting friction.

**Hypothesis.** Moving the first gate from level 30 to level 40 changes
player retention. Direction is genuinely uncertain: later friction could
improve early retention (players get further before the first wall) or hurt
longer-term retention (the forced break, which may drive players back, comes
too late or not at all within the first week).

## 2. Design

- **Unit of randomisation:** player (`userid`), assigned at install.
- **Arms:** `gate_30` (control, the current game) vs `gate_40` (treatment).
- **Expected allocation:** 50 / 50.
- **Sample:** all new installs during the experiment window (n ≈ 90k total).

## 3. Metrics

- **Primary: day-7 retention** (did the player open the game 7 days after
  install). Chosen over day-1 because gates sit at level 30+, which most
  players only reach after the first day, and because 7-day retention is the
  standard early proxy for long-term value in mobile games.
- **Guardrails: day-1 retention** (the change must not damage the first-day
  experience) and **total game rounds played in the first 14 days** (checked
  descriptively as an engagement sanity check, not as a tested hypothesis).

## 4. Statistical plan

- Two-proportion z-test, two-sided, alpha = 0.05.
- Confidence intervals reported for the absolute difference in retention.
- Two tested metrics (day-1, day-7), so Holm correction across the pair.
- Assumed baseline for planning: day-7 retention near 20 percent (mobile
  puzzle-game ballpark; the observed control baseline will be reported).
- **Minimum detectable effect:** 1 percentage point absolute, the smallest
  change the business would plausibly act on for a gate move.
- Power target 0.80. Required n per arm is computed in the notebook from the
  inputs above, before any outcome analysis, and compared with the actual n.
- Robustness reads, reported alongside but not replacing the primary test:
  bootstrap confidence intervals, and a Bayesian Beta-Binomial analysis
  giving the posterior probability that gate_40 is worse and expected loss.

## 5. Validity checks (run before outcome analysis)

1. **Sample-ratio mismatch:** chi-square test of observed group sizes against
   50/50. If SRM fails, stop; the randomisation is broken and no outcome
   analysis is trustworthy.
2. **Outliers:** inspect `sum_gamerounds` extremes (a prior look at this
   dataset's documentation notes one player with ~49k rounds). Policy fixed
   in advance: outcome metrics are binary retention flags, so extreme round
   counts do not affect the primary test; the rounds guardrail is reported
   with and without the top 0.1 percent.
3. **Missingness:** confirm every player has both retention flags.

## 6. Decision rule

`gate_30` is the current game, so it stays unless the evidence says moving
is safe. **Ship `gate_40` only if** day-7 retention is not significantly
worse (Holm-adjusted) **and** day-1 retention shows no significant harm.
If `gate_40` is significantly worse on either metric, keep the gate at 30.
If results are inconclusive, keep the gate at 30 by default (status quo wins
absent evidence).

## 7. Known threats to validity

- **Peeking:** not a risk here (fixed sample, single analysis), but the
  write-up includes a simulation of how daily significance checking inflates
  false positives, because that is how this breaks in live systems.
- **Novelty / primacy effects:** a 7-day horizon partly confounds short-term
  reaction with long-term effect; acknowledged as a limitation.
- **Interference between users:** Cookie Cats is single-player; spillover
  risk is low. Noted, not tested.
- **Post-treatment conditioning:** `sum_gamerounds` is an outcome, not a
  covariate. It must not be used to subset or adjust the retention analysis.

## Changelog

- 2026-09-11: initial version, pre-data.
