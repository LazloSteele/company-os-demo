# Decision-capture & routing landscape — where the PoC lands

Research ticket: [issue #3](https://github.com/LazloSteele/company-os-demo/issues/3) (part of #1).
Investigated against primary sources (vendor docs, official product pages, first-party
Microsoft Learn docs). Date: 2026-07-16.

**PoC in one line:** a *pipe, not a place* — it CAPTURES a decision (e.g. from a meeting),
uses an LLM to INFER which departments the decision impacts, PINGS those departments to be
aware / weigh in, and WRITES the resolved decision as a durable record. The pain: decisions
made in meetings silently change things for other departments who never learn about them or
get to weigh in.

The question this file answers: does that whitespace actually exist next to Glean and the
Microsoft stack Nexpower already owns?

---

## Q1 — What Glean does and does NOT do, specifically around *decisions*

**What Glean is.** Glean is a "Work AI" platform whose three pillars are **Search**,
**Assistant**, and **Agents**, all built on a permissions-aware index / knowledge graph over
your connected enterprise apps (100+ connectors).
- Product overview lists exactly those three capabilities — "Find what you need, wherever it
  lives at work" (Search), "A personalized expert by your side" (Assistant), "Automate your
  work simply using natural language" (Agents). <https://www.glean.com/product/overview>
- It is fundamentally retrieval/RAG: "Using Glean's powerful search and RAG technology to
  retrieve the most relevant, up-to-date information, Glean's AI assistant generates highly
  personalized answers based on your company's unique enterprise knowledge graph … fully
  referenceable back to source documentation." <https://www.glean.com/product/assistant>
- Glean itself frames the whole platform as answering questions and grounding answers in
  company knowledge: "connects and understands all your enterprise data, to generate trusted
  answers and automate work grounded in company knowledge." <https://www.glean.com/product/overview>

**Is Glean proactive at all?** Yes, but the proactivity is a *personal* activity feed, not
org-wide decision routing. The Assistant page describes "proactive suggestions on what needs
attention," "personalized activity cards **based on your work**," spotting "updates, blockers,
and shifting priorities" — all scoped to the individual user's own work, helping *them* "take
the right next step before you ask." <https://www.glean.com/product/assistant> This is a
smarter inbox/briefing for me, not "a decision was just made that affects Finance, so ping
Finance to weigh in."

**Can Glean Agents technically be wired to notify?** Partly — and this is the honest nuance.
Glean Agents are **reusable workflows the customer builds**, each starting with a trigger:
- Trigger types are **chat message**, **input form**, and **content** triggers; a content
  trigger "run[s] automatically when something changes in a connected tool," passing the
  changed content in as trigger input. <https://docs.glean.com/agents/concepts/triggers>
- Agents can call **Actions** — "concrete tasks like reading data, writing to data sources,
  drafting content, or updating external systems." <https://docs.glean.com/agents/actions/introduction-to-actions>

So a customer *could hand-build* an agent that watches a source and writes somewhere. But note
what that means: it is not a shipped product for this job — it is a DIY assembly the customer
authors, with no built-in notion of "a decision," no cross-department impact model, and no
routing/weigh-in workflow. Glean's catalog is Search + Assistant + a build-your-own agent
platform; there is **no productized decision-capture, cross-department impact inference, or
notify-to-weigh-in surface** in it.

**Bottom line on Q1.** The gap is real. Glean is best-in-class at *the place* — pull-based
search/RAG/assistant over knowledge that already exists, retrieved when a user asks (or served
as a personal feed). Nothing in Glean's product surface **captures a decision as a first-class
record, infers which departments it silently impacts, or pushes a weigh-in request to those
departments before the decision hardens.** That is a *push, cross-org, pre-record* motion;
Glean is *pull, personal, post-hoc*. Owning Glean does not close this gap.

---

## Q2 — Existing decision-capture / decision-log / notification patterns, incl. Microsoft-native

### a) Architecture Decision Records (ADRs) — the state of the art for *durable decision records*
- An ADR "captures a single architecture decision and its rationale; the collection of ADRs …
  constitute its **decision log**." Minimum content: **context, decision, consequences**, ideally
  the alternatives considered. <https://adr.github.io/> and
  <https://martinfowler.com/bliki/ArchitectureDecisionRecord.html>
- Microsoft and AWS both endorse the pattern as prescriptive guidance:
  <https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record>
  and <https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html>
- **What ADRs give the PoC:** the record schema — capturing *why* (context + consequences), not
  just *what*, in lightweight markdown, numbered, diffable. This is the proven shape of the
  "resolved decision record" the pipe writes.
- **What ADRs miss:** they are a manual documentation discipline for *engineering* decisions,
  stored in the code repo. No capture from meetings, no impact inference, no notification, no
  cross-functional (Finance/Legal/Ops) reach. They assume a human already decided to write one.

### b) Microsoft-native meeting-to-decision: Teams / Copilot intelligent recap
This is the closest incumbent and the most important to position against.
- Teams **intelligent recap** / Copilot "provides a detailed recap containing summaries,
  **decisions**, and **action items**," plus AI notes, chapters, speakers, and recommended
  tasks. <https://learn.microsoft.com/en-us/microsoftteams/intelligent-recap-calls-meetings>
- Copilot in the meeting "summarizes key discussion points … [and] **suggests action items**,"
  accessible from the meeting chat and the **Recap tab**.
  <https://support.microsoft.com/en-us/office/use-copilot-in-microsoft-teams-meetings-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1>
- Action items can be pushed into **Planner or To Do** with owner/due date, and used to draft
  follow-up emails. <https://support.microsoft.com/en-us/office/use-copilot-in-microsoft-teams-meetings-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1>
- Licensing: requires **Teams Premium** or a **Microsoft 365 Copilot** license.
  <https://learn.microsoft.com/en-us/microsoftteams/intelligent-recap-calls-meetings>

**Critical limitation — this is exactly the whitespace.** Copilot recap extracts decisions and
action items but stays **inside the meeting's own participant ecosystem** — the Recap tab, the
meeting chat, and tasks assigned to *people who were in the room*. The support docs describe no
mechanism to detect that a decision impacts a department that *wasn't* in the meeting and
proactively route it to them to weigh in; the surface is confined to attendees and the recap.
So Copilot answers "what did *this* meeting decide, and what are *my* follow-ups," not "who
*outside* this meeting is silently affected and needs to weigh in." The decision is captured
but **trapped at the meeting boundary** — the precise pain the PoC targets.

### c) Microsoft Loop — collaborative decision surface
- Loop components in Teams/Outlook are "a new way to ideate, create, and **make decisions
  together**," with meeting templates carrying dedicated sections for attendees, **decisions
  made**, action items, and decision-log tables.
  <https://learn.microsoft.com/en-us/microsoft-365/loop/loop-components-teams>
- Copilot recap can also surface in Loop.
  <https://learn.microsoft.com/en-us/microsoftteams/intelligent-recap-calls-meetings>
- **Gives / misses:** great *shared canvas* to hold a decision as a live record — but it is a
  pull "place" you must open; no impact inference, no push to unaware departments.

### d) Planner / To Do / Viva — the follow-through layer
- Copilot converts action items into **Planner / To Do** tasks with owner + due date.
  <https://support.microsoft.com/en-us/office/use-copilot-in-microsoft-teams-meetings-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1>
- These are task-tracking systems: they answer "who does what by when," assigned to known
  owners. They are not decision records and carry no cross-department impact-routing logic.

### State of the art vs. what's missing
The market has strong pieces on **both ends** of the pipe — meeting-to-decision *extraction*
(Copilot recap) and durable *decision records* (ADRs / Loop / SharePoint) — and a follow-through
layer (Planner/To Do). **The missing middle is the routing brain:** given a captured decision,
*infer which departments it silently impacts* and *push a weigh-in request to them before the
decision is finalized.* No incumbent (Glean, Copilot recap, Loop, Planner, ADR tooling) does
impact-inference + cross-functional notification-for-weigh-in as a first-class motion.

---

## Q3 — How the pipe plausibly hooks into the Microsoft ecosystem

A Microsoft shop will find the demo believable only if it names real integration surfaces.
All of the following are first-party Microsoft Graph capabilities.

### Capture (inputs — subscribe via Graph change notifications / webhooks)
Graph change notifications are an event-driven push model: you register a webhook (a
"publicly accessible HTTPS-secured endpoint") and Graph POSTs when a subscribed resource is
created/updated/deleted. <https://learn.microsoft.com/en-us/graph/change-notifications-overview>
and <https://learn.microsoft.com/en-us/graph/change-notifications-delivery-webhooks>
Relevant **supported resources** the pipe can subscribe to (from the official supported-resources
table, <https://learn.microsoft.com/en-us/graph/change-notifications-overview>):
- **Teams channel & chat messages** — `/teams/{id}/channels/{id}/messages`,
  `/teams/getAllMessages`, `/chats/{id}/messages` (resource `chatMessage`). Latency < 10s.
- **Teams call transcripts** — `communications/onlineMeetings/getAllTranscripts` /
  per-meeting `.../{onlineMeetingId}/transcripts` (resource `callTranscript`) — i.e. the raw
  meeting content a decision is extracted from.
- **Copilot meeting AI insights** — `/copilot/users/{userId}/onlineMeetings/getAllAiInsights`
  (resource `aiInsights`) — Copilot's own extracted meeting insights as an input signal.
- **Outlook mail & calendar** — `/users/{id}/messages`, `/users/{id}/events` (resources
  `message`, `event`) — decisions announced by email / meeting invites.
- **SharePoint list items & OneDrive files** — `/sites/{id}/lists/{id}` (resource `list`),
  `/drives/{id}/root` (resource `driveItem`) — decision docs changing.

Rich notifications can include the resource data (encrypted) inline, so the pipe gets the
changed content directly. <https://learn.microsoft.com/en-us/graph/change-notifications-with-resource-data>
(Practical caveat to design around: Teams subscriptions share a per-tenant quota of 10,000 and
short lifetimes — e.g. chatMessage subscriptions max ~3 days — so the app must auto-renew.
<https://learn.microsoft.com/en-us/graph/change-notifications-overview>)

### Infer (the PoC's own LLM step)
This is the app's brain, not a Microsoft surface: an LLM classifies the captured decision and
infers impacted departments. Nexpower already runs ChatGPT / Claude / Copilot, so an LLM call
here is native to their stack.

### Ping (outputs — notify departments to weigh in)
- **Post to a Teams channel / chat via Graph** — `POST /teams/{id}/channels/{id}/messages`,
  including **Adaptive Card** attachments for a structured "a decision affects you — weigh in"
  card. <https://learn.microsoft.com/en-us/graph/teams-messaging-overview>
  (Design caveat: for cards sent *through Graph*, only the `openUrl` action is supported;
  interactive `Action.Submit` needs a Teams bot / Bot Framework instead. So the card deep-links
  to the decision record, or a bot handles the weigh-in. <https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using>)
- **Send email via Graph** — `sendMail` to notify a department distribution list / owners.
- Resolve *who* a "department" is via **Graph groups** — `/groups/{id}/members`
  (also subscribable). <https://learn.microsoft.com/en-us/graph/change-notifications-overview>

### Record (write the resolved decision)
- **Create a Planner task** per weigh-in item — `POST /planner/tasks` with `planId`
  (returns 201). <https://learn.microsoft.com/en-us/graph/api/planner-post-tasks?view=graph-rest-1.0>
- **Write the durable decision record** to a **SharePoint list item** or a **Loop component /
  page** (ADR-shaped: context / decision / impacted departments / weigh-in status /
  consequences), so it lives in "the place" and stays searchable — including by Glean.

### Believable demo surface (thinnest credible slice)
Graph webhook on Teams channel messages (or a transcript) → LLM infers impacted departments →
Adaptive Card posted to each department's Teams channel with a deep-link to weigh in → resolved
decision written as a SharePoint/Loop record. Every hop above is a documented first-party Graph
call, which is what makes it credible to a Microsoft shop.

---

## Bottom line for the PoC

**Is the Glean gap real? Yes — unambiguously.** Glean is pull-based, personal, permissions-aware
search/RAG/assistant over knowledge that already exists, plus a build-your-own agent platform.
Its only proactivity is a *personal* activity feed "based on your work"
(<https://www.glean.com/product/assistant>). It has **no productized concept of capturing a
decision, inferring cross-department impact, or pushing a weigh-in request** to departments that
weren't in the room. Owning Glean does not fill this whitespace.

**The Microsoft stack is closer but still leaves the gap open.** Copilot intelligent recap *does*
extract "decisions" and "action items" — but strictly inside the meeting's participant ecosystem
(Recap tab, meeting chat, tasks for attendees), with no impact inference and no push to unaware
departments (<https://learn.microsoft.com/en-us/microsoftteams/intelligent-recap-calls-meetings>).
Loop is a shared canvas you must open; Planner/To Do track known owners' tasks; ADRs are a manual
engineering-doc discipline. The market owns **both ends** — extraction and record — but not the
**routing middle**.

**Defensible whitespace:** the *impact-inference + cross-functional notify-to-weigh-in* step
between "a decision was made" and "it's written down." Concretely, the PoC:
1. captures a decision from where it actually happens (Teams/meeting/email via Graph webhooks),
2. **infers which departments it silently impacts** (LLM — nobody else does this),
3. **pings those departments to weigh in before the decision hardens** (push, cross-org — the
   move neither Glean nor Copilot recap makes), then
4. writes an ADR-shaped record back into "the place" (SharePoint/Loop), where Glean can then
   index and search it.

It deliberately does **not** try to be search or a knowledge base — that's Glean's turf. It is
the **push pipe** that sits upstream of the place, turning silent meeting decisions into routed,
weighed-in, recorded ones. That is genuine, defensible whitespace next to everything Nexpower
already owns.

---

### Sources (primary)
- Glean product overview — <https://www.glean.com/product/overview>
- Glean Assistant — <https://www.glean.com/product/assistant>
- Glean Agents — trigger types — <https://docs.glean.com/agents/concepts/triggers>
- Glean Actions — <https://docs.glean.com/agents/actions/introduction-to-actions>
- Teams intelligent recap (Microsoft Learn) — <https://learn.microsoft.com/en-us/microsoftteams/intelligent-recap-calls-meetings>
- Copilot in Teams meetings (Microsoft Support) — <https://support.microsoft.com/en-us/office/use-copilot-in-microsoft-teams-meetings-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1>
- Microsoft Loop components in Teams (Microsoft Learn) — <https://learn.microsoft.com/en-us/microsoft-365/loop/loop-components-teams>
- Graph change notifications overview + supported resources — <https://learn.microsoft.com/en-us/graph/change-notifications-overview>
- Graph change notifications via webhooks — <https://learn.microsoft.com/en-us/graph/change-notifications-delivery-webhooks>
- Graph change notifications with resource data — <https://learn.microsoft.com/en-us/graph/change-notifications-with-resource-data>
- Graph Teams messaging APIs (post channel messages / Adaptive Cards) — <https://learn.microsoft.com/en-us/graph/teams-messaging-overview>
- Teams connectors / Adaptive Card action limits — <https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using>
- Graph create plannerTask — <https://learn.microsoft.com/en-us/graph/api/planner-post-tasks?view=graph-rest-1.0>
- ADR pattern — <https://adr.github.io/> ; <https://martinfowler.com/bliki/ArchitectureDecisionRecord.html>
- ADR (Microsoft Well-Architected) — <https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record>
- ADR process (AWS Prescriptive Guidance) — <https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html>
