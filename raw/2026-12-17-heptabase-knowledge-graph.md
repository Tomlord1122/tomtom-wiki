---
title: Heptabase knowledge graph snapshot and active learning notes
source_url: heptabase://local-knowledge-graph
captured_at: 2026-12-17
scope: Full card and whiteboard topology plus note text that is new or materially changed since the 2026-12-13 snapshot. Notes already captured there are listed, not copied.
prior_snapshot: raw/2026-12-13-heptabase-knowledge-graph.md
---

# Graph topology

Captured 2026-12-17 from the local Heptabase CLI (1.119.3). Read-only. Compared with [[2026-12-13-heptabase-knowledge-graph]]. Note text already in that snapshot is not copied again.

## Counts

- Cards in the library: 875 (note 432, journal 295, pdf 57, video 51, highlight 40). Prior snapshot: 894 (451 notes, 295 journals, 57 PDFs, 51 videos, 40 highlights). The drop is 19 notes. Those notes were not in the edited-since-2026-12-13 set, so their text was not re-read. Do not treat the missing count as a studied retraction.
- Whiteboards: 17. Same list and same last-edited times as 2026-12-13. No board was renamed, added, or removed.
- Tags: one tag, `orphan` (`f7997b95-ff69-45df-b97f-45770bdcff28`), now with 0 cards. Prior snapshot: 1 unread card. Organization, not a new claim.
- Objects edited on or after 2026-12-13: 3 notes. No journal, PDF, or video was edited in this window.

## Whiteboard hierarchy

Parent boards with no cards of their own are still folders. Instance counts were not re-walked. No whiteboard `lastEditedTime` moved, and the three edited notes are not on a board.

- Courses (0 cards, last edited 2026-11-05)
  - Database and Distributed System (4 notes, last edited 2026-11-05). The four lesson pointers were not edited. The data-systems Lesson 1 note still points at the Reliability card, but that pointer card was not edited.
    - Course Material (last edited 2026-08-29). No new instance. The 2026-12-10 storage notes were not edited.
  - AI Researcher (`f53677db-357e-4ea0-93de-a9cd29c54b37`, last edited 2026-11-23)
    - Learn AI Material (last edited 2026-09-23). No card edited on or after 2026-12-13.
- DevOp (0 cards, last edited 2026-11-04)
  - DevOp Intro, DevOp All, AWS Infrastructure with Terraform, Helm and Helmfile, Computer Network Foundation. None edited.
- Backend Engineer (last edited 2026-09-26)
  - go-backend (last edited 2026-11-03). No card edited on or after 2026-12-13.
- Life (last edited 2025-06-25)
- Brief Intro About China & Taiwan (`15cffa89-edc5-4195-959d-0df76e47a7fa`, last edited 2026-11-26)
- web frontend (browser domain) (`8522988e-4651-45bc-a990-4260037e888a`, last edited 2026-12-07)
- Build Professional Frontend Taste (`f4633b21-4937-47d8-9a13-36e7ecd3876c`, last edited 2026-12-08)

## What changed since 2026-12-13

### Deeper understanding

Three unplaced notes, created 2026-11-10 and 2026-11-11, were rewritten on 2026-12-17. They are the same card ids as the short DDIA chapter 1 notes already stored in [[2026-11-18-heptabase-knowledge-graph]]. They are not new concepts. They add mechanisms under claims that page already holds.

