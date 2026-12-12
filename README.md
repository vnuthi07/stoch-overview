# Stoch (formerly 00Risk)

A quant research and risk platform for retail traders. It gives people without a quant background the validation and risk tools institutions use, so they can test an idea honestly and size risk before they trade it.

Status: private beta, with approved testers behind an access code. Stoch never recommends trades or hands out strategies.

## The idea: honest testing

Most retail backtests fool the person running them. You try fifty variants, keep the best, and the result is mostly noise. Stoch counts every backtest, optimisation and model fit as a trial in an append-only ledger, then corrects for how many times you've looked. When a result is probably noise, it says so.

## What's built

**Research ledger.** Hypotheses are pre-registered and locked with a server timestamp and a SHA hash chain, so edits are tamper-evident; database triggers keep them immutable. Every backtest, optimisation and model run goes through one trial choke point that feeds an append-only, monotonic trial counter. The effective number of trials is estimated by clustering trials on the correlation of their return series.

**Holdout vault.** Sealed out-of-sample date ranges are enforced at the data-access layer, not in the UI or in prompts. It's tested so that even an AI agent told to read sealed data can't.

**Validation engine: 24 checks run as background jobs.**
- Robustness: anchored and rolling walk-forward, purged k-fold with embargo, combinatorial purged cross-validation, a look-ahead leakage test, 1–3x cost and slippage stress, capacity against average daily volume, regime splits, parameter-sensitivity surfaces, crisis windows (2008, 2020, 2022)
- Statistics: probabilistic and deflated Sharpe ratio, probability of backtest overfitting, minimum backtest and track-record length, the Harvey-Liu-Zhu t-stat hurdle, Benjamini-Hochberg FDR, White's Reality Check, Hansen's SPA and Romano-Wolf with stationary bootstrap, block-bootstrap intervals, Monte Carlo trade resampling, permutation tests, a matched random-entry benchmark, ablation, factor attribution, autocorrelation-adjusted Sharpe and power analysis
- Output is a three-gauge scorecard (overfit risk, noise and detectability, data grade) scored with a versioned rubric

**Math verification.** 30 known-answer tests reproduce published values, and property tests confirm that pure noise fails: random strategies average a deflated Sharpe below 0.3 and a probability of overfitting above 0.45.

**Data health.** Pluggable checks for calendar gaps, bad ticks, split jumps, timezone errors, cross-provider mismatches and survivorship, graded A to D. Raw data is never edited; each fix produces a new versioned dataset with a log.

**Risk engine.** Monte Carlo risk of ruin, historical and bootstrap VaR/CVaR, drawdown distributions, fractional Kelly with caps, EWMA volatility targeting, hierarchical risk parity, minimum-CVaR and Ledoit-Wolf shrinkage. Circuit breakers on daily loss, drawdown, position size and leverage, plus a kill switch, are enforced on the server for both paper and live order paths.

**No-code strategy builder.** React Flow graphs compile into explicit rules, or are refused with every unsupported node listed. Fills are at next-bar open with intrabar stop and target triggers.

**Model lab.** 22 objective functions; every optimisation declares its objective up front and runs under a hard trial budget. Classical ML (ridge, lasso, logistic regression, gradient-boosted trees) with purged nested cross-validation and auto-generated model cards.

**LLM agents, analyze-only.** Built on Claude through a provider abstraction. Agents can't place orders, and a provenance verifier checks every number in an answer against real tool outputs and strips anything unmatched. They include a coach that helps users form their own hypothesis, a literature agent that re-fetches every citation from OpenAlex, Crossref or arXiv before storing it, and an adversarial "Skeptic" reviewer.

**Reproducible records.** Each hypothesis has a deterministic record that exports to Markdown, PDF or JSON, and one-click reproduction reruns it to within 1e-9.

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), TypeScript, React Flow, an in-house charting engine; React Native app built and awaiting store submission |
| Backend | Python, FastAPI (about 374 routes), NumPy, SciPy, pandas |
| Data | PostgreSQL (100+ tables) with an append-only migration ledger |
| Jobs | Postgres-backed queue (`SELECT ... FOR UPDATE SKIP LOCKED`) with retries, idempotency keys, heartbeats and crash recovery |
| Integrations | Alpaca, Plaid, Stripe, FRED, Polygon, Finnhub, Alpha Vantage |
| Infrastructure | Vercel and Railway, encrypted off-site backups with a tested restore, GitHub Actions CI |
| Security | httpOnly sessions with CSRF protection, rotating refresh tokens, TOTP 2FA, per-route rate limiting |
| Tests | About 1,950 backend tests, frontend unit tests and an end-to-end suite; CI fails on unexpected skips |

Every statistical method cites its source paper and is seeded for reproducibility. Validation results never block someone from trading their own money; they show the evidence and ask for an acknowledgement.

## How it was built

I architected the system, wrote the specs and reviewed every change. Much of the implementation was done by parallel Claude Code sessions, each in its own git worktree with its own database.

The platform is closed source.
