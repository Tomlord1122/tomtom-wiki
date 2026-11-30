# Distributed systems course

The Database and Distributed System board is an MIT 6.824-style course, not an interview drill. The 2026-10-25 notes start from "why leave one machine" and stop, on that board, at RPC ambiguity and the Go concurrency the labs need. A 2026-11-09 Lesson 3 note closes that topic. It does not start primary-backup, CRAQ, or distributed transactions. Those are still videos on the Course Material child board.

A separate data-systems track started on 2026-11-09 from DDIA chapter 1. Those notes are unplaced. They are compiled on [[data-intensive-applications]], not here.

## Why a second machine creates a new problem

A single server fails all-or-nothing. Several servers fail in part, and partial failure is the normal case. The notes chain the pressure:

1. One machine cannot hold the traffic or the data, so you shard.
2. Many machines mean something is always broken.
3. Fault tolerance means a copy of each shard. That copy is replication.
4. Replication is also how replicas disagree. The client that crashes mid-write is the example: two copies can both believe they are right.

Performance, fault tolerance, physical placement, and security are the four reasons to distribute. Consistency is the tax, not the goal. This matches the interview page [[system-design-interview]], which already treats inconsistency as replication delay. The course adds the loop that forces you there, and it is stricter about CAP wording. See the tension note below.

## A timeout is not a result

Go's RPC package is the lab tool because it is small. The semantic point is older than Go. After `Transfer` over the network times out, the client cannot tell these apart:

- the request never arrived;
- the server died before running it;
- the server ran it and died before replying;
- the reply was dropped.

That is a failure to know, not a failure to execute. At-least-once means the client retries, so the server may run the call more than once. The handler must be safe to repeat, or the retry moves money twice. The interview page's payment idempotency keys are the same rule in another costume. [[durable-execution-temporal]] says the same thing about activities.

## Go concurrency for the labs

These notes are the course's view of goroutines, not the runtime anatomy on [[go-runtime-anatomy]].

- A goroutine is a lightweight thread in one address space: its own PC, registers, and stack, and a shared heap. The stack starts small (about 2KB) and grows. Go picks threads over an event loop so the lab code can stay sequential while I/O waits overlap.
- `n++` is load, increment, store. A race is shared access, at least one write, and no synchronization. The race detector only sees paths that actually ran.
- A mutex protects an invariant, not a variable. The point of the lock is that no observer sees the middle of a transfer. Channels move ownership. A master that owns the `fetched` map and receives URLs is cleaner than workers sharing that map.
- Do not start an RPC while holding the lock. Two servers can each wait for the other and never release. That is the Raft taboo in the notes.
- `sync.Cond`: the waiter does lock, `for !condition { Wait() }`, work, unlock. `for`, not `if`, because the condition can change between wakeup and reacquiring the lock. `Wait` unlocks and sleeps as one step, then must win the mutex again before it returns.

## Lesson 3 closes the RPC topic

The 2026-11-09 Lesson 3 note restates the earlier RPC card and adds the delivery names the first pass left implicit:

- At-least-once retries until an ack. Safe only when the operation is idempotent (`Set`, a deterministic MapReduce task). `Increment` and a balance transfer are not.
- At-most-once needs a client id, a rising XID, and a server table of the last result. A duplicate XID returns the cached result and does not run again. That table must survive a crash, or the restart forgets who already ran.
- Exactly-once is not available on an arbitrary network (Two Generals). Raft and Kafka get an effective version by keeping the duplicate table in replicated consensus state.
- Go `net/rpc` is best-effort. It does not retry or dedupe. The lab has to add that.

A second Lesson 1 note, created 2026-11-14, is a Q&A recap of the 2026-10-25 card. It does not change the "why distribute" chain above.

## GFS Lesson 4 is open

Lesson 4, GFS Foundations, started on 2026-11-09 and is not ended. As of 2026-11-29, two parts have notes.

Design Goals and Assumptions (`5e4c9a75-b099-443e-8530-71e61da7e76b`) was already stored in the 2026-11-18 snapshot. The change list there called it a DDIA note. The stored text is GFS, and the live card is the Lesson 4 artifact. A 2026-11-23 edit added yellow markup and one Chinese gloss on the 2003-crisis heading. The claims did not change:

- The workload is huge files, mostly appends, in one data center. Throughput matters more than latency.
- Component failure is normal. The system monitors, detects, and re-replicates instead of buying a machine that never dies.
- POSIX "every write is immediately visible" was the constraint they dropped. Applications check records themselves.

Master and Chunkservers (`b8ed1386-d11a-42a7-9271-34fbc1bdefc4`, created 2026-11-23) is in progress. The new claim is the split, not a second consistency model:

- One master keeps names and locations. Chunkservers keep the bytes. Clients talk to the master for control, then read and write the chunkservers directly.
- A chunk is 64 MB, identified by a handle, and stored as an ordinary Linux file. The large size is why one master can stay in memory and why clients can cache the lookup.
- Default replication is three copies, placed with rack awareness. The trade-off is a hot chunk when a small file is popular.
- Clients do not cache file bytes. Chunkservers use the Linux page cache. The note says this is because GFS workloads stream large files, so a client cache would not hit.

Master state, the operation log, and the read path are still unstarted. Do not fill those in from the paper title. Primary-backup, CRAQ, and distributed transactions are still later videos, not notes.

## Course map, as of 2026-11-29

Edited notes on this board: introduction and why distribute, replication's hidden cost, CAP, RPC delivery, Lesson 1, Lesson 2, Lesson 3, and a Lesson 1 Q&A recap. The Go and goroutines, mutex and channel, and deadlock cards were pagination stubs in the 2026-11-08 snapshot. Re-reading them did not change the lab section above. The two-line next-token and pretraining stubs named here in November are not this course. The AI researcher course now has real notes for that topic on [[llm-as-next-token-predictor]].

Color markup added on 2026-11-09 to the older RPC, race, CAP, and replication cards is emphasis, not a new conclusion. One gloss on the replication heading says the loop is how you derive the hard part from the requirement. That matches the chain above.

## Tension with the interview page

The course card title says that in modern systems P is required, so the real choice is between C and A. [[system-design-interview]] says the same thing in different words: partition tolerance is not optional, and "pick two" is the junior slogan. No contradiction in the claim. The course card is the sharper one-line version. Do not soften it back into "pick any two."

## Related pages

- [[system-design-interview]]: CAP, consistency spectrum, and payment idempotency.
- [[grpc-service-contracts]]: the transport and contract layer around RPC.
- [[go-runtime-anatomy]]: scheduler, channels, and select as runtime structures.
- [[durable-execution-temporal]]: exactly-once as history plus idempotent activities.

## References

- [[2026-11-08-heptabase-knowledge-graph]] — Lesson 1, Lesson 2, "Why Distribute at All", "Replication's Hidden Cost", "RPC Delivery Semantics", and the CAP card, edited 2026-10-25 to 2026-11-06.
- [[2026-11-18-heptabase-knowledge-graph]] — Lesson 3 note, the Lesson 1 Q&A recap, and the full text of Design Goals and Assumptions. The change list mislabeled that card as DDIA. The stored text is GFS.
- [[2026-11-29-heptabase-knowledge-graph]] — Master and Chunkservers. Design Goals was re-read and not copied again.
