---
title: You Don't Want Multi-Writer. You Want to Split Your Tenants.
slug: lakebase-multitenant
date: 2026-07-01
status: draft            # draft | in-review | published
author: Scott Mead
summary: |
  Multi-writer OLTP is sharding with hidden seams — for B2B multi-tenant monoliths
  hitting commit serialization, db-per-tenant on Lakebase is the cleaner split.
products: [lakebase]
good_for: [field, customers, support]
not_for: [production-change, on-call]
tags: [lakebase, postgres, multitenancy, sharding, oltp, multi-writer, scale-to-zero, cdf]
target:                  # publication venue (personal blog, company blog, etc.)
canonical_url:
updated: 2026-07-01
---

A customer came to us recently with a very specific, very reasonable-sounding ask:
*"Does your roadmap include a distributed, multi-writer write path?"*

They weren't asking out of idle curiosity. They were running a busy multi-tenant OLTP
system — 436 organizations packed into one primary database — and they'd hit a wall. Not a
CPU wall. Not a disk wall. A *COMMIT* wall. And they were about to make it much worse on
purpose, by pushing a new ingestion pipeline that would grow their write volume by 10 to
100 times.

So they went looking for the thing everyone goes looking for when a single database starts
to buckle under writes: **multi-writer**. More primaries, more nodes accepting writes, the
load spread out, the wall pushed back.

Here's the uncomfortable answer we gave them, and the reason I think it was the *right*
answer: you don't want multi-writer. You want to split your tenants apart. Let me explain
why those are different things — and why one of them is a trap.

## First, what "hitting the wall" actually looks like

It's worth being precise about the failure mode, because it's the whole reason the usual
fixes don't apply.

This wasn't a system starved for hardware. Disk was sitting at a lazy 2–5 average active
sessions. There was plenty of CPU. If you looked at the usual dashboards, you might not
even see a problem.

The problem was *inside the engine*. On InnoDB, latch waits were eating **45–48% of the
entire database's load**. The rollback-segment latch alone was running at ~78 average active
sessions — on a 32 vCPU box. That's ~2.4× more concurrency demand than the machine has
cores, all piling up on a single internal lock. Hot B-tree index latches added another ~42.
Their #1 source of load was literally `COMMIT`. Their #2 was an `INSERT` against a
monotonically increasing key — every new row fighting for the same hot page at the right
edge of the same index.

If you've never seen this before, here's the short version: the database wasn't slow
because it was working too hard. It was slow because everything had to line up single file
to commit. Throwing more hardware at it does nothing, because the bottleneck is
serialization, not resources. This is an in-engine write-serialization ceiling, and it is a
very specific kind of stuck.

Naturally, if writes are serializing through one primary, the instinct is: add more
primaries.

## The wish: "just give me multi-writer"

Multi-writer is the database equivalent of a second runway. When you have planes lined up for a mile, open a new runway and double your take-off rate. Obvious. Appealing. Every engineer who has watched a single primary redline has wished for it.

How do I get it? Every time someone ships relational multi-writer, it brings a host of caveats, sharp latency corners, and performance anti-patterns that make it unable to actually host most OLTP workloads.  I'd argue you don't actually want the thing they're selling. Which brings me to the part people don't want to hear.

## The reveal: multi-writer is just sharding

Here's the trick the term "multi-writer" plays on you. There is no magic box that lets ten
nodes write to the same data at the same time without coordinating. Every system that
advertises "multi-writer" is, underneath the marketing, **splitting your writes across
nodes** — this row goes here, that row goes there. That's sharding. Multi-writer is just
sharding with the seams hidden and a coordination tax bolted on top to keep the illusion of
one big database.

And that tax is real. Distributed commit is brittle and it isn't free — so often the
overhead eats most of the throughput you were trying to gain. The industry has mostly cooled
on transparent multi-writer for exactly this reason: unless you're genuinely splitting the
writes across nodes, you're paying coordination overhead for a wash. And if you *are* going
to split the writes across nodes anyway…

…then why hide it? Why pay a coordination layer to pretend your sharded system is one
database, when you could just shard it cleanly along a boundary that already exists in your data?

## So split the writes on purpose — along the tenant line

Look back at that customer. **436 tenants sharing one primary.** They already have a natural
shard key. It's staring at them. It's the tenant.

Give each tenant (or each group of tenants) its own database, and the "single-writer commit
ceiling" problem evaporates — not because you found a distributed write path, but because
tenant A's firehose of `COMMIT`s no longer serializes behind tenant B's (AND C-ZZ). There's no shared
rollback-segment latch, because there's no shared rollback segment. Each tenant's hot index
is hot on its *own* box. You didn't defeat serialization; you stopped forcing 436 unrelated
workloads to serialize through the same needle.

