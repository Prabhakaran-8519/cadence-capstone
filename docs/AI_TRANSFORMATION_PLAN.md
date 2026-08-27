# AI Transformation Plan
### Cadence — An AI Liquidity Co-Pilot for Irregular Income
**Banking Capstone Project**

> Live site: `index.html` (see README for GitHub Pages setup)

---

## 1. Use Case

**Problem.** Budgeting and banking tools assume a predictable paycheck. The 64M+ Americans who earn gig, freelance, or contract income don't have one — deposits swing 3–4× month to month, self-employment taxes aren't withheld, and a single slow week can trigger an overdraft that erases a day's earnings. 42% of gig earners report overdrafting in the past year; a third never set aside quarterly taxes until the bill is due.

**Solution.** Cadence forecasts each earner's near-term cash flow from linked accounts and gig-platform deposit history, automatically earmarks a tax reserve, warns 3–5 days ahead of a coming low-balance week with a safe-to-spend number, and — critically — routes the earner to exactly **one** next-best Chase product fit for their stage (Business Complete Banking, QuickAccept, Autosave, or High-Yield Savings), instead of a generic product list.

**Primary users:** gig-economy and freelance earners (drivers, delivery workers, independent contractors, freelancers). Composite persona: *Maya, 27, rideshare + freelance design, $800–$3,200/month.*

**Explicitly out of scope for v1:** autonomous movement of the user's money, real credit/investment advice, and account opening inside the agent itself — Cadence hands off to official Chase flows rather than performing the transaction.

---

## 2. High-Level Architecture

Five layers, one current — raw deposits in, steady guidance out:

1. **Data Sources** — linked bank feed, gig-platform APIs (Uber, DoorDash, Upwork), manual income entry.
2. **Forecast Core** *(deterministic, explainable)* — income forecast model (2–4 week rolling projection), rule-based tax reserve engine, safe-to-spend calculator. These are not LLM-generated numbers — they must be reproducible and explainable to both the earner and a regulator.
3. **Guardrail Layer** — no-advice enforcement (blocks investment/credit-decision language), confidence gating (low-signal forecasts surface a caveat, never a false number), and explicit consent scope for linked accounts.
4. **Recommendation Engine** — rule-based eligibility filter (earning stage × goal × existing accounts) against the Chase product catalog; always one best-fit recommendation, never a list.
5. **Application Layer** — mobile co-pilot view, weekly digest (SMS/push), and a conversational coach layer that explains the *why* behind each number — the LLM's only job is explanation, never computation.

*(See the interactive diagram in `index.html` for the full visual.)*

---

## 3. Roadmap

| Phase | Timeframe | Goal | Exit Criteria |
|---|---|---|---|
| **0. Concept & Forecast Model** *(done)* | — | Validate forecasting approach; ship this concept site | Backtested against 3 income archetypes |
| **1. Real Forecast & Reserve Engine** | Wks 1–5 | Deterministic engine + conversational explanation layer | Safe-to-spend number reproducible for any linked account |
| **2. Guardrails & Consent** | Wks 6–9 | No-advice enforcement, confidence gating, consent flow | Zero unlicensed-advice language across 200-transcript review |
| **3. Closed Pilot** | Wks 10–14 | Pilot with a gig-worker community or freelancer association | Overdraft incidents down 25%+ vs. baseline |
| **4. Chase Integration Readiness** | Wks 15–19 | Live product/eligibility sync, compliance review, warm handoff | Compliance sign-off; zero Cadence-originated account actions |
| **5. Scale & Iterate** | Ongoing | More gig-platform integrations, per-archetype model tuning | Forecast accuracy improving quarter over quarter |

**MVP targets:** 70%+ account-linking completion · 25%+ overdraft reduction · 50%+ tax-reserve opt-in · 30%+ product-routing click-through.

---

## 4. Risks & Guardrails

| Risk | Mitigation |
|---|---|
| LLM drifts into real financial/credit advice | All numbers owned by the deterministic engine; LLM constrained to explanation, checked by the guardrail layer |
| Forecast wrong during a genuinely unpredictable week | Confidence gating — low-confidence forecasts show a caveat, not a false safe-to-spend number |
| Perceived as a product-push, not a genuine tool | Single, goal-tied recommendation; lead with forecasting value, product routing is secondary |
| Regulatory exposure from implying JPMC affiliation | Explicit "concept prototype, not an official JPMC/Chase product" disclaimer maintained through every phase |

## 5. Success Definition

Cadence moves from a concept forecasting model to a piloted co-pilot with measurable overdraft reduction and tax-reserve adoption, with a guardrail layer solid enough to support a real compliance conversation about Chase integration — proving the forecasting core, not just the UI, is what makes this bankable.
