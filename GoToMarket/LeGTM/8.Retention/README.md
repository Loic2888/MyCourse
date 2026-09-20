# 🔁 La rétention et l'expansion

Eighth course in the *LeGTM* series. What happens after the signature — and why that, not acquisition, decides how big the company will ever get.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

Churn is not a leak in a bucket. It is a **ceiling**. Add a fixed number of customers every month and lose a fixed share of the ones you have, and the customer count converges on `new / churn` — for Kairo, 74 / 1.8 % ≈ 4,100 customers, no matter how long acquisition keeps running. Acquisition sets the speed; retention sets the destination.

The second argument is about the tool everyone builds to fight it. A health score is **a bet** — "these things, with these weights, predict who leaves" — and a bet can be tested. Almost none are. They are built from the data that was easy to join (logins), weighted in a meeting, published as one colour, and never backtested. The course shows what that costs, and what to do instead: signals first, each measured in silence before anyone acts on it; the score afterwards, as a summary of the signals that held.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Ce qu'on garde** | Keeping costs less than winning · Onboarding and activation · Churn and its definitions · Expansion |
| **2 — Prédire** | The health score · Why it predicts badly · The signals before a churn · NRR as the final judge |
| **3 — Les limites** | Logo churn vs revenue churn · A product problem before a CS problem |
| **4 — Deux histoires** | The account caught in time · The €40k churn that stayed green |

Twelve lessons, roughly 45 minutes.

---

## Five ideas worth the detour

**The ceiling.** `customers* = new per month / monthly churn`. Moving Kairo from 1.8 % to 1.2 % monthly churn, without one extra acquisition, raises the ceiling by 2,000 customers — about €13M of ARR. No acquisition project in its history was worth that.

**When is a customer "gone"?** Five defensible dates — cancellation request, end of paid period, non-renewal, unpaid after N reminders, pause — and the same month computed three ways gives 1.4 %, 1.8 % and 2.3 %. Plus a state machine with a closed `motif_fin`, including `fusion_compte` (not a churn) and `impaye`: 27 % of Kairo's lost logos were failed payments, and three emails with a retry schedule recovered 60 % of them.

**A score is backtested before it is published.** Take last year's voluntary churns, look at the score they had 90 days out, compare to the base. Kairo v1: red for 6 of 38 (16 %) against 11 % red at any time. Two out of three departing accounts were green. The CS team spent six months prioritising a list whose order was roughly random. Five reasons, in order: presence instead of value produced (logins, not events), absolute thresholds instead of the account's own baseline, weights that were opinions, a component counted backwards (a fast-resolved export ticket *added* points), and circularity.

**A signal is measured before it is activated.** Six queries run silently for six weeks — nobody calls anybody — to get a base rate and a precision. `changement_admin` 42 %, `baisse_usage_relative` 34 %, `ticket_export` 61 %, against a 5 % base. `invitations_arretees` at 18 % on 55 accounts a month: dropped. A signal is judged on precision × volume, not on how obvious it sounds. The `.signal` card carries each one with its lead time, its action, and "what it doesn't say".

**NRR by segment is the strongest ICP argument you will ever have.** Kairo overall: 104 % NRR, 88 % GRR. Multi-site (the ICP from course 2): 112 %. Mono-site, mostly pre-ICP legacy: 86 %. Course 2 was right, and this is the latest and most solid proof of it. Also a convention four times over — which cohort, which window, reactivations, price increases (104 % excluding them, 107 % including).

---

## The two stories

- **Lesson 11** — Léa, the new head of CS, wants a list of accounts to call. Rayan refuses to rebuild a score and writes six signal queries instead, then makes her wait six weeks without acting on any of them. Week 11: Lumen Optique, six shops, €1,150/month — `changement_admin` fires, then `baisse_usage_relative` nine days later. On the old score the account is green: employees still open the app to read a schedule nobody updates any more. Léa's opening question is "what changed on your side?", and the answer is that the admin left and the new one thought Kairo was "Sandrine's tool". The save is a 45-minute onboarding session — **an admin change is a new customer who was never onboarded**. Six months later: admin changes contacted within 5 days churn at 6 %, against 42 % during the silent period. Not a randomised trial, but the poor man's causality test from course 6 passes.
- **Lesson 12** — Three months earlier. Nadia comes back from a board asking "do you have a health score?"; one is built in three weeks from the data at hand. Réseau Amarante, fourteen pharmacies, €3,300/month, score 88, green. M−7 the group picks an HR suite with a planning module — unknowable. Everything after is in the database: M−5 a ticket asking how to export twelve months of schedules, resolved in two hours, rated 5/5, *counted as good news*; M−4 three sites removed, −€700/month booked cleanly as a contraction nobody looks at per account; M−4 the champion leaves, her contact stays "active"; M−3 weekly planning creators fall 14 → 6 → 4 while logins stay high because staff still read the old schedules. Score 88, 84, 81 — green, green, green. M−1 a courtesy renewal call learns it was decided in the autumn. €39,600 a year.

The post-mortem backtest finds three other green churns the same quarter — about €71k of ARR gone with the colour of health. The score is pulled from the CRM the next day and not replaced for three months. The v2, built afterwards *from* the measured signal precisions, is red 90 days out for 27 of 38.

The closing question: which single signal, available at M−5, was enough? The export ticket — and the score counted it backwards because it measured how well the ticket was handled, not what it said.

---

## Takeaways

An 18-point checklist, the first five being prerequisites. Among them: the ceiling computed and compared to the plan, `statut` + closed `motif_fin` with the "gone" date written in the registry, involuntary churn handled by retries before any call, onboarding milestones that are client-side facts, a health score with a daily history table and stored components, backtested before publishing, usage measured as value produced and relative to the account itself, every signal measured in silence then owned with a `traite_le`, contractions over 10 % as signals, tickets classified by content, NRR by segment as a bridge, churn by ARPA bucket, and saves verified at six months by a query rather than by the person who made them.

---

## Design

| | |
|---|---|
| Palette | Petrol ink `#12383F` · Paper `#F0F4F4` · Coral `#FF6B57` · Lavender `#B49CE8` · Grey-teal `#8CA9AD` |
| Typography | Plus Jakarta Sans (display) · Nunito Sans (body) · Fira Code (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.signal` card — detection query, lead time, precision against base rate, action, and "what it doesn't say" · the `.grade` block showing a score's composition, once as built (v1) and once as measured (v2) · the NRR bridge and the ceiling as ASCII |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
