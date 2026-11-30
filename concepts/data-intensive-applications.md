---
title: Data-intensive applications
tags: [concept, ddia, data-systems]
updated: 2026-11-29
sources:
  - raw/2026-11-18-heptabase-knowledge-graph.md
  - raw/2026-11-29-heptabase-knowledge-graph.md
---

# Data-intensive applications

Tom started a data-systems track on 2026-11-09, beside the MIT 6.824-style course on [[distributed-systems-course]]. The notes are unplaced. They follow DDIA chapter 1 and a short Database Internals framing. The PDFs are on the Course Material board and were not read for this sync. The notes were.

This is not a second copy of [[system-design-interview]]. The interview page is a 45-minute funnel. These notes are the book definitions that funnel sits on.

## Compute-bound versus data-bound

A compute-bound job waits on CPU. A data-bound job waits on disk, network, or memory bandwidth. The CPU can sit in `iowait` while the arithmetic units are idle. Adding cores does not fix that. The notes use this split to explain why a data system is a composition of storage tools, not a faster loop.

## Five blocks, then the glue

The standard pieces are a database (the record), a cache, a search index, a queue or stream, and a batch processor. Modern tools blur those labels. Judge a tool by how it uses disk, memory, and the network, not by its product category.

One database cannot be the record, the cache, the search index, and the queue. Application code becomes the glue. The notes name three hazards of that glue:

1. A write can land in the database and miss the cache. The next read is stale.
2. A dual write to Postgres and Elasticsearch can succeed in one and fail in the other. There is no single commit.
3. Two writers can finish in opposite orders on the two systems.

The proposed fix in the notes is change data capture: one write to the database, then an asynchronous tail that updates the cache, the index, and the queue. That is the same shape as the transactional outbox on [[system-design-interview]]. The interview page says it for payments. These notes say it for any composite data system. No contradiction.

## Reliability is containing faults

A fault is one component leaving its spec. A failure is the system stopping the service the user was promised. Reliability is keeping faults from becoming failures, not promising that nothing ever breaks.

The notes split the usual sources:

- Hardware faults become routine at fleet size. A 10,000-disk example in the notes is about one disk death a day. Software replication (Raft, leader-follower) replaces "buy a machine that never dies."
- Software faults are correlated. The same bug is on every node, so redundancy does not help. Cascades are the dangerous form.
- Human error is the common outage cause. The defenses named are smaller interfaces, a sandbox, progressive delivery with rollback, and telemetry.

Chaos engineering, in the notes, is a way to check that a fault stays a fault. It is not a claim that every fault can be survived. The threat model is the boundary.

[[system-design-interview]] already treats availability as redundancy and no single point of failure. It does not use the fault-versus-failure wording. The DDIA wording is sharper and does not replace the interview funnel.

## Load is a shape, not a badge

"Postgres cannot scale" is empty until the load is named. Load parameters are the numbers that actually grow: requests per second, read/write ratio, data size, skew. A system can take millions of sensor writes and still fall over on a hundred joins.

The Twitter example in the notes matches the fan-out section already on [[system-design-interview]]:

- Fan-out on read keeps the write cheap and builds the timeline at read time. It breaks when a read must join a huge follower graph.
- Fan-out on write precomputes each inbox. Reads are a cache lookup. A celebrity write amplifies into one update per follower.
- The hybrid pushes for ordinary users and pulls for celebrities.

The interview page already says this. The new notes add the cost shapes (write is O(1) on pull, read is O(1) on push) and the name "celebrity problem" for skew. Do not open a second fan-out page.

## Performance is a percentile, not an average

The notes separate response time (what one request sees, including queueing) from throughput (how many finish per second). A system can have a fine average and a bad tail. Design talk should use a high percentile, not the mean. That agrees with the P99 and 80% utilization knee already on [[system-design-interview]].

Scaling is then a choice of which resource you add, and whether the architecture can use it. The notes do not yet pick a number for Tom's own systems. They stop at the definition.

## Maintainability is the third pillar

Reliability and scalability are not enough if the next engineer cannot change the system. The notes name operability, simplicity, and evolvability. This wiki does not yet have a separate page for that. It is still one chapter, not a durable concept of its own.

## What is not studied yet

Data Systems Deep Dive Lesson 2, Maintainability and DBMS Design, still has a plan and no note cards as of 2026-11-29. Do not treat the lesson title as a finished reading of row versus column storage.

The 2026-11-18 change list grouped Design Goals and Assumptions with these DDIA notes. That label was wrong. The stored text, and the live card, are the GFS lesson on [[distributed-systems-course]]. Reliability and Faults, Describing Load, and Performance and Scaling were not edited after 2026-11-18 and were not re-read. Their DDIA claims on this page still come from the 2026-11-18 snapshot.

The Course Material board still holds Database Internals, Brewer's CAP paper, and the Google File System paper. GFS now has study notes, but they belong to the distributed-systems course, not to this chapter. A local-first elective is designed on [[local-first-software]] and is not this track.

## Related pages

- [[distributed-systems-course]]: the 6.824-style course. RPC ambiguity and replication tax, not DDIA chapter 1.
- [[system-design-interview]]: the interview funnel, fan-out, and the payment outbox.
- [[durable-execution-temporal]]: exactly-once as history plus idempotent activities.
- [[local-first-software]]: the elective that assumes this chapter is already known.

## References

- [[2026-11-18-heptabase-knowledge-graph]] — Data-Intensive Applications, Reliability and Faults, Describing Load, Performance and Scaling, and the data-systems Course Roadmap. Design Goals and Assumptions is stored there too, but it is the GFS note, not a DDIA note.
- [[2026-11-29-heptabase-knowledge-graph]] — Confirms Lesson 2 still has no artifact cards. No new DDIA note text.
