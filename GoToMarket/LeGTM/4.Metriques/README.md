# 📐 Les métriques qui comptent

Fourth course in the *LeGTM* series, and the last of the foundations block. CAC, LTV, payback, MRR, NRR — the exact formula for each, the precise place each one breaks, and the query that computes it properly.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

Everyone quotes these numbers; almost nobody computes them the same way. And a wrong number never errs at random — **it always errs in the direction that pleases.**

The course's organising idea is that every metric is a fraction, and the numerator is the part people watch. The denominator is where figures quietly become whatever you need them to be — not through bad faith, but through a series of individually reasonable decisions whose combined effect can halve or double the result.

Like every course in the series, each lesson carries two cards — 💬 **Le concept** and 🗄️ **Dans la donnée** — and this one adds a `.formule` spec-card per metric: formula, unit, threshold, and where it breaks.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Les chiffres** | MRR, ARR and their false friends · CAC, LTV and the ratio · Payback · NRR, GRR, win rate, sales velocity |
| **2 — Où ça casse** | The magic of the denominator · The four MRR traps · The CAC time lag · LTV, the most fragile of them all |
| **3 — Lire** | Vanity vs actionable · Why two dashboards never agree |
| **4 — Deux histoires** | The payback was three times higher · The CAC without salaries |

Twelve lessons, roughly 45 minutes.

---

## Three ideas worth the detour

**Payback beats the LTV/CAC ratio, and the reason is structural.** The ratio divides a *projection* by a *measurement*; payback divides a measurement by a measurement. LTV assumes a constant churn rate over eight years — and one point of churn error halves it. The course's summary line: *the ratio tells you whether you're right, payback tells you whether you can afford it. Plenty of companies have gone under while being right.*

**The CAC lag sends the wrong signal at exactly the wrong moment.** When you scale spending, per-period CAC divides an old, small spend by a rising client count — so it appears to *fall* precisely as channel saturation makes it rise. The error finances its own worsening.

**The available metric drives out the correct one.** Not through dishonesty: the media CAC sits on a live dashboard, the full CAC requires joining payroll, accounting and the CRM, and nobody owns it. Whenever those two conditions hold, the wrong number is the one that circulates.

---

## The two stories

- **Lesson 11** — Kairo is about to hire three more reps on a payback of 2.1 months. Three independent errors, each modest, all pointing the same way: revenue used instead of gross margin (×1.39), an eighteen-month-old CAC missing three salaries (×2.16), and the cycle lag. Real payback: **6.4 months** — still healthy, but it turns a twenty-minute decision into a cash-flow calculation. Kairo hires two instead of three and never needs to raise.
- **Lesson 12** — Fourteen months on, a board deck is built on the ad platform's CAC of €680. The figure is exact; it measures media cost per conversion, not customer acquisition cost. The real one is €4,900 — **a factor of 7.2**. Budget triples, the channel saturates, runway goes from fourteen months to six, and the round gets raised in a hurry on worse terms.

The closing question asks what made the error undetectable to experienced board members. The answer: the deck showed **values, not formulas**. Written as `(media + salaries + tools) ÷ new customers = €680`, the question comes in ten seconds — *with four inside sales, how do you get to €680?*

---

## Takeaways

A 17-point checklist. Among them: CAC includes loaded salaries (60–75% of it); payback computed on gross margin, not revenue; LTV bounded to 12 or 24 months and observed on real cohorts; NRR read alongside GRR; win rate including *no decisions*; discount expiries tracked so they aren't booked as expansion; every projection shown in three scenarios with the pessimistic one having to hold; and, in any decision document, every derived figure carrying its formula.

---

## Design

| | |
|---|---|
| Palette | Anthracite `#1C1F26` · Paper `#F4F4F1` · Burnt orange `#EE6C4D` · Deep blue `#2D4A7C` · Steel `#98A2B3` |
| Typography | Lexend (display) · Source Sans 3 (body) · Roboto Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.formule` spec-card (formula, unit, threshold, where it breaks) · the ASCII MRR movement and the CAC-lag diagram |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
