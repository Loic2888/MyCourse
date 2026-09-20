# 📡 L'outbound

Fifth course in the *LeGTM* series, and the first of the motions block. Writing to people who never asked to hear from you — the mechanics, and then the part that actually decides the outcome: the sending infrastructure.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

Outbound is the only motion where **you choose exactly who you talk to** — and the only one where a technical detail in a DNS record can nullify everything else. So the course gives the mechanics in module 1 and then spends module 2 on SPF, DKIM, DMARC, warm-up, domain separation and volume ceilings, because a perfect sequence that doesn't arrive is worth nothing.

The economic idea underneath: **the list is a stock you consume, not a tap you open.** Every account touched is out of play for six to twelve months whether it replied or not. If your ICP yields 6,200 accounts, that isn't a strategic abstraction — it's the exact number of rounds you have.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — La mécanique** | Going to get the customer · The list, the message, the sequence · Multichannel · Sequence metrics |
| **2 — Le vrai travail** | Personalisation at scale and its ceiling · The enrichment waterfall · Proving who you are (SPF/DKIM/DMARC) · Reputation (warm-up, domains, volumes) |
| **3 — Les limites** | Why 95% of outbound fails · Outbound vs inbound, and when outbound makes no sense |
| **4 — Deux histoires** | The sequence that converted · The burnt domain |

Twelve lessons, roughly 45 minutes.

---

## Three ideas worth the detour

**The weighting is the inverse of where teams spend their time.** List ≈ 50% of the result, message ≈ 35%, sequence ≈ 15% — and people spend three days on subject lines and twenty minutes on the list. No message rescues a bad list.

**Open rate no longer means much.** Privacy protections preload tracking pixels server-side, so 20–60% of your "opens" are machines. The metric that actually matters is the **complaint rate** — the others measure performance, that one measures survival. Past 0.3%, you lose the domain.

**Deliverability is a production concern, not a marketing setting.** DKIM missing on a third-party tool is the single most common failure precisely *because nothing breaks*: the tool sends, reports opens, and the messages go out signed by nobody. The course includes real annotated DNS records and the three `dig` commands to check your own domain in two minutes.

---

## The two stories

- **Lesson 11** — Post-crisis, Kairo needs growth that doesn't depend on ad spend. 5,100 untouched accounts, and Rayan's blackboard calculation: at 4% reply, that's 204 conversations, and a bad message burns the whole list for a year. So: six weeks of warm-up on two separate domains *before* anything is sent, then three messages tested on 100 accounts each. Generic scores 1.3%, the multi-site angle 6.8%, the trigger-based one 11.4% — a factor of five on the same list. The unexpected payoff: the angle validated cold gets reinjected into the website and adds four points to landing-page conversion.
- **Lesson 12** — A flashback that explains why Rayan held the line on those six weeks. Eighteen months earlier, Kairo plugged a sequencing tool into `kairo.fr` — the domain that sends invoices. SPF existed, DKIM didn't, DMARC was `p=none` so no reports were ever generated. Open rate fell for three weeks and was blamed on the copy. Then support took a call about a missing invoice. It wasn't the campaign that died; it was **all of the company's email**. Two customers lost, €11,000 unpaid, four months to rebuild reputation.

The closing question: which single metric, shown from day one, would have made it obvious in 48 hours? Not open rate — that's computed on *delivered* messages and is structurally incapable of revealing the problem.

---

## Takeaways

A 16-point checklist whose first seven items are pre-flight: prospecting on a separate domain, SPF under the 10-lookup limit, DKIM on every sending tool, DMARC with a monitored `rua`, six weeks of warm-up, 30–50 cold messages per mailbox per day, and addresses verified rather than merely enriched. Then the operational ones: keep 30% of the list in reserve, test before scaling, one contact per account at a time, and monitor transactional deliverability separately — because an undelivered invoice makes no noise, it just doesn't get paid.

---

## Design

| | |
|---|---|
| Palette | Plum ink `#2A1B33` · Paper `#F6F3F5` · Olive signal `#A9C23F` · Deep rose `#C2557A` · Mauve `#A697AD` |
| Typography | Manrope (display) · Rubik (body) · Space Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.dns` card — real DNS records annotated line by line · the `.seq` card for sequence steps · ASCII waterfall and weighting bars |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
