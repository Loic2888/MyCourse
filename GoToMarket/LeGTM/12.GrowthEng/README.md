# ⚙️ Growth engineering et IA

Twelfth and last course in the *LeGTM* series — the synthesis. It looks at the job of the person who built everything that came before: how a lever is chosen, how it is built without breaking anything, what language models change in a go-to-market machine, and what they do not change.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

A growth engineer owns no number. They build **levers** — the parts of the machine that multiply a team's effort — inside a frame that ops owns (course 9), and they are judged on metrics someone else carries. That is uncomfortable, and it is what protects them from Goodhart: they have nothing to gain from redefining a metric.

The second argument is about AI, and it carries the red thread of *LesBases* into the GTM: **the model does not know that it does not know.** A language model produces a proposal, not a fact. An agent that writes into a CRM is an automation like any other — registry, cap, kill switch, log, shadow mode — no exception because it writes well. And a guardrail that depends on someone remembering it is not a guardrail: a guardrail is something the system makes impossible.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**. This course bridges explicitly to [`LesBases/8.Agents`](../../../LesBases/8.Agents/index.html) and to [`Avancée/dev-agentique/`](../../../Avanc%C3%A9e/dev-agentique/README.md) — function calling and MCP, and agent guardrails.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Le métier** | What a growth engineer does · Experimentation · Automating without breaking · Where the lever is |
| **2 — Le stack** | The warehouse at the centre · Scraping and APIs · AI in the GTM · What AI does badly |
| **3 — Les limites** | When not to automate · Automation debt |
| **4 — Deux histoires** | Three tools, one pipeline · Four hundred absurd emails |

Twelve lessons, roughly 45 minutes.

---

## Five ideas worth the detour

**The biggest lever is almost always a measurement, a definition or a delay — rarely a feature.** The "+5 points" table on Kairo's funnel says where to look: trial activation and inbound response delay are worth more than anything the sales team asks for, and half a point of monthly churn is worth as much as all the rest *and* raises the ceiling from course 8 by 2,500 customers. Between two levers of equal value, take the one with the lowest cost of behavioural change for the team.

**Small numbers make most B2B experiments impossible, and that is information.** Detecting 13 % → 15 % trial conversion at Kairo's volume needs about 9,000 trials per arm — over four years. So: test bigger effects, measure earlier (activation at 14 days, detectable in eight weeks), or accept a temporal control and say so in the levers register's `mode_preuve` column. Assignment by hash, result read at the pre-written end date and never before.

**Every automation gets a card** — the `.garde` component: trigger, writes to, idempotence, cap, kill switch, log, "what it doesn't do". The cap lives in configuration, read on every run: a job that sends 20 emails a day and finds 400 queued has not found 400 good prospects, it has found a bug. Shadow mode first, always. An automation writes only to a table or field of which it is the sole author.

**The iPaaS transports, the warehouse computes, the CRM computes nothing.** Four schemas — `raw`, `stg`, `mart`, `push` — and the `push` view is the exact list of what may go back to the CRM: read-only `kr_*` fields with a date. n8n keeps the event glue with no logic; anything that joins two sources or applies a registry definition lives in `mart`, in SQL, in a repo, readable by ops.

**A model proposes; a rule promotes.** One `propositions_llm` table for every use — extraction, classification, call summaries, drafts — with confidence, source URL and prompt version. Automatic promotion is a join on `evaluations`: a task whose precision has not been measured on a gold set promotes nothing. Calibration by confidence bucket shows why: at an announced 0.7, Kairo's extractor was right half the time. Seven things the model does badly, each with a guardrail in the data, not in the prompt.

---

## The two stories

- **Lesson 11** — After course 11, Kairo's machine runs on three tools bought at three different times — an enrichment waterfall orchestrator, an iPaaS plan with 47 scenarios, a CRM scoring-and-routing add-on — €1,850 a month and three copies of the rules that Maud cannot read in any registry; the fit score has diverged from its definition twice. The lever is not the money, it is *one place for the rules*. Six SQL models in the warehouse, versioned with course 9's changelog: ingestion, normalisation, enrichment in the *measured* cascade order, the score as the registry line itself, signals and routing, push. n8n stays for six event flows. Four weeks of shadow with a nightly comparison (96 % score agreement, 100 % routing, coverage 61 % → 70 % from reordering the cascade, one timezone bug caught before cutover), the three tools kept a month as rollback insurance. €22,200 → ~€4,000 a year, one place where a rule lives instead of four, 11 of 12 automations with a metric, readers and executions. The closing question — why keep n8n? — is course 11's build-vs-buy applied to tools: building is decided per function, not by principle.
- **Lesson 12** — Four months earlier. Nadia sees an "AI SDR" demo; Inès signs a trial; the agent gets write access to contacts and sequences and a mailbox on the prospecting domain. Friday, 16:40, autonomous mode, the daily cap left blank. Saturday 6–9 a.m.: 1,000 accounts processed. For 38 % the agent finds no recent fact and, trained by its examples to open with one, produces one anyway — "I saw you just opened a site in Nantes". It also bypasses the routing and the sequence trigger: 62 existing customers, 14 opposed contacts, 27 personal addresses. **412 emails** from a mailbox capped at 40 a day. Monday: nine replies, none good; complaint rate 0.9 % against course 5's 0.3 % survival threshold; the prospecting domain degraded, three weeks of warm-up lost; the only kill switch is revoking an API key. And a sentence that cannot be costed: *"Kairo wrote to me that I was opening a site in Nantes. I have never had a site in Nantes. What else do you have wrong about me?"*

The fix: the agent becomes a drafter with read-only access, writing to `propositions_llm` with the fact and its URL (a draft without a URL is rejected by a constraint, not an instruction); a single `v_contactables` view that every sender — sequencer, n8n, agent, script — must read; a 200-case gold set, 61 % verifiable facts on v1, 94 % after adding a "nothing found → generic message" path; two weeks of shadow; a cap in configuration; a human validating in batches. The closing question — which guardrail held that Saturday? — is course 5's separation of domains by use: invoices kept flowing because the agent never had access to the transactional domain. It held because it was structural.

---

## Takeaways

An 18-point checklist: the levers register with a proof mode, a one-sentence hypothesis with end date and abandon threshold written before, the "+5 points" calculation, building inside ops' frame, the automation card with cap and kill switch, shadow mode with a numeric comparison, single-author writes, the four warehouse schemas, iPaaS-transports-warehouse-computes, the `push` view as the contract, API-before-structured-before-HTML with a weekly canary, LLM outputs as proposals with source and prompt version, gold sets and calibrated promotion thresholds, no fact without a source, guardrails in the data, the five readiness checks before going active, automation debt measured and paid down one pause at a time, and nothing irreversible on a Friday.

---

## Design

| | |
|---|---|
| Palette | Dark green ink `#0E2F2A` — the same ink as course 1, as a bookend · Paper `#F1F4F2` · Pink `#FF5C8A` · Sand `#E6D3A3` · Sage `#8FA9A3` |
| Typography | Syne (display) · Be Vietnam Pro (body) · Spline Sans Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.garde` card — an automation's trigger, writes, cap, kill switch, log and "what it doesn't do", shown for a signal job and twice for the SDR agent, as plugged in and as kept · the `.levier` register block · the stack ASCII with its four layers |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
