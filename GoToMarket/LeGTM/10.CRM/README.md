# 🗂️ Le CRM comme base de données

Tenth course in the *LeGTM* series. What a CRM is once you remove the interface — objects, relations, history, limits — and why everything the series has built so far rests on a data model that somebody drew, or didn't.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

A CRM is a relational database whose schema can be changed with a mouse. That is its strength and its disease. Everything you know about modelling — normalisation, foreign keys, cardinalities, never storing a list in a string — applies in full; the only difference is that nobody will force you to apply it. The rule that carries the course, and settles six of the seven anti-patterns: **if a thing has dates, it is an object.** If it has none, it is a closed list. If it has exactly one, it is an activity.

The second argument is about time: the cost of fixing a model is roughly proportional to the number of rows, and the pain is zero until a report becomes impossible. In between, there is a spreadsheet that works. So the rule is not "remodel when it hurts" but "remodel before the 500th row" — an arbitrary threshold whose only merit is arriving before the pain.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Sous le capot** | A database with an interface · Objects and their relations · HubSpot vs Salesforce · Standard vs custom fields |
| **2 — Là où ça casse** | Contact ↔ account · Calculated properties · API and field limits · History is data |
| **3 — Les limites** | The anti-patterns · Migrating without losing everything |
| **4 — Deux histoires** | Remodelling before it costs · Eighteen months, then the bill |

Twelve lessons, roughly 45 minutes.

---

## Five ideas worth the detour

**A fact lives on the object whose lifecycle it shares.** Acquisition source never changes after signature — it lives on the account. Stage changes weekly and dies with the deal — it lives on the opportunity. The champion is a person, but *being the champion* is specific to this deal — it is a foreign key on the opportunity, not a field on the contact. The `.objet` card writes the opportunity out this way, with its HubSpot and Salesforce aliases.

**HubSpot is a graph of associated objects; Salesforce is a relational schema with typed references.** The `.vs` blocks go through the differences that matter: no lead object vs a `Lead` converted into three records; N↔N associations with labels vs `Contact.AccountId` plus an optional junction object; engagements vs `Task`/`Event` with polymorphic `WhoId`/`WhatId`; history kept broadly vs tracked per field with a cap and a retention window; calculation properties vs formula and roll-up (master-detail only); REST with client-side joins vs SOQL. The same fact — "this contact is the champion of this deal" — is shown in all three models, and the cardinality you choose decides what you can make mandatory.

**Contact ↔ account breaks in four named ways** — the orphan, the domain, the departure, the multi-account — all with the same root: the relation was treated as a field on the contact ("their company") when it is a relation with a role and dates. Kairo: 23 % orphans, 6 % wrong attachments. `jusqua` is the column that makes course 8's `changement_admin` possible; without it a departure is a deletion, and deletions cannot be detected.

**A calculated property in the CRM is a materialised view** — read-only for humans, with a `calcule_le` next to it and its formula in the catalogue. Compute where the source data lives; a field computed in the CRM from data outside the CRM is a cache, and a cache without a freshness date is a lie waiting to happen.

**Property history is append-only, written by the system, and the one source nobody disputes.** It is also the most fragile: tracked per field with a cap and 18–24 months of retention on one platform, accessible only record by record on the other. Export it continuously to the warehouse — because when you need it, it is too late for the previous eighteen months.

---

## The two stories

- **Lesson 11** — Straight after course 9. Two symptoms with one cause: `changement_admin` misses departures because contacts are never detached, and a deal shows "2 inbound contacts" that are the same person twice. The relations are fields. `compte.sites` is a string — "Lyon, Nantes, Rennes" — in a company that has billed *per site* since day one. Maud and Rayan do not migrate; they remodel **in place, one object at a time**. Site becomes a custom object (4,100 records, each with `ouvert_le` / `retire_le` and a responsible contact); contact ↔ account gets association labels and `depuis` / `jusqua`; orphans go from 23 % to 4 %; property history starts flowing nightly to the warehouse. Eight weeks, about €9,000 of time, no integrator, nothing lost because nothing was moved. `changement_admin` recall 58 % → 89 %, `sites_retires` reads a date instead of comparing strings, and expansion-by-site becomes a native report that never existed because the site never existed. Closing question: why an object and not a well-kept `nb_sites` number? Because a number carries none of the dates that retention runs on.
- **Lesson 12** — A flashback to Kairo's *first* CRM, a free tool chosen in month 2. Company name in a text field on the contact; sites in another; deal state as a `statut` picklist that grows to 14 values, eleven of them vendor actions; duplicates tolerated after the trial-signup tool arrives ("we'll merge later"). Month 14: 3,100 contacts, 41 % duplicates, 1,900 spellings for 950 companies — and a spreadsheet that works, which is what makes eighteen months bearable. Month 16: a migration, eleven weeks, €24,000 of integrator. Counts reconcile on accounts and contacts. What was never counted: fourteen months of property history (gone with the subscription — which is why course 7's real probability by stage never reached past the migration), 30 % of activities exported empty, contact ↔ account rebuilt by email domain with 9 % wrong attachments (the 6 % Maud finds two years later), and no `legacy_id`. About €38,000, and a past that no longer exists. The same remodel in month 4 would have cost two days, and nobody did it because nothing hurt.

---

## Takeaways

An 18-point checklist: the schema written in SQL on one page, one object per thing with dates, contact ↔ account as an association with role and dates, orphans and domain mismatches measured, the platform's specific breaks known, standard vs custom with a prefix and never a repurposed standard, calculated fields read-only with a computation date and a freshness alert, integrations incremental / batched / idempotent with backoff, history exported continuously with its `source` column, seven anti-pattern detectors running and one repaired per month, `legacy_id` on every object, migrations reconciled by counting associations, and the old instance kept read-only for six months.

---

## Design

| | |
|---|---|
| Palette | Cobalt ink `#1C2B63` · Paper `#F2F3F7` · Chartreuse `#D4E157` · Mint `#7FE3C9` · Grey-blue `#98A0C4` |
| Typography | Schibsted Grotesk (display) · Hanken Grotesk (body) · Geist Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.objet` card — an object's fields, types, foreign keys and platform aliases, shown for the opportunity and for the new Site object · the `.vs` blocks putting HubSpot and Salesforce side by side on six modelling choices · the entity-relationship ASCII with the facts each object carries |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
