<!--
HackerNoon metadata (adapted republish)
Title: Strangler Fig migrations stall on data ownership, not routing
Canonical (first published): https://medium.com/@wallaceespindola/the-strangler-fig-gets-the-credit-coexistence-does-the-work-9475eeca13ba
Original on HackerNoon: No
Category: Software Engineering
Tags: legacy modernization, software architecture, strangler fig pattern, mainframe, cobol, banking, data migration, technical debt
Meta description: Routing traffic to a new service is the cheap part of a Strangler Fig migration. Data ownership, proof and a teardown date decide whether it ends.
tldr: A Strangler Fig migration doesn't stall on routing. It stalls on data ownership, on proving the books balance, and on transitional software nobody owns the removal of. Decide who owns each record, and give every piece of scaffolding an exit date.
Featured image: banner.jpg (1400x600)
-->

# Strangler Fig migrations stall on data ownership, not routing

**TL;DR:** A Strangler Fig migration doesn't stall on routing. It stalls on data ownership, on proving the books balance, and on transitional software nobody owns the removal of. Decide who owns each record, and give every piece of scaffolding an exit date.

Picture a migration a year in. The shiny new gateway works. Traffic flows through it. The dashboard is green enough to screenshot for the quarterly review. And the mainframe is still humming in the basement, eating budget like it pays rent.

Nobody decided to keep it. It just never became safe to switch off, because one boring question never got an answer: **which system owns this record today?**

It started, as these things do, on a whiteboard. Box for the old system, box for the new one, a facade in front of both, arrows sliding left to right. Someone said "Strangler Fig", everyone nodded, and the meeting ended ten minutes early. That picture is accurate. It just shows the part of the job that takes the least time.

The hard part sits between those boxes, in the months (often years) when both systems are alive, both hold data that matters and the business expects the books to balance every night. That period, and the temporary software it needs (transitional architecture), is where most of the effort, cost and risk sit in core banking.