This is "shard by tenant," and for a B2B system it's the cleanest sharding you can do,
because the boundary is one your application already understands. No hash function, no
rebalancing dance, no cross-shard transaction gymnastics. A tenant lives on a database.
Done.

The reflex objection is cost: "I can't afford to run 436 database servers." And with
traditional infrastructure, you're right — that's 436 always-on boxes, most of them idle
most of the time. That's the objection that keeps people trapped in the monolith. So let's kill it.

## Why Lakebase makes the split cheap instead of scary

Here's the thing about multi-tenant systems that nobody puts on a slide: **your load is
lopsided.** Every large multi-tenant setup I've looked at has the same shape — the top 3–5
tenants are ultra-busy and everyone else ranges from medium to tiny. But because they all
share one always-on monolith, you pay for peak capacity for *all* of them, 24/7, including
the tenants who go completely quiet on weekends.

Split them onto Lakebase and that math inverts:

- **Instant, lightweight create.** Standing up a new tenant database isn't a provisioning
  project. It's fast enough to be a routine operation, so "a database per tenant" stops
  being absurd and starts being normal.
- **Seamless scale-up.** Your busy tenants get their own room to grow into, independently,
  instead of contending with each other for one shared primary.
- **Scale-to-zero with wake-on-connect.** This is the one that changes the economics. A
  quiet tenant scales all the way down to nothing and costs you nothing. When a request
  finally comes in, it wakes on the connection in under a second <!-- TODO: verify exact wake-on-connect latency; docs confirm the mechanism + a VM pre-warm pool but publish no number, and it varies by pool hit vs. miss -->
  — **with no application change.** Your app just opens a connection like it always has;
  the tenant that was asleep is awake before the user notices.
- **Per-tenant recovery.** Each tenant has their own P.I.T.R. scope; you can create a branch of each tenant to any point in time (in seconds) within your configured window without affecting all of your tenants.

So instead of one big bill for peak-capacity-times-436, you pay for your handful of busy
tenants and a rounding error for everyone who's asleep. Splitting the monolith doesn't just
fix the write ceiling — it can genuinely *lower the bill*.

## "But I'll lose my cross-tenant queries"

This is the real fear when someone proposes breaking up a monolith, and it's a fair one. A
lot of the value in a multi-tenant database is being able to ask questions *across* tenants
— usage rollups, fleet-wide analytics, "how many orgs are doing X." Split everyone onto
their own database and, naively, you've shattered that.

Except you haven't, because you've got a datalake sitting right underneath. Change Data Feed
streams every tenant's data into Unity Catalog, so you can query across all of your tenants
in one place — **without touching your production databases at all.** Your cross-tenant
analytics move off your OLTP primaries entirely (where they never belonged anyway, competing
with live traffic) and into a system built for exactly that.

So you don't trade away your bird's-eye view to get isolation. You get both. Arguably you
get a *better* bird's-eye view, because the heavy analytical queries stop stealing cycles
from the tenants trying to serve users.

## The rule of thumb

Not every multi-tenant system should split into a database per tenant. The right shape
depends on how many tenants you have and how big they are:

- **B2B, tens to low thousands of tenants** (our customer's 436 orgs fits perfectly):
  **database per tenant.** Clean isolation, natural shard boundary, per-tenant scaling and
  scale-to-zero, and few enough tenants that a database each is entirely manageable.
- **B2C, hundreds of thousands of tenants or more:** keep a `tenant_id` column in shared
  tables, and when you outgrow a single box, shard by `tenant_id` range or hash. A database
  per tenant doesn't make sense when "tenant" means "individual consumer."

The customer in this story is squarely in the first bucket. Their instinct to look for
multi-writer was the right instinct pointed at the wrong solution: they correctly sensed
they needed to spread writes across more than one box. They just didn't need to hide it
behind a distributed-commit layer. They needed to spread it along the seam their data
already has.

## If you're hitting the wall, that's the signal

Here's the part I want to leave you with. If your multi-tenant monolith is hitting a
write-path ceiling *today*, that is not a problem to paper over with a bigger box or a
cleverer commit protocol. It's the signal that it's time to start breaking the monolith
apart — and the longer you wait, the more painful the split gets.

The reason people put it off is that historically, splitting a monolith meant taking on a
fleet of always-on servers and losing your cross-tenant queries — a lot of cost and a real
capability loss, in exchange for isolation. Lakebase changes that trade. Lightweight,
instant databases; scale-to-zero so idle tenants are free; wake-on-connect so nobody
notices; and a built-in datalake so you keep querying across everyone.

You don't want multi-writer. You want your tenants to stop standing in each other's line.
That's a much more solvable problem — and it's a much better place to be standing when the
write volume goes up 100×.
