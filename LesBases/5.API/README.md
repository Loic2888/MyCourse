# { } APIs — Explained Simply

A short, standalone course on web APIs, written for absolute beginners. The stated goal: after reading it, a five-year-old could explain what an API is.

Open [`index.html`](./index.html) in Chrome or Firefox — no server, no build, no dependencies.

> Course content is in **French**, like every course in this repository.

---

## What makes this one different

Fifth entry in the *Explained Simply* series, and the **first of the technical building blocks**. It sits deliberately before [`../6.Webhooks/`](../6.Webhooks/): a webhook is an API call arriving in the other direction, and MCP, RAG and Agents all assume this vocabulary. Same light format — 12 short lessons, roughly 50 minutes end to end.

It is built on one image, stated in Lesson 1 and never abandoned:

> **An API is the waiter at a restaurant. You don't walk into the kitchen — you ask, and a plate arrives.**

From that single picture the course derives everything else: why the kitchen stays closed (security, abstraction, decoupling), why the waiter only knows four sentences (the HTTP verbs), why he answers with a number (status codes), and why the wristband he hands you must never be left on the shop window (API keys).

Every lesson follows the series' two-card pattern:

- 🧸 **Version 5 ans** — the idea told as a story (the waiter, the envelope, the theme-park wristband, calling grandma)
- 🔧 **Version grande personne** — the same idea in real technical terms, right underneath

It adds two visual devices of its own. The **request/response pair** — the same exchange shown side by side, coral for what leaves, green for what comes back — appears in seven lessons and is the course's signature. The **URL decomposition** colour-codes each part of an address (scheme · host · path · query) with its own legend, so that any documentation page becomes readable.

---

## Contents

| Module | Lessons |
|--------|---------|
| **1 — What is it?** | The waiter at the restaurant · Why you don't walk into the kitchen (security, abstraction, the contract) · The address and the question: an URL taken apart, path vs. query parameters · The vocabulary in 6 words, and JSON in one minute |
| **2 — How it works** | The 4 verbs, and the two words that explain them: *safe* and *idempotent* · Inside the envelope: headers, body, and the same request in curl / JavaScript / Python · The answer and its codes — the 13 worth knowing, and why 4xx is your fault and 5xx is theirs · Showing your wristband: API keys, tokens, and the proxy pattern |
| **3 — In practice** | What actually breaks: rate limits, pagination, timeouts and retries, idempotency keys, versioning — plus caching as the fix for half of them · API, webhook, MCP: who calls whom (and REST vs. GraphQL vs. gRPC vs. SOAP in four lines) |
| **4 — Two stories** | Sam's food truck (a full integration, step by step, with the arithmetic that justifies the cache) · Nora's shop (an exposed API key, a six-day incident, a €4,180 bill — diagnosed and fixed) |

The two final lessons are fully worked fictional case studies: real payloads, real handler code, a real incident with its timeline, diagnosis, and three-part fix.

---

## The spine of the course

**The expensive API bugs are the ones that return `200 OK`.** That claim is stated in Lesson 9 and paid off in Lesson 12. A page that shows an error gets fixed within the hour; a paginated response silently truncated at 100 items made Nora under-count her shipments by 70% for eight months, with nothing anywhere in her system able to tell her. Every "what breaks in production" item in Module 3 is chosen for that property — rate limits, missing timeouts, replayed POSTs and renamed fields all fail quietly first.

**A secret cannot be hidden in a browser.** Lesson 8 states it, Lesson 12 demonstrates it, and the course refuses the tempting middle ground explicitly: obfuscating, splitting or base64-encoding a key changes nothing, because the decoding code ships alongside it. The only architecture presented is the proxy — the key lives on your own server, which also gets filtering, rate limiting and caching for free.

**Hiding the key is not the same as locking the door.** Nora's fix includes an ownership check in the middle of the handler, and the course pauses on it: without that check she would have protected her key while leaving every customer's parcel tracking open to everyone. That distinction is the hinge to [`../10.Auth/`](../10.Auth/).

The course also carries the series' AI thread: an agent cannot click a button ([`../4.CLI/`](../4.CLI/)) but it can write an HTTP request, which is why an API is the surface through which a model acts on the world — and why, behind almost every MCP tool ([`../7.MCP/`](../7.MCP/)), there is an ordinary API.

---

## Takeaways

Ends with an 11-point production checklist covering what actually bites: the first call made with `curl` before any code, keys in environment variables with minimum scope, an explicit timeout on every call, retries on `429`/`5xx` but never on `4xx`, reading `has_more` / `next_cursor` instead of assuming a complete list, idempotency keys on anything that costs money, caching, checking the response body and not just the status code, logging the `request_id`, alerting on failures *and* on quota consumption, and degrading gracefully when the upstream API is down.

---

## Design

| | |
|---|---|
| Palette | Counter violet `#2E2452` · Request coral `#F0544F` · Response green `#16A97B` · Key amber `#F5A524` |
| Typography | Space Grotesk (headings) · Rubik (body) |
| Signature | The paired "5-year-old / grown-up" cards, the two-column request/response exchange, and the colour-coded URL decomposition |

Progress is tracked in `localStorage`: lessons check themselves off as you scroll past them.
