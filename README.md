# MyCourse

A personal collection of courses I built for myself and worked through myself.

They sit at different levels — some assume nothing at all, others assume you already write code for a living. What they have in common is the format: **one standalone HTML file per course**, opened directly in the browser. No server, no install, no build step.

> **Note:** All course content is written in **French**. READMEs are in English.

---

## How it works

Open the course's HTML file in Chrome or Firefox. That's the whole setup.

Every course includes:
- Sidebar navigation with modules and lessons
- Progress tracking saved in your browser (`localStorage`)
- Syntax-highlighted code examples
- Pitfall callouts and exercises
- A production checklist at the end
- Mobile-friendly layout

---

## The three levels

### 🧩 [`LesBases/`](./LesBases/) — the foundations, from zero

Ten deliberately light courses, each explaining a single concept with the stated goal that you could explain it back to a five-year-old afterwards. Every lesson pairs a plain-language story with its technical equivalent, and ends on two worked fictional case studies — one that goes well, one that goes wrong. Twelve lessons each, one sitting apiece. Folder numbers are the reading order.

| # | Course | What it covers |
|---|--------|----------------|
| 1 | [AI](./LesBases/1.AI/) | How a language model actually works — and why it invents with confidence |
| 2 | [Tokens & Context](./LesBases/2.Tokens/) | What the model reads, and what it costs |
| 3 | [Talking to AI](./LesBases/3.Prompt/) | Writing prompts that work, and when rewriting won't help |
| 4 | [Terminal & CLIs](./LesBases/4.CLI/) | An AI can't click a button, but it can write a command |
| 5 | [APIs](./LesBases/5.API/) | The waiter, not the kitchen — and why the costly bugs return `200 OK` |
| 6 | [Webhooks](./LesBases/6.Webhooks/) | How systems wake each other up — and why duplicates are the hard part |
| 7 | [MCP](./LesBases/7.MCP/) | The Model Context Protocol as a universal plug |
| 8 | [RAG](./LesBases/8.RAG/) | Retrieval as a librarian — and why refusing to answer must be built |
| 9 | [AI Agents](./LesBases/9.Agents/) | The recipe vs. the cook: the loop, the tools, the brakes |
| 10 | [Authentication](./LesBases/10.Auth/) | Who you are vs. what you may do |

**Two paths.** Courses 1–3 need no technical background whatsoever. Course 4 is the bridge — not a dev course, but the one that explains how an AI actually acts on the world. If you build things, carry on with 5 → 6 → 7 → 8 → 9 → 10, in the order each one leans on the last.

---

### 🚀 [`Avancée/`](./Avancée/) — the deep end

Hands-on courses for people who already code, on the two areas I needed properly rather than approximately. Real code throughout, production patterns, and the failure modes that only show up at scale.

**[Agentic AI Development](./Avanc%C3%A9e/dev-agentique/)** — four courses on building and securing AI agents in production.

| Course | What it covers |
|--------|----------------|
| [Agent Orchestration Frameworks](./Avanc%C3%A9e/dev-agentique/frameworks-orchestration-agents/) | LangGraph, LangChain, AutoGen — agent loops and multi-agent architectures |
| [Tools, Function Calling & MCP](./Avanc%C3%A9e/dev-agentique/outils-function-calling-mcp/) | LLM tool use from first principles, building MCP servers (Python & TypeScript) |
| [RAG & Agent Memory](./Avanc%C3%A9e/dev-agentique/rag-memoire-agents/) | Vector stores, ChromaDB, hybrid retrieval, agentic RAG, persistent memory |
| [Security & Guardrails](./Avanc%C3%A9e/dev-agentique/securite-guardrails-agents/) | Prompt injection, LlamaGuard, NeMo, red-teaming, EU AI Act |

**[Data for AI](./Avanc%C3%A9e/data-for-ai/)** — a 25-course curriculum on preparing data for AI systems, in seven progressive blocks: data foundations (SQL, Python, statistics), classic cleaning, data prep for RAG, unstructured data, agent-ready data, fine-tuning datasets, and production tooling. Start at block 1 and work forward, or jump to the block you need.

→ See [`Avancée/data-for-ai/README.md`](./Avanc%C3%A9e/data-for-ai/README.md) for the full list of the 25 courses.

---

### 🧭 [`GoToMarket/`](./GoToMarket/) — the business side, for engineers

**[LeGTM](./GoToMarket/LeGTM/)** — twelve courses on go-to-market, in the `LesBases` format (twelve lessons, four modules, one sitting each), written for someone who codes and needs to understand what marketing, sales and customer success actually measure. Every lesson pairs the concept with its representation in a CRM or a warehouse, in real SQL, and the whole series follows one fictional company from finding its market to industrialising its revenue machine.

| Block | Courses |
|-------|---------|
| The map | GTM in one map · ICP and segmentation · Funnel and lifecycle · The metrics that matter |
| The motions | Outbound · Inbound and PLG · The sales cycle · Retention and expansion |
| The machine | RevOps · The CRM as a database · GTM data |
| The synthesis | Growth engineering and AI |

→ See [`GoToMarket/LeGTM/README.md`](./GoToMarket/LeGTM/README.md) for the full list and the red thread.

**[Becoming a Cargo expert](./GoToMarket/ExpertCargo/)** — a six-month learning plan: go-to-market basics, Cargo concepts, four phases with checklists, practice projects, n8n and Clay comparisons, glossary.

---

### 📦 [`FormationOutils/`](./FormationOutils/) — short courses on specific tools

Lighter than the series above: one standalone course per tool actually in use, rather than a broad conceptual series. Same technical format (single HTML file, sidebar, progress tracking), shorter (single course, no multi-course narrative).

| # | Course | What it covers |
|---|--------|-----------------|
| 1 | [Cargo](./FormationOutils/1.Cargo/) — GTM as Code | An AI-agent-operated GTM infrastructure platform: unified system of record, Plays, Agents & Tools, Territories, versioned context |

---

## How courses are generated

Each course is produced by a custom `create-course` skill I built in Claude Code, which maps the subject into modules and lessons, picks a visual identity for the topic, writes each lesson in depth, and assembles it all into a single self-contained HTML file.

Last updated: **September 2026**
