---
title: Data-intensive applications
tags: [concept, ddia, data-systems]
updated: 2026-12-27
sources:
  - raw/2026-11-18-heptabase-knowledge-graph.md
  - raw/2026-11-29-heptabase-knowledge-graph.md
  - raw/2026-12-13-heptabase-knowledge-graph.md
  - raw/2026-12-17-heptabase-knowledge-graph.md
  - raw/2026-12-27-heptabase-knowledge-graph.md
---

# Data-intensive applications

Tom started a data-systems track on 2026-11-09, beside the MIT 6.824-style course on [[distributed-systems-course]]. The notes are unplaced. They follow DDIA chapter 1 and a short Database Internals framing. The PDFs are on the Course Material board and were not read for this sync. The notes were.

This is not a second copy of [[system-design-interview]]. The interview page is a 45-minute funnel. These notes are the book definitions that funnel sits on.

## Compute-bound versus data-bound

A compute-bound job waits on CPU. A data-bound job waits on disk, network, or memory bandwidth. The CPU can sit in `iowait` while the arithmetic units are idle. Adding cores does not fix that. The notes use this split to explain why a data system is a composition of storage tools, not a faster loop.

The 2026-12-17 rewrite names where inside the engine that wait shows up. A storage engine picks the on-disk layout: a B-tree updates in place and pays random I/O, an LSM-tree appends and pays compaction plus multi-file reads. A memory hierarchy is the buffer pool. A miss is a disk read, and a garbage-collection pause is a memory-bandwidth stall, not a math stall. An execution layer is the planner, the lock manager, and the connection pool. A long scan can pin an index page and stall checkouts that never touch that query. Tom's gloss: you only know the bottleneck after you know the mechanism. That does not change the three waits. It says which layer to look at first.

## Five blocks, then the glue

The standard pieces are a database (the record), a cache, a search index, a queue or stream, and a batch processor. Modern tools blur those labels. Judge a tool by how it uses disk, memory, and the network, not by its product category.

One database cannot be the record, the cache, the search index, and the queue. Application code becomes the glue. The notes name three hazards of that glue:

1. A write can land in the database and miss the cache. The next read is stale.
2. A dual write to Postgres and Elasticsearch can succeed in one and fail in the other. There is no single commit.
3. Two writers can finish in opposite orders on the two systems.

The proposed fix in the notes is change data capture: one write to the database, then an asynchronous tail that updates the cache, the index, and the queue. That is the same shape as the transactional outbox on [[system-design-interview]]. The interview page says it for payments. These notes say it for any composite data system. No contradiction.

The 2026-12-17 note works one case and does not add a fourth hazard. An order service at 3,000 operations per second keeps search, reporting, and checkout on one PostgreSQL. `LIKE '%keyword%'` fills the disk, a reporting query locks index pages, and the pool returns HTTP 503. A synchronous write to PostgreSQL, Redis, and Elasticsearch is the rejected design. The accepted path is one transactional write, a WAL tail (the note names Debezium), Kafka, then a Redis worker and an Elasticsearch worker. Tom marked that path as the fix. It matches the paragraph above. Do not open a second outbox page.

## Reliability is containing faults

A fault is one component leaving its spec. A failure is the system stopping the service the user was promised. Reliability is keeping faults from becoming failures, not promising that nothing ever breaks.

The notes split the usual sources:

- Hardware faults become routine at fleet size. A 10,000-disk example in the notes is about one disk death a day. Software replication (Raft, leader-follower) replaces "buy a machine that never dies."
- Software faults are correlated. The same bug is on every node, so redundancy does not help. Cascades are the dangerous form.
- Human error is the common outage cause. The defenses named are smaller interfaces, a sandbox, progressive delivery with rollback, and telemetry.

Chaos engineering, in the notes, is a way to check that a fault stays a fault. It is not a claim that every fault can be survived. The threat model is the boundary.

The 2026-12-17 rewrite keeps that split and adds the path from one fault to a failure. Ten nodes, 100 req/s each, 800 req/s offered. One node dies on a leaked file descriptor. Nine nodes take about 89 req/s. A queue and a GC pause fail the next health check. Eight nodes sit on the limit, clients retry, and the note's diagram shows 1,600 req/s onto those eight nodes. The pool dies. Another copy of the same binary would not have stopped that. The defenses that are not redundancy: an explicit timeout on every remote call, a circuit breaker that fails fast, backpressure (a smaller TCP window, HTTP 429, or a dropped queue item), and crash-only workers whose state is not left half-written. Tom marked the crash-only line.

Chaos Monkey is the note's name for raising the fault rate on purpose. Error-handling paths almost never run, so they rot. Killing instances on a Tuesday makes a bad failover a weekday fix. That agrees with the line above. It still does not say every fault can be survived.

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

