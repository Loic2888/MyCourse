# 📦 Cargo — GTM as Code

First course in the *FormationOutils* series: short, standalone lessons on specific tools, rather than broad conceptual series like `LesBases/` or `GoToMarket/LeGTM/`. This one covers [Cargo](https://www.getcargo.ai/) — an AI-agent-operated go-to-market infrastructure platform.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

Cargo positions itself as "the layer AI agents will use" to run go-to-market strategy — often described as "n8n for GTM." That comparison is true for one slice of what it does (orchestration) and incomplete for the rest: Cargo bundles a unified GTM system of record, native AI agents, and a "GTM as Code" layer that treats business logic (ICP, playbooks, routing rules) as versioned, testable, deployable artifacts — the same transformation Infrastructure as Code brought to server configuration.

The course is built around one running idea: **most GTM logic today lives nowhere in particular** — scattered across a CRM field, a no-code scenario, a spreadsheet and someone's memory — with no version that has final authority. Every lesson ties back to what changes once that logic has an actual home.

Two-card signature, adapted for a single-tool course:

- 💬 **Le concept** — the underlying idea, independent of Cargo specifically
- 📦 **Dans Cargo** — how the concept shows up concretely in the product (illustrative, simplified config — not a capture of the real syntax, flagged explicitly in the course)

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Comprendre Cargo** | The problem: GTM logic scattered across tools · "GTM as Code" (the Infra-as-Code parallel) · Cargo vs. n8n / Zapier / Make / Clay |
| **2 — Le vocabulaire et les briques** | The unified system of record · Plays (reactive workflows) · AI Agents & Tools · Territories & Apps |
| **3 — En pratique** | Versioned context (ICP/playbooks as diffable artifacts) · Pricing (credit model) and a first Play, step by step |

Nine lessons, roughly 35 minutes.

---

## Honesty note

This course is written from Cargo's public marketing site (getcargo.ai, checked September 2026), not from hands-on product access or official docs. Config examples (the "manifest" and "Play" cards) are explicitly labelled as simplified, illustrative representations of the GTM-as-code idea — not the actual product syntax, which may differ and will evolve. Pricing figures beyond the free credit pack are deliberately left unstated; the closing checklist tells the reader to verify current pricing on the official page rather than trust this course for exact numbers.

---

## Bridges to the other series

- Lesson 5 (Plays) leans on [`LesBases/5.Webhooks`](../../LesBases/5.Webhooks/) — same event-driven principle, applied to GTM objects.
- Lesson 6 (Agents & Tools) leans on [`LesBases/8.Agents`](../../LesBases/8.Agents/) for the judgment-vs-script distinction and why verification matters.
- The closing callout points to [`GoToMarket/LeGTM`](../../GoToMarket/LeGTM/) for readers who want the GTM fundamentals independent of any one tool.

---

## Design

| | |
|---|---|
| Palette | Cale navy `#0F1B2E` · Container orange `#E8622C` · Manifeste paper `#F3EFE4` · Signal teal `#2FA6A6` · Steel grey `#8B95A5` |
| Typography | Space Grotesk (display) · Inter (body) · IBM Plex Mono (code/data) |
| Signature | The paired 💬 concept / 📦 "Dans Cargo" cards · the `.tag` manifest card (a dashed, stamped shipping-label look for versioned config) · the `.play` card for trigger → condition → action workflows |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
