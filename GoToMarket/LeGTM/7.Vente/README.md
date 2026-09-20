# 🤝 Le cycle de vente

Seventh course in the *LeGTM* series. What happens between a lead and a signature — and why almost all of it happens where you cannot see it.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build.

> Course content is in **French**, like every course in this repository.

---

## What this one argues

B2B selling is not an exercise in face-to-face persuasion. It is **the art of convincing someone to defend you when you are not in the room** — because between every visible meeting there are three internal ones you will never attend. Everything else in the cycle is logistics around that fact.

Which is why qualification frameworks — BANT, MEDDIC, SPICED — are not sales folklore. For a growth engineer they are **data schemas**. A framework that lives in a training deck has no measurable effect; the day `champion_contact_id` becomes a `NOT NULL` requirement for stage 4, it becomes real. The sales director can buy the training. Only ops can make the field blocking.

Like every course in the series, each lesson carries two cards: 💬 **Le concept** and 🗄️ **Dans la donnée**.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — Ce qui se passe vraiment** | From lead to signature · Discovery · The demo · Negotiation and closing |
| **2 — Qualifier** | BANT, MEDDIC, SPICED · MEDDIC as CRM fields · Opportunity stages · The forecast and its lies |
| **3 — Les limites** | Short cycles and long cycles · The no-decision |
| **4 — Deux histoires** | The pipeline cut in half · The deal at 80% |

Twelve lessons, roughly 45 minutes.

---

## Five ideas worth the detour

**Your activity is not progress.** Ten follow-ups are not ten activities — they are *one silence*. Hence a column that most CRMs lack: `sens` on the activity table, inbound or outbound. One query then produces the list no sales director wants to see: deals in the forecast, at an advanced stage, with no sign of life from the client in six weeks.

**A stage's exit criterion must be a fact on the client's side, never an action on yours.** "Proposal sent" is something a rep controls by pressing a button, so it proves nothing. "Proposal requested, received, and a review meeting booked with the economic buyer" is something only the client can produce. In an instance nobody has cleaned, about half the stages fail this test.

**Probability must be derived, never typed.** Not because reps are untrustworthy — because they are structurally optimistic in a way that is honest. They attended the enthusiastic meeting; they did not attend the six internal ones where the project slid behind three others. Removing the field isn't distrust, it's declining to ask for information nobody can have.

**A weighted forecast is statistically meaningless on small numbers.** Twelve deals at 60% do not return 60% each — each returns 100% or 0%. The course works the distribution through: a one-in-three chance of landing below €180k on a €216k forecast, with no one at fault. Under fifty deals a quarter, a point forecast is false precision; what you present is a range.

**A 10% discount costs 13.9% of contribution**, because variable cost doesn't fall with price — and it adds a full month to payback. The right question is never "how much can I discount", it is **"in exchange for what"**.

---

## The two stories

- **Lesson 11** — Kairo now has two acquisition engines and four reps, and a forecast that has missed by more than 30% for three straight quarters. Rayan doesn't propose a methodology; he runs three queries. 62 of 180 open opportunities have had no inbound activity in three weeks, and they carry €710k of the pipeline. Stage 4 displays 60% and is worth 31%. 71% of losses are logged as "lost — price"; reading forty of them by hand, twelve actually were. On migration day the announced pipeline falls from €2.1M to €1.15M overnight, and the line that unblocks the room is *"we didn't lose €950,000 of pipeline — we just found out we never had it."* Two quarters later the gap is −5% and −6%. The real win isn't the win rate: it's the **median time to disqualification, 94 days → 21**.
- **Lesson 12** — One deal, the quarter before. Groupe Vervain, eleven nurseries, €34,000 of expected ACV, perfect fit score. Julien arrives through the multi-site page built in course 6, demos to six people, and says "that's exactly what we need." Tom moves it to stage 5, types **80%** by hand, and books it in the forecast. Week 8: *"looks good to me, I'll get it approved"* — a sentence that says he is not the decision-maker and that the approval will happen without you, and which nobody hears because the mood is too good to risk a cooling question. Then 31 outbound activities against 4 inbound ones, all from Julien. Week 17: payroll overhaul, tooling budget frozen, no date. Logged as "lost — price", which is false and will later feed a pricing discussion.

Three findings: Julien was a **supporter, not a champion** — he never once acted in Kairo's absence; the economic buyer never existed in the CRM; and "they're opening two sites next year" is not a compelling event. And it wasn't isolated — four opportunities with the identical profile, €112,000 of forecast, all four ending in no-decision. **Not four mistakes: one defect, four times.**

The closing question: what signal, available in week 5, contradicted the 80%? The count of distinct contacts having produced an *inbound* activity: one. Six people attended the demo, all invited by Julien, none ever wrote again. A deal where every relationship runs through one person is not an advanced deal, it is a **single point of failure** — and that is a `count(distinct …)`, not an intuition.

---

## Takeaways

An 18-point checklist, the first seven being prerequisites. Among them: `sens` on activities, the decision-maker as a foreign key rather than free text, `champion_teste_le` (a champion is tested, not declared), at most four blocking fields typed to resist lazy filling, an `historique_stages` table without which real probability cannot be computed, `nb_reports_date` incremented by trigger — the best loss predictor you will ever get for free — and loss reasons that separate a real loss from a no-decision.

---

## Design

| | |
|---|---|
| Palette | Wine ink `#3B1D26` · Paper `#F4F1F0` · Gold `#F5C518` · Periwinkle `#8DA9F0` · Mauve `#B59BA3` |
| Typography | Sora (display) · Work Sans (body) · Azeret Mono (data cards) |
| Signature | The paired 💬 light / 🗄️ dark cards · the `.grille` block — each MEDDIC letter reduced to a field, a type and a blocking stage · the `.stage` card, shown once wrong and once right · the two-column ASCII of a cycle seen from both sides |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