Reliability and scalability are not enough if the next engineer cannot change the system. The notes name operability, simplicity, and evolvability. The 2026-12-17 rewrite names telemetry as logs plus distributed tracing, so a violated assumption is visible before a cascade. That is a sharper word for operability, not a fourth pillar. This wiki does not yet have a separate page for maintainability. It is still one chapter, not a durable concept of its own.

## Internals are a map, not a finished reading

The course roadmap was rewritten the same day. Its claim is that a design defense needs the mechanism, not the product name. "Cassandra is good for big data" hides an LSM append, compaction I/O, and multi-file reads. "PostgreSQL is reliable" hides B-tree indexes, heap pages, a WAL, and MVCC. Redis is fast because it is in memory and single-threaded. The note prices RAM at about 10 to 20 times SSD per gigabyte, and it treats cache invalidation without two-phase commit as a race. Cache-aside plus a bounded TTL is for a few seconds of staleness. Read replicas with monotonic reads are the note's alternative when freshness is mandatory.

The same note draws DDIA's three parts (one node, a cluster, then derived data) and parks three Database Internals zooms under them: a slotted page inside a B-tree page, the RUM conjecture under an LSM flush, and ARIES (analysis, redo, undo) under Steal/No-Force. Those names are the study map. There is no slotted-page card, no RUM card, and no ARIES card. Do not treat the names as a reading of Database Internals, and do not open a page for them yet.

A later edit the same day filled the Part II and Part III blurbs. They are still a syllabus. Part II names the cluster problems: replication lag and read-your-writes (chapter 5), key-range hot spots versus hash partitioning (chapter 6), isolation from Read Committed to Serializable Snapshot Isolation, plus lost updates and write skew (chapter 7), partial failure with clock drift and garbage-collection pauses (chapter 8), and linearizability, two-phase commit, Paxos, and Raft (chapter 9). Part III names the derived-data split already used above: PostgreSQL as the record, Redis as the cache, Elasticsearch as search, Snowflake or BigQuery as analytics, then batch on bounded history (chapter 10) and streams on unbounded events (chapter 11). No chapter card exists for any of those. Do not compile a Raft page or an SSI page from this list. The same split is already the glue section above. No contradiction.

## Storage is three interfaces, not three kinds of hardware

Eight notes landed on Course Material on 2026-12-10. They sit under this track. They are a design-review map, not a vendor comparison and not DDIA chapter 2.

An application does not talk to a disk. It talks to an interface. The same drives can sit under a block volume, a file share, or an object bucket. The interface decides the API, the consistency story, and who may write at the same time.

| API | Client sees | Who structures the bytes | Strong fit | Weak fit |
| --- | --- | --- | --- | --- |
| Block | A disk of sectors | The client (filesystem or database) | Database, VM disk, one writer | Two hosts writing one ext4 volume |
| File | Paths, permissions, locks | The file server | Home directories, a shared build cache | Billions of tiny files |
| Object | A key, a blob, metadata | The application | Backup, logs, images, model weights | POSIX rename, partial overwrite, file locks |

"Object is newer, so it replaces file and block" is the wrong idea the notes reject. A database still wants a block device or a local filesystem. A shared home directory still wants NFS or SMB. Object wins when the application can live with a key and a whole-object write.

Kubernetes does not add a fourth family. A PersistentVolume is a request for block or file. Object storage stays an HTTP API, not an access mode.

| Mode | Limit | Common confusion |
| --- | --- | --- |
| `ReadWriteOnce` | Read-write mount by one **node** | "Only one pod" |
| `ReadOnlyMany` | Read-only mount by many nodes | A way to share writes |
| `ReadWriteMany` | Read-write mount by many nodes | Proof the filesystem is safe |
| `ReadWriteOncePod` | Read-write mount by one **pod** | The same thing as RWO |

Two pods on the same node can both mount an RWO ext4 volume. Kubernetes allows that. It is not safe. The access mode does not add cluster locking. RWX on an iSCSI LUN does not create a cluster filesystem. Check the CSI driver, not the YAML word. There is no access mode called S3. A mount helper such as s3fs hides latency, missing locks, and whole-object writes. Do not put a database on it.

A block volume is an address space of sectors. The filesystem is a client choice. A snapshot is a snapshot of sectors, not of files, so a crash-consistent snapshot can still need journal replay. Thin provisioning reports a large size and allocates later. When the thin pool fills, writes pause or error. A paused database looks like a network incident until someone checks the pool.

RAID protects a shelf of disks. Erasure coding protects a cluster. Neither replaces a backup, because neither saves a bad delete.

| Level | Survives | Cost the notes emphasize |
| --- | --- | --- |
| RAID 0 | Nothing | Scratch only |
| RAID 1 | All but one copy | About half the capacity |
| RAID 5 | One disk | Rebuild reads every remaining disk. Weak default for large disks |
| RAID 6 | Two disks | The usual parity RAID |
| RAID 10 | Depends which disks die | Rebuild copies one mirror. Databases often prefer this |