1. **Reliability and Faults** (`ace28483-eb3b-40ba-982e-42a8e3ee1f19`, edited 2026-12-17T14:14:02Z). Fault versus failure, and the three fault sources, were already compiled. New: a 10-node cascade with retry amplification, named defenses (timeouts, circuit breakers, backpressure, crash-only plus Kubernetes or systemd, self-checking invariants), human error as about 75% of large outages with hardware at 10-25%, telemetry as metrics plus logs plus traces, and Chaos Monkey as a continuous weekday kill, not only a definition.
2. **Data-Intensive Applications** (`819c0955-633a-4600-8ef6-a8249a923334`, edited 2026-12-17T14:02:45Z). Compute-bound versus data-bound, the five blocks, glue hazards, and CDC were already compiled. New: volume, complexity, and velocity; disk, memory-bus, RTT, and lock boundaries; Redis, Kafka, and Postgres as overlapping roles; an order-service dual-write case; CDC named as Debezium tailing the Postgres WAL into Kafka, with idempotent Redis and Elasticsearch workers.
3. **Course Roadmap** (`71b2ecbe-a37e-4763-88cc-2011bc86e971`, edited 2026-12-17T13:54:40Z). The short "why mechanisms" framing was already compiled. New: the DDIA three-part map with chapter names, and the Database Internals layer under it (slotted pages, RUM, Bloom filters, size-tiered versus leveled compaction, Steal/No-Force, ARIES). These are a syllabus, not a claim that those chapters are finished.

### No material wiki change

- No whiteboard moved.
- The `orphan` tag went from 1 unread card to 0. The card was not read.
- The library lost 19 notes that were not edited in this window. Text was not re-read.

### Not read

- Journals, PDFs, videos, and highlights were not edited and were not re-read.
- Describing Load and Performance and Scaling were not in the edited set. Their compiled claims still come from the 2026-11-18 snapshot.

## Changed notes

Text below is the visible study text. Heptabase color markup, source deep links, and the line-number prefix are stripped. Diagrams are kept.

### `ace28483-eb3b-40ba-982e-42a8e3ee1f19`

# Reliability and Faults → 機器出事以後還能維持系統運作的一些指標

Source: DDIA Ch 1, Reliability. Created 2026-11-11. Last edited 2026-12-17. Unplaced. No tags.

When engineers say a system is "reliable," they rarely mean it is immune to bugs, hardware damage, or traffic surges. Reliability has a practical definition: a reliable system continues to perform its required functions at the desired level of performance, even when things go wrong.

Hard drives die, switches drop packets, kernels freeze, and operators push invalid config. Reliability is not the absence of defects. It is building resilient architectures from unreliable parts.

## Defining Reliability: Faults Versus Failures

A fault is one specific component leaving its spec. Examples: a disk with bad sectors, a VM killed by the host, a NIC dropping TCP segments, a query timeout that exhausts a connection pool.

A failure is the system as a whole stopping the service it promised. Examples: HTTP 500 on checkout, a queue silently dropping financial records, a database losing confirmed data after a power cut.

The goal is fault tolerance: contain internal faults so they do not become system-wide failures. Faults are expected. Failures are what you design against.

## Hardware Faults

At fleet size, disk and machine death is routine. The notes use a 10,000-disk example of about one disk death a day. Buying a machine that never dies is the wrong plan. Software replication (leader-follower, Raft) is the replacement.

RAID and redundant power supplies still matter inside one box. They do not replace replication across machines, because a whole machine, rack, or zone can die.

## Software Faults

Software faults are correlated. The same bug is on every node, so a second copy does not help. The dangerous form is a cascade.

The notes walk a 10-node service at 800 req/s, 80 req/s each, with about 20% headroom and a per-node limit near 100 req/s:

1. One node dies. The other nine take about 89 req/s. Queues deepen.
2. Latency rises. Clients retry. Load becomes about 1600 req/s.
3. Remaining nodes sit at the limit, fail health checks, and leave the pool.
4. Retries stampede the rest. Within about two minutes the fleet collapses.

```
[ Normal State ]
Load: 800 req/s  --> [ 10 Nodes (80 req/s each) ]  (Healthy, 20% Headroom)

[ Phase 1: 1 Node Dies ]
Load: 800 req/s  --> [ 9 Nodes (89 req/s each) ]

[ Phase 2: Latency Spikes, Client Retries ]
Load: 1600 req/s --> [ 8 Nodes (200 req/s each) ]  (Exceeds capacity)
```

