---
title: Local-first software
tags: [concept, local-first, crdt]
updated: 2026-11-18
sources:
  - raw/2026-11-18-heptabase-knowledge-graph.md
---

# Local-first software

On 2026-11-10 Tom designed a short elective called Local-First Software. It sits on the Course Material board. It is not a third main track, and it is not a second copy of DDIA or MIT 6.824.

The note is a course brief. The papers were imported the same hour and were not read for this sync. Do not treat the seven ideals below as claims Tom has already argued from the papers. They are the reading target.

## What the elective assumes

From [[data-intensive-applications]] and the data-systems notes: reliability, replication lag, multi-leader writes, last-write-wins, the name CRDT, and transactions.

From [[distributed-systems-course]]: CAP, RPC failure semantics, Raft, and why strong consistency needs a leader or a quorum.

Do not reteach storage engines, B-trees, LSM-trees, or Raft inside this elective. Point back in one sentence when a paper depends on them.

## The claim the elective is for

Local-first is a set of product principles, not an algorithm. The 2019 essay states the claim. CRDTs are the mechanism that makes the claim possible without a server as the source of truth. The finish line in the note is to say what local-first keeps, what it gives up, and which paper proves which part.

The seven ideals named from the essay, not from a summary:

1. No spinners: the working copy is local.
2. Work is not trapped on one device.
3. The network is optional.
4. Collaboration still works.
5. Data outlives the company and the app.
6. Privacy and security by default.
7. The user keeps ownership and control.

## Reading order in the note

Core, in this order:

1. Kleppmann, Wiggins, van Hardenberg, McGranaghan. Local-First Software. Onward! 2019. The claim and the seven ideals.
2. Kleppmann. Research for Practice: Convergence. A map from the essay to CRDTs, OT, and consensus. Not its own unit.
3. Kleppmann and Beresford. A Conflict-Free Replicated JSON Datatype. 2017. The data model. Older than the term local-first.
4. Kleppmann. Automerge. 2018. How devices sync and merge while offline.

Optional, one short unit: Peritext (rich-text intent, so formatting is not last-write-wins), the highly-available move paper, and Byzantine-fault-tolerant CRDTs. Not required to finish.

## What this is not

Cometline is described elsewhere as a local-first desktop app. That is a product label on [[cometline-project]]. It is not this elective, and it does not mean Cometline implements CRDTs.

## Related pages

- [[data-intensive-applications]]: the prerequisite chapter.
- [[distributed-systems-course]]: CAP, RPC, and Raft, which this elective must not reteach.
- [[cometline-project]]: a different use of the words "local-first."

## References

- [[2026-11-18-heptabase-knowledge-graph]] — the course-design note and the PDF titles. PDF bodies were not read.