The patterns and the small Java module behind this piece live in [legacy-modernization-patterns](https://github.com/wallaceespindola/legacy-modernization-patterns), if you want the concrete version.

## The pattern everyone agrees on

The Strangler Fig is not controversial, and I think that's part of the problem. Martin Fowler named it after the strangler figs he saw in the Queensland rain forest, vines that grow around a host tree until the tree is no longer needed. His [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html) page (current version dated 22 August 2024) describes replacing a legacy system gradually instead of in one big rewrite. It's hard to argue against: big-bang rewrites of core systems mean long stretches with no value delivered and one high-stakes cutover weekend.

What I notice is that the pattern gets the credit for the safety, as if the safety came from the routing. It doesn't. Routing makes gradual replacement possible. The safety comes from everything around it: how data moves, how you prove the new path behaves like the old one, who owns which record and how the scaffolding goes away at the end. Fowler warns that people "often balk at the necessity of building transitional architecture". My point is narrower: most plans underestimate how big that transitional part is, and where it sits.

## Routing is the easy part

Picking the interception point is a real design decision. On a mainframe you might expose functions as REST through IBM z/OS Connect, intercept IBM MQ messages, capture state changes with change data capture (CDC) or replace batch jobs file by file. Once you have the boundary, though, routing itself is well understood. You install the facade as a pass-through first, with 100% of traffic still going to legacy and no behavior change. Then you flip routes per operation (`GET /accounts/{id}/balance`, not "the accounts screen"), per channel or per customer segment. Feature toggles make every flip reversible. If something looks wrong, you route back.

That last sentence is where the easy part ends. "Route back" works as long as the legacy system still owns the data. As soon as the new service starts accepting writes that legacy doesn't know about, rolling back is no longer a configuration change. It's a data problem.

The facade is the cheap part, and it should be. If your plan spends most of its effort on the gateway, the effort is in the wrong place.

## Data ownership is the hard part

Moving code is easy compared to moving the authoritative copy of the data. Almost every pattern people bolt onto a Strangler Fig exists to move ownership safely or to live with split ownership for a while.

Think about a bank account. In a typical COBOL core, the ledger is the system of record. It posts transactions, runs end-of-day batch, accrues interest and feeds statements, regulatory reports and settlement. You want a modern account inquiry service for the mobile app. The inquiry service needs balances. Where do they come from?

The safe answer is that legacy keeps owning the writes and the new service gets a read copy through CDC. That sounds simple until you hit the details. CDC records are shaped like the legacy schema, so they need a translation step (an anti-corruption layer for data) or the new model quietly inherits the old structure. Many cores memo-post during the day and hard-post in the nightly batch, and CDC sees both, so the read model has to separate pending from posted or displayed balances will jump. Add a lag objective, per-account ordering, deduplication and a replay runbook. None of that is routing.

Then comes the step that actually ends the migration: the new service takes over the writes. The rule I hold to here is simple and strict. Exactly one system owns writes for a given piece of data at any moment. No dual writes from application code into both stores, because a partial failure will make them diverge and you'll find out at month-end. Ownership moves in stages:

- **Stage 1:** legacy owns writes, and the new side is a read copy fed by CDC.
- **Stage 2:** legacy still owns writes, and the new side computes in shadow, reconciled daily.
- **Stage 3:** the new side owns writes, and legacy becomes a read copy through reverse synchronization.
- **Stage 4:** the remaining legacy consumers (batch, reports, regulatory feeds) are migrated, and reverse sync is retired.

![Four-stage ownership transfer for one capability: stage 1, legacy owns writes and the new side is a CDC read copy; stage 2, the new side computes in shadow and is reconciled daily; stage 3, the new side owns writes and legacy becomes a read copy via reverse sync; stage 4, remaining legacy consumers migrate and reverse sync is retired](diagrams/ownership-stages.png)

Stage 3 is the one people forget to plan for. After the new service owns the account, the old batch jobs, reports and downstream feeds still expect the data where it used to be. Somebody has to keep feeding them until they move too. That reverse path is more transitional architecture, with its own lag, its own failures and its own reconciliation.

This is why I think the "which system owns this record today" question deserves its own artifact: a table per capability, reviewed like any other architecture decision. If two people on the program give different answers to it, the plan has a gap.

## Coexistence is a cost with a removal date

Facades, CDC pipelines, translation layers, reconciliation jobs, reverse sync, shadow comparison, routing toggles: each is real software that has to be built, run, put on call and eventually removed. Meanwhile you pay for both stacks, including mainframe capacity that doesn't shrink until you switch something off. Coexistence is often the most expensive period of the program, and it should be budgeted that way.

![Bar chart of the relative effort I'd expect across one capability's migration, with routing as the smallest bar, then read side and data sync, then proof, with ownership transfer as the largest and teardown still substantial](diagrams/effort-over-migration.png)

*Where I'd expect the effort to sit for one capability. Routing is the smallest bar. Ownership transfer and proof are the largest, and teardown is still well above routing.*

The trap is what the [Patterns of Legacy Displacement](https://martinfowler.com/articles/patterns-legacy-displacement/) catalog (Ian Cartwright, Rob Horn and James Lewis, first published July 2021) defines in one line: transitional architecture is "software elements installed to ease the displacement of a legacy system that we intend to remove when the displacement is complete." The word that matters is "intend", and intentions don't remove anything. If nobody owns the teardown with a date and a budget, the scaffolding stays. The old system still runs because "some report needs it", and the reconciliation job keeps finding small breaks someone triages every morning. That's how a strangler becomes a perpetual second system, without anyone deciding it.

So I treat every transitional component the way I'd treat a loan. It gets an owner, a reason, an exit condition and a target date when it's created, not when someone finally notices it. The number of transitional components still alive per capability is one of the metrics I'd put on the program dashboard, next to traffic share and reconciliation breaks. If that number only goes up, the migration isn't converging. Funding matters too: teardown doesn't demo well, so if the business case doesn't count what you save when legacy pieces go away, money dries up in the middle, exactly where both systems are running.

## What "done" means

Write down what "done" means for one capability before anyone argues about the whole system. The honest definition has three parts:

1. The new system owns its data. It is the single writer for that capability, and nothing depends on a legacy copy as the source of truth.
2. The books balance. Reconciliation between the old and new stores has run clean over a period that includes the awkward dates (month-end, year-end, holidays, leap days), and every known difference is explained and signed off.
3. The legacy path is off. The transitional pieces for that capability are removed and the audit evidence is filed. A fallback still running "just in case" doesn't count.

A common definition stops at "100% of traffic is routed to the new service". That's a milestone, and a good one, but it isn't done. If legacy still owns the writes, you've moved reads. If legacy still runs and nobody can turn it off, you've added a system.

In banking, there's another reason to be strict: a cutover needs reconciliation and audit evidence, and green tests alone won't get it approved. Tests tell you the code does what you think. Reconciliation tells you the money is where it should be. Those are different questions, and only the second one matters to the people who sign off.

That's why parallel run deserves more respect. It sounds like a script; in practice it's a product, with tolerance rules for rounding, field mappings, a list of known differences and a triage workflow for false alarms from day-count conventions, business versus system date or time zones. And the shadow path must never create real side effects (no duplicate payments, no customer notifications), enforced in configuration.

## Where AI fits

AI shortens the understanding phase: explaining COBOL, proposing candidate rules, drafting copybook mappings, clustering parallel-run mismatches. It doesn't decide how interest is calculated or whether a reconciliation break is acceptable. Every extracted rule needs a trace back to the source paragraph, and tests and reconciliation stay the gate. It doesn't make data ownership any easier.

## Where I'd be careful, and where this doesn't apply

The Strangler Fig also isn't always the right choice. Here's where I'd hesitate:

- **No interception point:** if the legacy system has no API, queue or data boundary you can put a facade on, you can't strangle it in the usual way. CDC or MQ sometimes gives you one; sometimes nothing does.
- **Small enough to replace at once:** if the system can be replaced in one well-tested release, coexistence may cost more than the cutover.
- **Replacing with a vendor package:** when you're moving to a purchased product, migration is mostly about data and process. Capability-by-capability routing rarely maps onto how a package is adopted.
- **Stable, cheap and not blocking anyone:** some mainframe workloads are reliable, inexpensive to run and not in the way of change. Retaining them behind clean APIs is a legitimate outcome.
- **Ledger first:** even when the pattern fits, I'd be careful about the order. Moving the most coupled, highest-risk core domain before the team has proven the pipeline on low-risk capabilities (inquiry, notifications, statements) is asking for trouble.

There are also a few anti-patterns that look like progress and aren't. One microservice per COBOL program rebuilds the 1980s structure with network latency added. New services reading legacy tables directly skip the translation layer and inherit the old schema. And the "incremental" migration where code moves gradually but all the data moves in one weekend is a big bang with extra steps.

I'll also be clear about the limits of what I'm saying. I don't have adoption numbers or cost data from a live program to share, and I won't invent any. The effort chart above reflects my own estimate of where the work lands. Regulation varies too: in the EU, [DORA (Regulation (EU) 2022/2554)](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) has applied since 17 January 2025 and shapes operational resilience and ICT third-party risk during a change like this.

## Wrapping up

I'd still pick the Strangler Fig for most core banking modernizations where an interception point exists. I just think we give it credit for work it doesn't do:

- Routing is the easy part, and it should stay cheap.
- Data ownership is the hard part: one writer at a time, staged transfer, no dual writes.
- Coexistence is a cost with a removal date: every transitional component gets an owner and an exit condition.
- "Done" means the new system owns its data, the books balance and the legacy path is off.

If you take one thing to your next planning meeting, make it a table. One row per capability. One column for which system owns the writes today, one for when that changes, and one listing every piece of transitional scaffolding with an owner and a removal date. If that table is painful to fill in, congratulations: you've found the real blocker, and it was never the gateway. The fig gets the credit. The table does the work.

---

**Examples repository:** <https://github.com/wallaceespindola/legacy-modernization-patterns>

Need more tech insights?<br>
Check out my GitHub, LinkedIn, and Speaker Deck.<br>
Happy coding!

Wallace Espindola, Solution Architect<br>
GitHub: <https://github.com/wallaceespindola/><br>
LinkedIn: <https://www.linkedin.com/in/wallaceespindola/><br>
Speaker Deck: <https://speakerdeck.com/wallacese><br>
Email: <wallace.espindola@gmail.com>