Defenses, because copying servers does not fix a systematic bug:

- Timeouts and deadlines. An unbounded remote call holds threads, pools, and buffers.
- Circuit breakers. After repeated timeouts, fail fast and give the dependency room to recover.
- Backpressure and rate limiting. Slow the TCP window, return HTTP 429, or drop excess queue items. Dropping under overload is better than crashing the process.
- Process isolation and crash-only design. A worker may crash and restart if state is not inside the process. Kubernetes or systemd can restart it.
- Self-checking invariants. An accounting or routing system should check that incoming messages equal processed plus dead-lettered plus in-flight, and alert before corruption compounds.

## Human Errors

The notes say configuration mistakes are the largest cause of large-scale outages. Hardware faults are only 10% to 25%. The rest is humans: a bad routing table, a wrong security group, `DROP TABLE` in production, a bad manual deploy.

Defenses:

1. Make the correct action the easy path. Destructive commands need confirmation, a dry run, and least privilege. Guardrails, not roadblocks, or people bypass them with unmonitored scripts.
2. Sandboxes, so a migration or script can run on realistic data away from live traffic.
3. Progressive delivery and fast rollback. A canary takes traffic first. Watch error rate and latency for about 15 minutes, then 10%, 50%, and 100%. Rollback must be seconds, not a 45-minute rebuild. Derived data (a search index, a cache) should be recomputable from an append-only log, not from yesterday's tape.
4. Telemetry. Metrics (CPU, heap, request counts, P99, error rate), structured logs, and distributed traces across gateways, queues, services, and storage.

## Chaos Engineering

Error-handling paths run rarely, so they rot. A library changes an exception class, an environment variable goes missing, or a failover script times out because the cluster grew. The notes' principle: to know fault tolerance works, raise the fault rate on purpose.

Netflix Chaos Monkey kills VMs or containers at random during business hours. A Tuesday kill that drops sessions, hangs a replica failover, or fails recovery is a fixable bug. A holiday-weekend zone loss is then a routine event.

Chaos engineering does not claim every fault can be survived. It claims you prove, continuously, that the faults inside the threat model do not become failures.

## Connecting Reliability to Scalability

Surviving component failure is only the first design question. The note points at load and scalability as the next chapter. That chapter was not edited in this window.

### `819c0955-633a-4600-8ef6-a8249a923334`

# Data-Intensive Applications → Performance Bottleneck 來自於 Network, I/O, Memory Bandwidth，另外現代系統大多採用複合式的設計（混用多種 DB)

Source: DDIA Ch 1, Thinking About Data Systems, and Database Internals Ch 1. Created 2026-11-10. Last edited 2026-12-17. Unplaced. No tags.

Production outages rarely come from a CPU that ran out of arithmetic cycles. Services stall because threads block on disk I/O, sockets wait on a downstream store, garbage collection walks millions of references, or a connection pool is exhausted. The bottleneck tells you whether the job is compute-intensive or data-intensive.

## Compute-intensive versus data-intensive

A compute-intensive job is limited by CPU cycles: video transcoding, cryptographic proofs, training-time matrix multiplication, physics simulation. Cores sit near 100%. The fix is more cores, a better algorithm, or a vector unit. Adding disks does not help.

A data-intensive job often leaves the CPU in `iowait`. The notes name three dimensions:

1. Volume: how much must be stored and kept.
2. Complexity: schemas, joins, and secondary indexes the query needs.
3. Velocity: how fast the data changes, and how much coordination that requires.

The physical boundaries:

- Disk I/O. Reads and writes happen in blocks (about 4 KB on NVMe, or 8 KB pages in PostgreSQL). Random reads queue up. Sequential writes stream. IOPS can saturate while the CPU is idle.
- Memory-bus bandwidth. Pointer chasing across a large heap thrashes caches and stalls the pipeline even though the data is "in RAM."
- Network RTT. About 0.5 ms to 2 ms inside one cloud region, and 50 ms to 100 ms across regions. That wait dominates the request.
- Lock and latch contention. Many writers on the same pages serialize. The CPU is not the scarce resource. The lock is.

