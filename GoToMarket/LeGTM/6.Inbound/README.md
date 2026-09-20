# 🌱 L'inbound et le PLG

Sixth course in the *LeGTM* series. The mirror image of course 5: instead of going to get the customer, making them come — and then letting the product do the qualifying.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

Outbound is a **stock** you consume; inbound is an **asset** you build. That single distinction drives everything else: an asset is prepaid, so it can't be judged monthly, and — the uncomfortable part — an asset never tells you when it stops being worth anything. An empty list is visible. A page that quietly loses its ranking is not.

Product-led growth takes the same logic one step further: the product itself does the demo and the qualifying. Which moves the growth engineer's job out of the CRM and **into the product's instrumentation** — because a PQL can only exist if the product says what happened inside it, and it will only say it correctly if someone specified the events properly.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Faire venir** | Making the customer come · Content and search intent · SEO from an engineer's seat · Product-led growth (trial vs freemium) |
| **2 — Le produit comme canal** | The PQL · Instrumenting the product · The activation moment · Self-serve and sales-assisted side by side |
| **3 — Les limites** | The real cost of inbound: the delay · The five ways PLG dies |
| **4 — Deux histoires** | The trial that filled up · Six months on the wrong event |

Twelve lessons, roughly 45 minutes.

---

## Four ideas worth the detour

**What you control flips between the two motions.** In outbound you choose the target but not the moment; in inbound you choose the moment but not the target. Everything else follows — outbound has a timing problem you fix with signals, inbound has a targeting problem you fix with topic choice and scoring.

**Volume is inversely proportional to purchase intent.** Eight thousand monthly searches for "free Excel schedule template" are worth less than ninety for "multi-site scheduling software pricing". The first group is looking for a way not to pay.

**An event is a contract, and the nuance belongs in the properties, not in the name.** Two people can fire `planning_cree` for opposite reasons — one built a schedule for a new site, the other duplicated last week's in two clicks. If no property separates them, no query ever will, and the analysis is wrong while staying perfectly internally consistent.

**The same channel yields three different CACs, all correct.** €2,067 at month 4, €385 cumulative at month 9, €200 on the last month alone. Publishing the third one on its own repeats the exact mistake that nearly killed Kairo in course 4.

---

## The two stories

- **Lesson 11** — Kairo picks up where course 5 left off: outbound works, but it *consumes* the list. Nadia wants a channel that doesn't run out. Rayan spends the first month building measurement instead of content, takes the editorial angle straight from the cold-email test (a message validated on people who were looking for nothing is the strongest brief there is), and at month 4 — €24,800 spent, twelve customers — the project survives only because the abandon threshold had been written down three months earlier, in the cold. Then the cohort analysis: 190 → 340 signups, 13% → 15% conversion, 25 → 51 new self-serve customers a month.
- **Lesson 12** — Running in parallel, a second project that hit its target and produced nothing. Activation had been defined two years earlier as "three schedules created in 14 days", and the event fired on *every* insert — including duplications. One onboarding email said "duplicate last week's schedule to save time." Good product advice, and an activation-manufacturing machine. Displayed activation went 41% → 68%; trial-to-paid went 13.1% → 12.8%. Cost: ~€64,000 and a quarter of roadmap.

Why it lasted six months: **the number was going up.** A number that falls triggers an investigation; a number that rises triggers a slide. Nobody audits good news — and here nobody even had a reason to cheat.

The closing question: what single check, done on day one, would have avoided it? Not a query — the query was right, it was the event's *meaning* that was wrong. Open ten "activated" accounts and look at what they actually did.

---

## Takeaways

A 16-point checklist, the first six being prerequisites: anonymous sessions stored and reconciled at signup, the full event envelope (`compte_id`, `utilisateur_id`, `survenu_le`, `version_schema`), an event registry carrying a business owner and a **"what it does not tell you"** line, no event firable for two opposite reasons without a property separating them, four explicit account states, and a trial end date that is *stored* rather than computed — because a salesperson will grant an extension.

Then the operational ones: activation found in closed cohorts rather than decided in a meeting, a collective activation definition for a product whose value is collective, both CACs published together, `mode_de_vente` set on entry with a control group, and one hour spent looking at ten accounts by hand before optimising any product metric.

---

## Design

| | |
|---|---|
| Palette | Espresso ink `#2E2320` · Paper `#F2F1EC` · Jade `#4FB286` · Ochre `#C9A227` · Taupe `#A99B92` |
| Typography | Outfit (display) · Karla (body) · DM Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.evt` card — an event spec whose last two rows are *what it does not tell you* and *break date* · the `.bars` cohort comparison · the J-curve in ASCII |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
