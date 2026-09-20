# 🗺️ Le Go-To-Market en une carte

First course in the *LeGTM* series. A short, standalone course on what a go-to-market actually is — the five pieces, the four motions, and how to tell that yours isn't working.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## Who it's for

Someone who builds the machine rather than runs it: a growth engineer, an ops person, a technical founder. It assumes you can read a database and have never needed to know what an MQL is.

That assumption shapes the whole series. Every lesson carries two cards:

- 💬 **Le concept** — what the term means, who uses it, why it exists
- 🗄️ **Dans la donnée** — the objects, fields, events and SQL that represent it in a real CRM

The running thread: **most GTM numbers are conventions dressed up as facts.** Someone chose where the line falls, and that someone had an interest. The course keeps pointing at who.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — De quoi on parle** | What a GTM is for · The five pieces (segment, offer, channel, motion, price) · The vocabulary in six words · Why GTM isn't marketing |
| **2 — Comment on va au marché** | The four motions · Why average contract value decides the motion · Why you only pick one · The sales cycle as a constraint |
| **3 — Est-ce que ça marche** | Product-market fit vs go-to-market fit · The 7 warning signs |
| **4 — Deux histoires** | Kairo finds its motion · Kairo copies the wrong playbook |

Twelve lessons, roughly 45 minutes end to end. Light by design — it trades exhaustiveness for clarity.

---

## The two stories

Module 4 follows **Kairo**, a fictional B2B SaaS selling scheduling software to companies of 20–200 people, at €400/month. Kairo recurs across all twelve courses in the series, so the stories build rather than reset.

- **Lesson 11** — Kairo is about to hire three field reps. A back-of-envelope calculation kills the idea, and eleven existing customers turn out to contain the answer. Eight months later: 68 customers, €1,150 CAC, 3.5-month payback.
- **Lesson 12** — Eighteen months on, Kairo copies the outbound playbook of a company with a €60k average contract. Kairo's is €4,800. Seven months, four deals, €36,750 CAC — with a full timeline, a three-point diagnosis, and the three-stage fix.

The second story's real lesson: nobody was stupid. The article was honest, the hires were competent. The whole mistake sits in one number that was read without being seen.

---

## Takeaways

Ends on a 12-point checklist for auditing any go-to-market — your own, a client's, or one you're being asked to join. Among them: know your ACV as a median and not just a mean; measure the sales cycle on lost deals too; segment retention by acquisition channel; put salaries in the CAC; and before copying anyone's playbook, compare the contract values — past a factor of 3, the motion doesn't transfer.

---

## Design

| | |
|---|---|
| Palette | Map ink `#0E2F2A` · Paper `#F3F5F1` · Road yellow `#F0A202` · Water blue `#2A7F9E` · Contour green `#8FAF9F` |
| Typography | Archivo (display, signage-like) · Instrument Sans (body) · IBM Plex Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards, with real SQL in the dark ones. ASCII maps on ink panels |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