## The five standard blocks

1. Databases persist the record across restarts. PostgreSQL and MySQL give ACID with B-trees and a write-ahead log.
2. Caches keep hot keys or precomputed results in volatile RAM. Redis and Memcached return them in sub-millisecond time and shield the database from read spikes.
3. Search indexes build an inverted index from tokens to document ids. Elasticsearch, OpenSearch, and Solr fit fuzzy text and faceted filters. A B-tree on a primary key does not.
4. Queues and streams decouple the caller from the callee. RabbitMQ and Kafka buffer bursts so a slow consumer does not exhaust the caller. That buffer is backpressure, not a second source of truth by itself.
5. Batch processors (Spark, Trino, Hadoop, and the note also names Snowflake) scan cold history for throughput, not for per-request latency: billing aggregates, model training, precomputed reports.

## Blurred boundaries

Do not judge a tool by its product category. The notes' examples:

| Tool | Old label | What it also does |
| --- | --- | --- |
| Redis | In-memory cache | AOF or RDB durability, Streams, richer structures |
| Kafka | Message queue | A durable append-only log you can replay |
| PostgreSQL | Relational database | JSONB, GIN indexes, `LISTEN`/`NOTIFY` |

Judge the tool by three questions:

1. Is the primary copy in RAM or on disk?
2. How are records laid out: slotted B-tree pages, or append-only LSM segments?
3. What does the recovery log actually guarantee across a crash?

## Composite systems and the glue

One tool cannot be the record, the cache, the search index, and the queue. Application code becomes the glue. The client sees one API. The operator is now designing a composite data system.

Three hazards:

1. Cache invalidation. A write lands in the database and the cache update is lost. Readers see the old value until the TTL expires.
2. Dual write. PostgreSQL commits `name = Alice` and the Elasticsearch PUT times out. The two stores diverge with no single commit.
3. Out-of-order writes. Thread B's version wins in PostgreSQL. Thread A's older version arrives later at Elasticsearch and overwrites it.

The three pillars are reliability, scalability, and maintainability. Reliability means the service holds its level when a fault happens. Scalability means there is a costed way to keep that level as volume, traffic, or complexity grows. Maintainability is operability, simplicity, and evolvability for the next engineer.

## Order-service case

A monolith at 3,000 order operations per second uses one PostgreSQL for writes, account lookups, and `LIKE '%keyword%'` search. Under a sale: disk hits 100% on text scans, reporting queries lock index pages and time out checkouts, and the pool returns HTTP 503.

The proposed split keeps PostgreSQL as the record, Redis for recent order lookups, and Elasticsearch for catalog search. A synchronous dual write from the order service to all three has the same two failures: a timeout after the Postgres commit leaves the index missing the order, and two status updates (`Paid` versus `Cancelled`) can land in reverse order downstream.

The note's fix is log-based change data capture, not a second write in the request:

```
[Client] --> [Order Service] --> [PostgreSQL]
                                      |
                                 WAL tail
                                      v
                               [CDC, e.g. Debezium]
                                      |
                                      v
                                [Apache Kafka]
                                 /          \
                     [Redis worker]    [Elasticsearch worker]
```

1. The order service writes only to PostgreSQL, inside one ACID transaction. Commit means the WAL has the record.
2. A CDC agent reads committed transactions from the replication stream. It does not run the query again.
3. It appends those changes to an ordered Kafka topic.
4. Separate workers update Redis and Elasticsearch. The note calls them idempotent. It does not specify the idempotency key.

This is the same shape as a transactional outbox. The note names the tools. It does not claim the workers are already built.

### `71b2ecbe-a37e-4763-88cc-2011bc86e971`

