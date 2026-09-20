# 🧭 La donnée GTM

Eleventh course in the *LeGTM* series, and the last of the "machine" block. The raw material of everything before it: where facts about an account come from, how you know two records are the same company, who gets a lead and why, and which channel gets credit for a signature.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

Every operation in this course looks like a technical detail. Each one decides a number that somebody will present as a fact. The sentence that carries the course: **an identifier is never the thing it identifies.** An email is a mailbox, not a person and even less a company. A domain is a bridge, not a proof. Only a legal-entity id is a company. Forget that, and a dedup script merges two customers into one.

The second argument is about attribution: **no attribution model is true.** First touch, last touch, linear, U-shaped — they are conventions for allocating budget, and the only mistake is presenting one of them as a measurement. Kairo's outbound share of signatures runs from 18 % to 34 % on the same 145 customers depending on the model; the outbound CAC of course 9 therefore doubles without a single fact changing. To know whether a channel *causes* signatures, you need a holdout group — and course 5's 30 % untouched reserve was one all along.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**. This course also bridges explicitly to [`Avancée/data-for-ai/`](../../../Avanc%C3%A9e/data-for-ai/README.md): schema validation and anomaly detection are the same tools, with a CRM at the end.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — La matière** | Enrichment · Deduplication · Matching · Normalisation |
| **2 — La machine** | Lead routing · Attribution · Freshness · A source that degrades |
| **3 — Les limites** | Build vs buy · GDPR in practice |
| **4 — Deux histoires** | Response time divided by six · Two accounts for one email |

Twelve lessons, roughly 45 minutes.

---

## Five ideas worth the detour

**Two hundred hand-verified accounts are the only measuring instrument.** Coverage, accuracy and drift of any source are unknowable without a gold sample. Kairo's best vendor covered headcount for 61 % of ICP accounts (the brochure said 90 % of French companies — companies, not SMBs of 20–200); the public registry covered 97 %, by bracket, with not a single contact. Facts are stacked with source and date, never overwritten; a view picks the retained value.

**Propose, log, be able to undo.** A merge is the most destructive operation in a CRM. Automatic merges only on a deterministic, non-shared key — SIREN for an account, a nominative email on a company domain for a contact. Everything else is a scored proposal in a review queue. Every merge, automatic or not, is logged with a snapshot of the absorbed record and reversible for 90 days. Never on a Friday.

**Matching is done in layers, with two thresholds, never one.** Deterministic first, then a combined score, then human review between 0.6 and 0.9, then nothing — an orphan is visible, a wrong attachment is not. The `domaines_partages` list (freemail, groups, franchises, accounting firms) is the most useful and most neglected table in matching: a shared domain blocks the automatic match, it does not replace it.

**Routing is versioned configuration with a log.** Exclusions first (existing customer → CS, account in a sequence → the sequence owner), a partition that predicts who closes (segment, not region — Kairo sells remotely and geography predicts nothing), weighted round-robin inside, escalation after two hours. The `attributions` log ends the most repetitive conversation on a sales floor ("why did he get three PQLs and I got one") and measures the only routing metric that matters: business-hours delay to first touch. It is also where `source_acquisition` from course 9 finally gets written.

**A source does not break, it drifts.** Fill rate, distributions and agreement with the gold sample, per source, per field, per week; a ten-point drop is an alert. Kairo's fired once when a vendor silently switched headcount from an exact value to a bracket — same field, same format, three weeks of wrong fit scores caught by a median.

---

## The two stories

- **Lesson 11** — Tom still dispatches leads by hand every morning, as when he was alone, except volume has grown 2.5× and he runs four reps. Median delay to first touch is back to 11 business hours — inside the 24 h SLA from course 3, and still the problem, because Kairo's own data says a lead contacted within the hour gets a meeting 2.6× as often as one contacted after eight. Maud writes the rules in `regles_routing` before any code: exclusions, fit < 60 to an automated path, five-plus-site accounts to the two senior reps, weighted round-robin for the rest, reassignment after two idle hours. One rep, one week of rollout, two bugs found (a calendar timezone; an existing customer left orphan by a shared domain and routed to sales). Result: **11 h → 1.8 h**, p90 2.3 days → 6 h, meeting rate 19 % → 25 % — less than the initial 2.6× ratio, which confirms part of that gap was selection and the rest was delay. A hundred more meetings a quarter without one more lead.
- **Lesson 12** — Six months earlier, during course 10's clean-up. Rayan's dedup script runs on a Friday evening: merge contacts on normalised email (correct), then merge accounts sharing at least two contacts, keeping the higher MRR. One threshold, automatic, no review, no log. **Boulangeries Ferréol** is a franchise: two independent franchisees are separate Kairo customers — Toulouse, 4 sites, €720/month; Bordeaux, 3 sites, €540/month — both on `@ferreol.fr` addresses supplied by the franchisor, whose HR mailbox `rh@ferreol.fr` sits on both accounts. Two shared contacts; the accounts merge; Bordeaux disappears. Billing, master of MRR, still has two customers, cannot find Bordeaux by `legacy_id`, logs an error nobody reads, and overwrites the merged account with Toulouse's €720 — a −€540 contraction fires, Léa calls Toulouse about sites they never removed. Bordeaux's admin receives Toulouse's onboarding emails, the health score goes orange for no reason, and Bordeaux's renewal date, five weeks away, no longer exists. Week 5: "why does our invoice mention Toulouse?" 214 pairs merged, **31 were distinct legal entities** — franchises, group subsidiaries on one domain, an accounting firm with four clients, and two unrelated companies whose common director used Gmail. Three days to rebuild from the property-history export of course 10; without it, impossible.

The closing question: the script demanded *two* shared contacts, not one — why didn't the threshold help? Because it was a threshold on the wrong variable. Shared people measure a shared domain, not a shared legal entity, and franchises share people by construction. The right variable — SIREN — was in the database for free since lesson 1.

---

## Takeaways

An 18-point checklist: the gold sample, facts stacked with source and date, filter with free sources before paying, normalised email as a write-time unique key in every tool, normalise-at-write-keep-raw with your own sector taxonomy, layered matching with two thresholds, the shared-domains list, merges only on deterministic keys and always logged with a snapshot, routing as versioned configuration with exclusions first and escalation, the delay measured weekly in business hours, the partition verified against history each quarter, attribution as a written convention shown four ways, holdout groups for causality, a TTL per field with a re-enrichment queue limited to what is stale *and* used, weekly source quality with a ten-point alert, a named owner and two budgeted hours a month for every built source, and a single opposition table checked before any enrolment.

---

## Design

| | |
|---|---|
| Palette | Moss ink `#27351F` · Paper `#F3F4EF` · Apricot `#FFB86B` · Ice blue `#8EC9F0` · Sage `#A3AE96` |
| Typography | Familjen Grotesk (display) · Mulish (body) · Sometype Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.src` card — a source's coverage on the ICP, accuracy, freshness, cost and "what it doesn't say", shown for the public registry and for a vendor · the `.attrib` block — four attribution models on the same 145 customers, side by side · the "three identities, two bridges" ASCII |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
