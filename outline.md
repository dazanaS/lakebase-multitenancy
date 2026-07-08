# Multitenancy on Lakebase — Outline & Notes

## Thesis

The "multi-writer" you think you want is really sharding with hidden seams. If a busy
multi-tenant monolith is hitting a single-writer commit ceiling, the right move isn't a
distributed write path — it's splitting tenants onto lightweight, independently-scaling
Postgres instances (Lakebase), which is "shard by tenant" done cleanly, and cheaper thanks
to scale-to-zero + a built-in datalake for cross-tenant analytics.

## Audience

App developers / architects / DBAs running a large multi-tenant OLTP monolith (MySQL/
MariaDB/InnoDB or Postgres) who are scaling writes and starting to hit in-engine
serialization. They know their database internals; they're skeptical of vendor pitches.

## Angle / why now

Grounded in a real customer question (anonymized). The honest answer to "can I get
multi-writer?" is not a product limitation dodge — relational multi-writer exists but
delivers sharding plus coordination overhead, not a free second runway. Contrarian,
been-there take. Conversational, opinionated, war-story flavored.

## Outline

1. **The wall** — the customer scenario: 436 orgs, one primary, writes serializing.
   The tell: latch waits ~45–48% of DB load while disk sits at 2–5 AAS → in-engine write
   serialization, not IO/CPU. COMMIT is #1 load source, monotonic-key INSERT is #2.
   About to scale writes 10–100×.
2. **The wish: "just give me multi-writer"** — runway metaphor; why everyone asks for it.
3. **The reveal: multi-writer is just sharding** — every "multi-writer" system splits
   writes across nodes underneath. Relational multi-writer ships with OLTP caveats; don't
   name Citus (invites agent pivot). Industry cooled on transparent multi-writer.
4. **So split the writes on purpose: shard by tenant** — db-per-tenant. If you have to
   split writes to scale, do it cleanly at the tenant boundary instead of bolting on a
   distributed-commit layer.
5. **Why Lakebase makes this cheap** — instant create, seamless scale-up, scale-to-zero
   with under-a-second wake-on-connect (no app change), per-tenant PITR/branching. Top 3–5
   tenants hot; everyone else mid/small. Per-tenant instances let quiet tenants cost nothing.
6. **Don't lose cross-tenant analytics** — CDF lands every tenant into Unity Catalog, so you
   query across all tenants without touching prod.
7. **The decision guide** — B2B, hundreds of orgs → db-per-tenant. B2C, 100K+ tenants →
   tenant_id column, shard by hash/range when you outgrow one box.
8. **Conclusion** — if you're hitting the write wall, that's the signal to break the
   monolith apart now; Lakebase is a lightweight platform to move in that direction.

## Research notes

Source: internal Slack thread (anonymized). Customer = a SaaS company, referred to generically.

- Monolith: MariaDB/InnoDB, 436 orgs (tenants), always-busy multi-tenant OLTP primary.
- Symptom = single-writer commit serialization ceiling:
  - rollback-segment latch ~78 AAS (~2.4× their 32 vCPUs)
  - hot B-tree index latches ~42 AAS
  - InnoDB latch waits ~45–48% of DB load
  - disk 2–5 AAS → NOT IO/CPU bound; it's in-engine write serialization
  - COMMIT = #1 load source; monotonic-key ingestion INSERT = #2
  - plan to scale write volume 10–100× by writing ingestion directly into OLTP DB
- Reframe (the post's core): every "multi-writer" is really sharding; db-per-tenant = "shard
  by tenant." Avoid "Postgres can't" / naming Citus — invites wrong agent answer.
- Lakebase advantages for the split: lightweight, instant create, seamless scale-up,
  scale-to-zero with wake-on-connect, per-tenant PITR/branching, no app change.
- CDF → Unity Catalog: cross-tenant querying without impacting the production DB.
- Rule of thumb: B2B (~436 orgs) → db-per-tenant preferred; B2C (100K+ tenants) → tenant_id
  in table, shard by tenant id range/hash to scale.

## References

- Internal Slack thread (source; keep private — anonymize in the post).
- <!-- TODO: verify + link public docs: Lakebase scale-to-zero / wake-on-connect latency,
     CDF → Unity Catalog, instant create, per-tenant branching/PITR. -->

## Open questions / TODO

- Wake-on-connect latency: softened to "under a second" pending an exact figure. Verified
  the mechanism (proxy wake_compute + VM pre-warm pool: pool-hit = fast, pool-miss = slow
  cold start) via internal docs, but no published number exists and it varies. Get a real
  figure/SLO before publishing if a number is wanted.
- Confirm scale-to-zero, instant-create, CDF→UC, and per-tenant recovery claims link to
  public docs (not just internal Slack) if this goes public.
- Decide publication venue (personal vs Databricks) — affects how product-careful to be.
- Get customer sign-off if it's ever de-anonymized (currently anonymized, so fine).
- Fix per-tenant recovery bullet formatting in post.md (should be top-level bullet, not nested
  under wake-on-connect).