Erasure coding splits an object into K data chunks and M coding chunks. Any K of the K+M chunks rebuild it. Ceph's default profile in the notes is `k=2, m=2`: 1 TB of user data uses about 2 TB, and the pool can lose two OSDs. A three-copy pool uses 3 TB for the same survival. The saved space moves the cost to CPU, network, and recovery IO. If the failure domain is the host, K+M chunks must land on K+M hosts. "We use erasure coding, so we do not need RAID" can still hide RAID inside a node. Ask whether the failure is a drive, a node, or a rack.

Ceph is one RADOS cluster with three client faces. RBD is a block image. CephFS is a POSIX filesystem and needs a metadata server. RGW speaks S3 or Swift. One S3 object is not one RADOS object. "We have Ceph" does not say which face or which protection profile. A backup cluster that only runs RGW is not shared PVC storage. Recovery is not free: a node that is "only for backup" still needs CPU, RAM, and network for backfill.

SDS is a packaging choice, not a protocol. The software runs on hardware you can replace. The cost moves from the array quote to design, upgrades, and the people who keep placement and recovery healthy. NetApp ONTAP is the appliance end of file storage: a namespace, snapshots, replication, and a support contract. VAST's DASE separates media from the CPUs that serve clients. That argues against the old controller pair. Similarity reduction is a vendor data-reduction claim. Do not size from a slide ratio.

NVMe is the protocol. SLC, TLC, and QLC are how many bits share one NAND cell. A QLC drive behind NVMe can still be the wrong drive for a database log. More charge levels mean fewer program/erase cycles and a lower DWPD. A short benchmark hits the SLC cache. Size a log volume with the sustained write number, not the 30-second burst. RAID and erasure coding do not make a QLC cell accept more writes.

The company framing in the notes is a design-review prompt: file and block are already in use, and a Ceph cluster is kept for backup in maintenance mode. That is the note's scenario, not a new fact about TSMC infrastructure. Do not copy it into [[post-hire-allocation]].

No contradiction with the DDIA chapter 1 notes above. Those notes say a data system is storage tools plus glue. These notes name the three interfaces and the failure domains. They do not replace the fault-versus-failure wording, the fan-out example, or the percentile rule.

## What is not studied yet

Data Systems Deep Dive Lesson 2, Maintainability and DBMS Design, still has a plan and no note cards as of 2026-12-17. The storage notes do not cover row versus column storage. The roadmap names slotted pages, the RUM conjecture, and ARIES. Those are a map, not lesson artifacts. Do not treat the lesson title as a finished reading of that split.

The 2026-11-18 change list grouped Design Goals and Assumptions with these DDIA notes. That label was wrong. The stored text, and the live card, are the GFS lesson on [[distributed-systems-course]]. Reliability and Faults and the Data-Intensive Applications note were rewritten on 2026-12-17 and re-read. Describing Load and Performance and Scaling were not edited after 2026-11-18 and were not re-read. Their claims on this page still come from the 2026-11-18 snapshot.

The Course Material board still holds Database Internals, Brewer's CAP paper, and the Google File System paper. GFS now has study notes, but they belong to the distributed-systems course, not to this chapter. A local-first elective is designed on [[local-first-software]] and is not this track.

## Related pages

- [[distributed-systems-course]]: the 6.824-style course. RPC ambiguity and replication tax, not DDIA chapter 1.
- [[system-design-interview]]: the interview funnel, fan-out, and the payment outbox.
- [[durable-execution-temporal]]: exactly-once as history plus idempotent activities.
- [[local-first-software]]: the elective that assumes this chapter is already known.

## References

- [[2026-11-18-heptabase-knowledge-graph]] — Data-Intensive Applications, Reliability and Faults, Describing Load, Performance and Scaling, and the data-systems Course Roadmap. Design Goals and Assumptions is stored there too, but it is the GFS note, not a DDIA note.
- [[2026-11-29-heptabase-knowledge-graph]] — Confirms Lesson 2 still has no artifact cards. No new DDIA note text.
- [[2026-12-13-heptabase-knowledge-graph]] — Eight Course Material notes: block, file, and object; Kubernetes access modes; block volumes; RAID and erasure coding; Ceph's three faces; appliance versus SDS; NVMe versus NAND.
- [[2026-12-17-heptabase-knowledge-graph]] — Three rewritten unplaced notes: engine anatomy and a CDC order-service case, a worked cascade with non-redundancy defenses, and a Database Internals study map (slotted pages, RUM, ARIES) that is not yet a reading.
- [[2026-12-27-heptabase-knowledge-graph]] — Course Roadmap chapter blurbs for Part II and Part III. Still a syllabus. Reliability and Data-Intensive Applications were edited again, but their long sentences were already in the 2026-12-17 snapshot.
