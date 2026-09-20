# 🎯 L'ICP et la segmentation

Second course in the *LeGTM* series. How to define who you sell to — and how to turn that definition into filters, a score, and a list you can actually work.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

An ICP is not a description. It's **a list of companies, a set of filters, and a score** — derived from customers you already have rather than invented in a workshop.

The counterintuitive result the course keeps returning to: **narrowing the target increases volume.** The message becomes recognisable, the channel becomes findable, and the product can get better for someone in particular instead of slightly better for everyone.

Like every course in the series, each lesson carries two cards — 💬 **Le concept** and 🗄️ **Dans la donnée** — with real SQL in the dark ones.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Qui on vise** | Why "everyone" kills · ICP vs persona vs segment · The three layers (firmographics, technographics, signals) · TAM/SAM/SOM counted rather than estimated |
| **2 — Le construire** | Deriving it from your best and worst customers · Encoding it as a filter and a score · Enrichment as fuel · When to recalculate — and why versioning matters |
| **3 — Les limites** | What intent data is actually worth · The cost of over-segmenting |
| **4 — Deux histoires** | Kairo narrows its ICP · The score that lied |

Twelve lessons, roughly 45 minutes. Light by design.

---

## Two ideas worth the detour

**Fit and intent are two columns, never one.** Adding them collapses the information: a bad account that's very engaged scores like a great account that's still quiet, and those call for opposite actions. The course lays out the 2×2 and the four actions that follow — including the bottom-right trap, the accounts that reply enthusiastically and never buy.

**Signals aren't attributes.** "Raised funding" written as a boolean on the account is a value that will never become false again. Signals belong in a separate table, timestamped, with an expiry date — they say *when*, not *who*, and they must never pull an account into the target that fit had excluded.

---

## The two stories

- **Lesson 11** — Kairo's win rate has been stuck at 22% and 12-month churn sits at 31%. Twenty best customers against twenty worst reveal that neither headcount nor industry discriminates: **number of sites** does (84% vs 26%). Kairo isn't selling scheduling, it's selling multi-site coordination — which nobody had put into words in three years. Addressable market drops from 34,000 to 6,200 accounts; win rate goes to 47% and churn to 18%.
- **Lesson 12** — Six months later, an enrichment provider renames a field. The integration doesn't break: it writes `null`, the scoring workflow reads it as zero, and every unverified company is silently classified as single-site and dropped. Seven weeks, 2,800 accounts wrongly excluded, ~€190k of ARR. Full timeline, three-point diagnosis, three-stage fix.

The lesson underneath the second story: **a score is a program whose inputs you don't control.** Kairo's code had no bug — it did exactly what it was told with data that had gone wrong.

---

## Takeaways

Ends on a 14-point checklist. Among them: every criterion must discriminate, not merely describe; the source sample must span more than one acquisition channel; enriched attributes carry their source and date; scores are versioned; "absent" is not "bad"; impossible values are rejected at write time; and you monitor field completeness, not just the number at the end of the funnel.

---

## Design

| | |
|---|---|
| Palette | Indigo ink `#201A3E` · Paper `#F5F3F8` · Turquoise `#2EC4B6` · Violet `#7B61FF` · Lavender `#A09CC4` |
| Typography | Bricolage Grotesque (display) · Figtree (body) · JetBrains Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the ICP *fiche* form-card · ASCII target for TAM/SAM/SOM and the fit × intent matrix |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
