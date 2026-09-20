# 🧭 LeGTM — Go-to-market for growth engineers

Twelve courses on go-to-market, written for someone who codes, reads databases and understands an API — and who needs to understand what the marketing, sales and customer-success teams are actually measuring, so they can build the machine underneath.

Same format as [`LesBases/`](../../LesBases/): one standalone `index.html` per course, twelve lessons in four modules, about 45 minutes each, opened directly in the browser. Folder numbers are the reading order.

> Course content is in **French**. READMEs are in English.

---

## The signature

Every lesson carries two cards:

- 💬 **Le concept** — what the word means, who uses it, why it exists. Plain language, a concrete image.
- 🗄️ **Dans la donnée** — the objects, fields, events and calculations that represent it in a CRM or a warehouse. Real SQL, every time.

And one red thread, from the first lesson to the last: **most GTM numbers are conventions dressed up as facts.** Every metric, every stage, every score says who fixes its definition and what changes when it moves.

All twelve follow a single fictional company, **Kairo** — a B2B SaaS selling planning software to multi-site SMBs — from the moment it looks for its market to the day it industrialises. The numbers carry over from one course to the next; the characters too: Nadia (CEO), Tom (sales), Inès (growth), Léa (customer success, from course 8), Maud (RevOps, from course 9), and Rayan, the growth engineer — the reader. Module 4 of every course is *Deux histoires*: one thing that goes well at Kairo, one that goes wrong, with a timeline, a diagnosis and a three-step fix.

---

## The twelve courses

**Block A — The map (1 → 4).** What GTM is made of, who you sell to, how the journey is modelled, which numbers matter.

| # | Course | The one idea |
|---|--------|--------------|
| 1 | [Le GTM en une carte](./1.GTM/) | Five pieces, four motions — and the cost of copying a practice without copying its conditions |
| 2 | [L'ICP et la segmentation](./2.ICP/) | An ICP is a set of filters and a score, versioned, recalculated at every enrichment |
| 3 | [Le funnel et le cycle de vie](./3.Funnel/) | A stage is a fact you can write in a `WHERE`; a metric becomes false the day the measured person can redefine it |
| 4 | [Les métriques qui comptent](./4.Metriques/) | MRR, CAC, LTV, payback on gross margin, NRR — and the magic of the denominator |

**Block B — The motions (5 → 8).** How customers are acquired, sold to, and kept.

| # | Course | The one idea |
|---|--------|--------------|
| 5 | [L'outbound](./5.Outbound/) | The list *is* the channel; outgoing mail is infrastructure (SPF, DKIM, DMARC), not a marketing tool |
| 6 | [L'inbound et le PLG](./6.Inbound/) | Measure first; activation is found in cohorts; the person who implements an event does not define it |
| 7 | [Le cycle de vente](./7.Vente/) | Convince someone to defend you when you are not in the room — and MEDDIC is a schema, not a poster |
| 8 | [La rétention et l'expansion](./8.Retention/) | Churn is a ceiling, not a leak; a health score is a bet, and a bet is backtested before it is published |

**Block C — The machine (9 → 11).** What makes the numbers true, available and identical across teams.

| # | Course | The one idea |
|---|--------|--------------|
| 9 | [Le RevOps](./9.RevOps/) | The team owns the number, ops owns the definition; one fact, one author |
| 10 | [Le CRM comme base de données](./10.CRM/) | If a thing has dates, it is an object; remodel before the 500th row |
| 11 | [La donnée GTM](./11.DataGTM/) | An identifier is never the thing it identifies; no attribution model is true |

**Block D — The synthesis (12).**

| # | Course | The one idea |
|---|--------|--------------|
| 12 | [Growth engineering et IA](./12.GrowthEng/) | A growth engineer owns no number, only levers; a model proposes, a rule promotes; a guardrail is something the system makes impossible |

---

## Bridges to the other series

- Course 10 leans on [`LesBases/5.Webhooks`](../../LesBases/5.Webhooks/) for event-driven integrations.
- Course 11 hands over to [`Avancée/data-for-ai/`](../../Avanc%C3%A9e/data-for-ai/) — schema validation and anomaly detection are the same tools, with a CRM at the end.
- Course 12 hands over to [`LesBases/8.Agents`](../../LesBases/8.Agents/) and [`Avancée/dev-agentique/`](../../Avanc%C3%A9e/dev-agentique/) — function calling, MCP, and agent guardrails.

---

## The brief

[`cour_à_faire.md`](./cour_%C3%A0_faire.md) is the production brief the whole series was generated from: the signature, the format parameters, the plan of each course, and — at the bottom — the running state of the Kairo storyline, with every canonical figure and every notion already introduced, updated after each course so the next one could pick up exactly where the last left off.

Last updated: **September 2026**
