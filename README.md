# Causal Data Science Portfolio

Four projects in causal inference and experimentation, built September - November 2026.
Each one ends in a decision, not just a coefficient, and each README follows the
same four-part structure: **the question → the identifying assumption → the
estimate → the decision it implies.**

| # | Project | Method family | Status |
|---|---------|---------------|--------|
| 1 | [Cookie Cats A/B test](projects/01-ab-test-cookie-cats/) | Randomised experiment, power analysis, frequentist + Bayesian | 🔨 in progress |
| 2 | [Did ChatGPT kill Stack Overflow?](projects/02-did-chatgpt-stackoverflow/) | Difference-in-differences, event study, Callaway–Sant'Anna | 🚧 planned |
| 3 | [Who should get the email?](projects/03-uplift-hillstrom/) | Uplift modelling, causal forests, double ML (EconML) | 🚧 planned |
| 4 | [Card & Krueger, thirty years on](projects/04-card-krueger-replication/) | Replication + synthetic control + sensitivity analysis | 🚧 planned |

Write-ups are published on the accompanying [Quarto site](site/) via GitHub Pages.

## Setup

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```