# Course Roadmap → 底層 DB 的原理才是能了解各個系統設計上的 trade-off，嘗試拆解底層這樣給的設計才會更強而有力

Source: DDIA preface and Database Internals preface. Created 2026-11-10. Last edited 2026-12-17. Unplaced. No tags. This is a syllabus, not a finished reading of the later chapters.

The note opens on a weak interview answer: "add Redis, because Redis is fast." The stronger answer names the mechanism and the cost. Redis is an in-memory, single-threaded key-value store. Sub-millisecond reads come from skipping random disk I/O and from no lock on the main loop. RAM costs about 10 to 20 times more per gigabyte than SSD. Cache invalidation without a two-phase commit can race. If a few seconds of staleness is acceptable, cache-aside with a bounded TTL is enough. If freshness is mandatory, the note points at read replicas with monotonic reads instead.

Buzzwords hide the trade-off. "Cassandra handles heavy writes" should become: an LSM-tree appends to a WAL and a memtable, so write throughput is high, and the cost is compaction I/O plus multi-file reads. "PostgreSQL handles bank transfers" should become: B-tree indexes, a WAL, and MVCC, so readers are not blocked by writers, and multi-row transactions have a real isolation story.

## The three parts of DDIA

Part I is one machine. Chapter 1 is reliability, scalability (P99, not the average), and maintainability. Chapter 2 is relational, document, and graph models, and why declarative SQL can be replanned. Chapter 3 is storage: LSM-trees and SSTables for sequential writes, B-trees for predictable reads. Chapter 4 is encoding (Protocol Buffers, Thrift, Avro) so old data still decodes after the code changes. The note says you cannot predict fifty nodes if you cannot predict one disk.

Part II is many machines. Chapter 5 is replication: single-leader, multi-leader, leaderless, and lag anomalies (stale reads, read-your-writes, write conflicts). Chapter 6 is partitioning: key-range scans versus hash hot spots. Chapter 7 is transactions and isolation, from Read Committed and snapshot isolation to serializable snapshot isolation, including dirty reads, non-repeatable reads, lost updates, and write skew. Chapter 8 is partial failure: packet loss, delay, clock drift, NTP jumps, and GC pauses. Chapter 9 is linearizability, total order broadcast, two-phase commit, Paxos, and Raft.

Part III is derived data. No one database is the record, the cache, the search index, and the warehouse. The note names PostgreSQL, Redis, Elasticsearch, and Snowflake or BigQuery. Chapter 10 is batch (MapReduce, Spark) on bounded, immutable inputs. Chapter 11 is streams: Kafka's partitioned log, offsets, CDC, event sourcing, event-time windows, and exactly-once claims. Chapter 12 unbundles the database: caches, indexes, and warehouses are derived views kept in sync by a log, plus end-to-end checks.

These chapter names are the map. Only chapter 1 has study notes in this window. Do not treat a chapter title as a finished reading.

## Where Database Internals sits under DDIA

The note pairs each DDIA abstraction with a Database Internals mechanism. These are also a map, not notes that those pages were studied:

1. A B-tree page is a slotted page. The header grows down from the start. Cells grow up from the end. An offset array points at each cell, so a variable-length update does not slide the whole page. Overflow splits the node.
2. An LSM flush is not free. The RUM conjecture says you cannot optimize read amplification, update amplification, and space at once. Bloom filters skip most missing-key lookups. Size-tiered compaction favors write throughput and uses more temporary disk. Leveled compaction favors reads and space, and writes more.
3. Crash safety is a WAL plus ARIES, under Steal/No-Force. Steal lets a dirty uncommitted page leave the buffer. No-Force does not flush every dirty page at commit. Recovery is analysis from the last checkpoint, redo to the crash point, then undo of transactions that did not commit.

The study method in the note: ask what hardware limit forced the mechanism, name what it optimizes and what it spends, and watch the single-node idea reappear at scale. A WAL becomes a replication stream. A sorted index becomes a Kafka partition.
