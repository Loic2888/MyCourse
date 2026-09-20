# 🔻 Le funnel et le cycle de vie

Third course in the *LeGTM* series. Lead, MQL, SQL, opportunity, customer — what the stages actually are, what the funnel hides, and why most marketing/sales conflict is resolved by writing one definition down.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

The funnel is **a map, not a truth**. It's useful because nothing else lets you locate where you lose people; it's false because nobody buys in a straight line. The reframing the course runs on: **the customer doesn't have a funnel.** The funnel describes your work, not their journey — it's your org chart projected onto them.

And the stages aren't states of nature. Someone drew the lines, and that someone had an incentive. The course names the incentive for each team and gives the rule that defuses it: **a stage is defined by an observable fact, never by a judgement.** The test is whether you can write it into a `WHERE` clause.

Like every course in the series, each lesson carries two cards — 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — La carte** | A map, not a truth · The stages one by one · AARRR and the other models · Who decides where the lines go |
| **2 — Dans la machine** | The lifecycle-stage field and its three problems · Event, state, action · How to read a conversion rate · The two definitions of MQL |
| **3 — Les limites** | Funnel vs loop · The four blind spots |
| **4 — Deux histoires** | Kairo aligns its definitions · Twice the MQLs, nothing gained |

Twelve lessons, roughly 45 minutes.

---

## Three ideas worth the detour

**The funnel changes object halfway down.** Lead, MQL and SQL sit on a *contact*; opportunity, customer and expansion sit on an *account*. Three contacts from one company means three MQLs for one opportunity — a 33% conversion rate with nothing wrong. It quietly wrecks half the conversion maths in circulation.

**Event, state, action.** If state is *derived* from events you can recompute, audit and change the rule without losing history. If state is written directly by four competing workflows, the rule disappears at the moment it's applied — and "why did this contact become an SQL?" becomes unanswerable.

**The fourth blind spot.** The funnel only measures people who entered it. It is structurally blind to demand you never captured, so every one of its indicators can improve for a year while the real problem is that entry volume is ten times too small.

---

## The two stories

- **Lesson 11** — Inès reports 340 MQLs a month; Tom says sixty are real. Neither definition was written anywhere, and 61% of those MQLs had never been contacted at all — the argument had been about a population nobody had tested. Three changes (a fact, a 24-hour SLA with closed-list rejection reasons, a monthly review) drop volume to 96, then bring it back to 134 with 71% acceptance and first-contact time down from 4.2 days to 6 hours.
- **Lesson 12** — Under quarterly pressure, Inès lowers the fit threshold from 60 to 45 on a Thursday afternoon. Unversioned, unannounced. MQLs jump 117%; SQLs go from 94 to 97. The real cost isn't the bad MQLs — it's the **queue**: Tom's throughput is fixed, so bad volume doesn't add work, it evicts good work. Signings fall 12% a quarter later and nobody connects the two.

The operational version of Goodhart's law the course lands on: **a metric goes wrong the moment the person being measured can change its definition.** The fix isn't virtue, it's separation of powers — which is what the RevOps course argues from the other end.

---

## Takeaways

Ends on a 15-point checklist: every stage writable as a `WHERE` clause, every rejection carrying a closed-list reason, transitions kept in history, rates computed by cohort over a fixed window with immature cohorts excluded, returning accounts matched by domain, and nobody measured on a number whose definition they alone control.

---

## Design

| | |
|---|---|
| Palette | Slate ink `#132639` · Paper `#F1F3F5` · Magenta `#E5446D` · Sky `#3FA7D6` · Steel `#9AA8B8` |
| Typography | Epilogue (display) · Public Sans (body) · IBM Plex Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the *étape* spec-card (owner, entry criterion, exit criterion) · ASCII funnel and the two growth geometries |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
