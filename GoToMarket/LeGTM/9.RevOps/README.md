# ⚖️ Le RevOps

Ninth course in the *LeGTM* series, and the first of the "machine" block. Why marketing, sales and customer success always end up with three different numbers for the same thing — and what the team whose job is to make it one actually owns.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

RevOps does not administer a CRM. It owns **the definitions, the data contract between teams, and the right to write** — and it owns none of the results. That is the separation of powers course 3 promised: the team owns the number, ops owns the definition, and neither can change the other alone. It is the only structural protection against Goodhart that exists in a revenue organisation; everything else holds until the next quarterly target.

The shortest definition the course gives an engineer: **ops writes to configuration tables, never to fact tables; teams write to fact tables, never to configuration.** Both stories in module 4 are a crossing of that line, in each direction.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Pourquoi ça diverge** | Three teams, one customer · What ops really does · The source of truth · Process as a product |
| **2 — Le contrat** | Data as a contract · Who may write what · Process debt · The referee of definitions |
| **3 — Les limites** | RevOps vs SalesOps vs MarketingOps · When a company needs ops |
| **4 — Deux histoires** | Three months of reporting recovered · Three teams, three fields |

Twelve lessons, roughly 45 minutes.

---

## Five ideas worth the detour

**Measure the disagreement before reconciling anything.** One join across the three copies of the customer: Kairo's marketing, CRM and CS "source" fields agree on 3 customers out of 10. No conversion rate computed on those fields can be right, and that number belongs in front of the board before any other.

**A source of truth is a decision per field, not a system.** The CRM can be the master of a contact's identity and a mere reflection of its MRR — on the same row. A `catalogue_champs` table records the master system, the writer, the *readers* (`lu_par`, the column nobody keeps and the one that makes change safe), the definition and a deprecation date.

**A field is a contract, with breaking changes.** The `.contrat` card writes it out for Kairo's most disputed field, `source_acquisition`: closed list, written once by the routing automation from the first known session, read by CAC, conversion, NRR and commissions, with a `rupture_le` — and a last line saying who loses the argument in advance. A contract that upsets nobody has settled nothing. The contract lives in the system (check constraints, a trigger that freezes the value, field permissions), not in a document.

**Humans write what only they know; systems write what only they know.** The `.droits` matrix shows the account object after the course: automations write almost everything, reps write `notes` and, on opportunities, the stage and qualification fields. A rep does not know where an account came from — he thinks he does, which is worse. "Admin for everyone" is not trust, it is the absence of design.

**Process debt is repaid by dated deprecation, never by a rebuild.** 212 custom fields at Kairo, 61 filled above 50 %, 84 read by no report, 9 automations writing into the CRM, two of them orphans. A field with zero readers and 8 % fill does not need a meeting; it needs a `deprecie_le` three months out and a changelog line.

---

## The two stories

- **Lesson 11** — Kairo has not sent a board report in three months: after three source fields produced three CACs, Nadia stopped publishing "until it's reconciled", and reconciling three fields filled by three teams turns out to be a negotiation, not a calculation. Maud, the first RevOps, reporting to Nadia, spends week 1 on inventory and nothing else. Week 2 is the key move: **fields are mutable current state with several authors; history is append-only with one author, the system.** The `transitions`, `historique_stages`, `events`, `sessions` and `mouvements_mrr` tables the series has been building are the ones nobody ever argued about. The reporting is rebuilt from them, with each metric's definition written and signed by the result owner *before* computing. The disputed 71 % / 44 % becomes 52 %, published with the reconciliation of why both existed. Board reporting goes from 14 working days to 3, and the outbound CAC recomputed from first sessions is €3,400, not the €2,100 that had justified two SDR hires.
- **Lesson 12** — Six months earlier. Rayan, at 30 % on Kairo, is the bottleneck, so Nadia gives admin rights to Inès, Tom and Léa "for autonomy". Month 1: Inès creates `lead_source_v2` (last touch, because that's what the tool does). Month 2: Tom creates `origine` on the opportunity, filled by reps — "outbound if you touched the account", *touched* undefined, commissions depend on it. Month 3: Léa creates `canal_acquisition`, filled by asking the customer, whose most common answer, "word of mouth", exists in neither other field. Three honest fields, three definitions. Month 5: two SDR hires approved on a €2,100 outbound CAC. Month 6: Rayan joins `origine` to `sessions` — 46 % of "outbound" accounts had a known session before the first cold email. Real CAC €3,400. Reporting stops.

The closing question — which of the three fields was right — is the trap: none, because choosing one means choosing a team. The right field is the one **no team writes**, derived once by an automation, frozen, with a definition owned by someone with no stake in the result. And even that field is not "true" (course 11 will show that no attribution is); what the contract guarantees is that one number exists, everyone knows how it is made, and nobody can change it alone.

---

## Takeaways

An 18-point checklist: four diagnostic queries (disagreement rate, authors per field, teams writing to the same object, metrics computed differently by two reports), then the build — ops owns configuration never facts, a field catalogue with one master system per field and no bidirectional sync, humans writing only what they alone know, the contract enforced in the system, a `changelog_process` with dates, impact and adoption measure, rollout before release, no "temporary" field without a deprecation date, the debt ratio tracked per quarter, definition owner ≠ result owner, changes with two signatures, ops reporting to leadership, reporting rebuilt from append-only tables, and no admin rights for business teams.

---

## Design

| | |
|---|---|
| Palette | Slate ink `#2E3A4E` · Paper `#F3F4F6` · Cyan `#22C7E5` · Pink `#F4A3B5` · Grey-blue `#9AA6B8` |
| Typography | Red Hat Display (display) · Albert Sans (body) · Red Hat Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.contrat` card — a field's type, writer, readers, definition, rupture date and "what it doesn't say" · the `.droits` matrix of who may write what on the account object · the "same customer seen three times" and "who writes what" ASCII schemas |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
