---
title: Heptabase knowledge graph snapshot and active learning notes
source_url: heptabase://local-knowledge-graph
captured_at: 2026-11-18
scope: Full card and whiteboard topology plus note text that is new or materially changed since the 2026-11-08 snapshot. Notes already captured there are listed, not copied.
prior_snapshot: raw/2026-11-08-heptabase-knowledge-graph.md
---

# Graph topology

Captured 2026-11-18 from the local Heptabase CLI (0.11.0). Read-only. Compared with [[2026-11-08-heptabase-knowledge-graph]]. Note text already in that snapshot is not copied again.

## Counts

- Cards in the library: 752 (note 348, journal 289, pdf 64, video 51). Prior snapshot: 731 (note 338, journal 285, pdf 57, video 51).
- Whiteboards: still 16. No new board, no renamed board, no moved board.
- Tags: one tag, `orphan` (`f7997b95-ff69-45df-b97f-45770bdcff28`), now with 7 cards. Prior snapshot said 0.
- Objects edited on or after 2026-11-08: 39 (21 notes, 11 PDFs, 7 journals). Journals were not read.

## Whiteboard hierarchy

Parent boards with no cards of their own are still folders.

- Courses (0 cards, last edited 2026-11-05)
  - Database and Distributed System (4 notes; was 2). Added Lesson 3 note and a second Lesson 1 note. Last edited 2026-11-05.
    - Course Material (1 note, 23 PDFs, 43 videos; was 16 PDFs). Added the local-first course design note, 7 CRDT papers, DDIA, Database Internals, Brewer's CAP conjecture, and the Google File System paper.
  - AI Researcher (1 note, last edited 2026-10-31)
    - Learn AI Material (39 PDFs, 8 videos; unchanged)
- DevOp (0 cards, last edited 2026-11-04)
  - DevOp Intro (67 notes)
  - DevOp All (201 notes)
  - AWS Infrastructure with Terraform (38 notes, last edited 2026-10-29; no new notes since the prior snapshot)
  - Helm and Helmfile (26 notes)
  - Computer Network Foundation (71 notes)
- Backend Engineer (22 notes). The prior snapshot said this parent held no cards of its own. These 22 are older OS notes (last edited 2025-08-28 through 2026-09-26), not new learning since 2026-11-08. Recorded as a membership correction, not re-read.
  - go-backend (38 notes, 2 PDFs; unchanged count)
- Work (2 notes)
- Browser Histroy (20 notes, last edited 2025-11-13)
- Life (31 notes; was 29). Added the IB funding draft and a hair-product shopping note.

## What changed since 2026-11-08

### New durable learning

1. **DDIA chapter 1, as study notes.** Unplaced notes created 2026-11-10 to 2026-11-14, cited to the new DDIA PDF on Course Material (`30b32f2a-80bd-4825-a0b0-6778f3e57dd9`): Data-Intensive Applications, Design Goals and Assumptions, Reliability and Faults, Describing Load, Performance and Scaling. A second Course Roadmap (`71b2ecbe-a37e-4763-88cc-2011bc86e971`) is the reading order for this data-systems track. The older Course Roadmap (`7c58a56f-f2e7-4b4d-bc27-1aabc43575bb`) is the distributed-systems lecture map and was not rewritten.
2. **Local-first elective, designed but not studied.** Note `0541541e-48b5-42a1-852b-fa3c3d3df2fe` on Course Material, created 2026-11-10. It is a course brief, not a finished reading. Seven CRDT and local-first PDFs were imported the same hour and not read for this sync.
3. **Lesson 3 note** (`dce95ceb-980c-446b-bc33-67440f8eadd1`), created 2026-11-09 on Database and Distributed System. It closes the RPC and Go-concurrency topic by restating delivery semantics and the lab idioms. It does not replace the earlier RPC or race notes.
4. **Second Lesson 1 note** (`9acc0530-d05d-4cf4-a976-bad21bcb4c8e`), created 2026-11-14 on the same board. It is a Q&A recap of the 2026-10-25 Lesson 1 note, not a new lecture.
5. **IB funding draft** (`ded74cff-c3de-409b-bcc3-3d8e7b02033e`) on Life, 2026-11-14. A monthly allocation draft, not a revision of the older letf.com.tw pages.

### Not copied, because the prior snapshot already holds the text

These notes were touched after 2026-11-08. Body comparison shows color markup and a few Chinese glosses, not a new claim:

- Why Distribute at All (`546714a5-78dc-4493-8039-7fa65642e1a3`): section title gloss added.
- Replication's Hidden Cost (`98b25abe-4121-4ce4-8316-8fa5cec1bff0`): heading gloss added.
- The CAP Theorem (`5d06f418-7369-44bb-8825-1ac58b651c70`): pagination-only in the prior snapshot; re-read this run. No claim that contradicts [[distributed-systems-course]].
- RPC Delivery Semantics (`f42bdfba-78ea-4137-a1a5-386568f17761`): yellow emphasis. Same four timeout cases.
- Shared State and Race Conditions (`a9e9224b-c546-4259-a00a-02cd767772a8`): yellow emphasis.
- Go and Goroutines, Mutex and Channel, Deadlock and Condition Variables: pagination stubs in the prior snapshot; re-read this run. They match the compiled Go-lab section. Not copied again.
- Course Roadmap (`7c58a56f-f2e7-4b4d-bc27-1aabc43575bb`): color markup only.
- Trend Micro Command and Trend Micro Home Page: color or whitespace only. Still job context, not a concept.

### Membership correction, not new study

The Backend Engineer parent board lists 22 OS notes whose edit times stop at 2026-09-26. The prior snapshot said that parent held no cards. Those notes were not read this run.

### Orphan tag

The `orphan` tag now has 7 cards, all created 2026-11-03 and already present in the prior snapshot as unplaced method notes: 視覺化重組知識網絡, 白板展開與即時提問, 挑戰複雜知識能力, 挑選剛好難以企及的難度, 無限白板作為延伸桌面, 解析 PDF 通用格式, 客製化學習素材. Tagging them is organization, not new learning. Text not re-copied.

### Not read

- Journals dated 2026-11-10 through 2026-11-16, plus an older journal touched on 2026-11-14 and 2026-11-15.
- PDF bodies. Titles only. New PDFs are listed below.
- The hair-product shopping note (`d151533e-8748-446c-afdb-d06352d54247`) is a two-line store list. Not a durable concept.

## New PDFs on Course Material

Imported 2026-11-10 unless noted. Not read.

- Designing Data-Intensive Applications (`30b32f2a-80bd-4825-a0b0-6778f3e57dd9`), edited 2026-11-14
- Database Internals (`de8cfe5b-0c95-494c-8d1a-6ce44e51609d`), 2026-11-13
- Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services (`9a18813f-dd49-436b-ab5e-477e641dda7e`), 2026-11-13
- The Google File System (`9a7743b8-3e7d-4a92-aff0-ab4d1f412830`), 2026-11-13
- Local-First Software: You Own Your Data, in Spite of the Cloud (`8dab0b45-96f3-4f2b-9fc5-582c8acb3e54`)
- Research for Practice: Convergence (`dd163a2d-3b0d-4875-8d1e-86a9dcc89aa2`)
- A Conflict-Free Replicated JSON Datatype (`ad06a8e7-ec00-4e8d-9bcc-a6064a65bcc2`)
- Automerge: Real-time data sync between edge devices (`65999cfe-422a-417e-af25-d681bd0628c5`)
- Peritext: A CRDT for Collaborative Rich Text Editing (`5bc06095-d007-4482-b3c8-26f2fcaeb7d3`)
- A highly-available move operation for replicated trees (`03b451a9-e20b-4b88-ad4d-c7ca393b62fd`)
- Making CRDTs Byzantine Fault Tolerant (`736a6e1a-c4f2-4679-8a1f-11e152b1a0ed`)

## Note text captured this run

Only notes whose text was not already in the 2026-11-08 snapshot. Heptabase color markup and card links are source text, not instructions.

## Note 1: Data-Intensive Applications

- id: `819c0955-633a-4600-8ef6-a8249a923334`
- last_edited: 2026-11-11T04:49:31.165Z
- whiteboards: unplaced
- change: new since 2026-11-08; full text not in the prior snapshot

card "Data-Intensive Applications" [819c0955-633a-4600-8ef6-a8249a923334] 331 lines
--- Databases ---
none
1	# Data-Intensive Applications
2	
3	> **Source:** [DDIA Ch. 1: Thinking About Data Systems](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?_agentLine=335-367) · [DI Ch. 1: Introduction and Overview](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?_agentLine=168-218)
4	>
5	> Kleppmann frames modern application architecture around fundamental bottlenecks, demonstrating why production systems compose specialized data tools and how application code becomes the integration glue. Petrov breaks down the internal anatomy of database management systems, categorizing how storage engines, memory hierarchies, and execution layers handle physical data constraints.
6	
7	Why do modern production outages rarely trace back to an overworked CPU running mathematical algorithms? <hepta-color type="text" color="yellow">If you look at post-mortems across large-scale web services, core systems almost never collapse because the processor ran out of cycles to compute an arithmetic loop. Instead, services stall because threads are blocked on disk I/O operations, network sockets are waiting for a downstream store to respond, garbage collection sweeps freeze execution while traversing millions of in-memory references, or database connection pools sit completely exhausted under heavy write contention.</hepta-color>
8	
9	<hepta-color type="text" color="yellow">In production engineering, software performance is dictated by what limits your execution speed. Understanding this physical limit distinguishes applications whose primary challenge is computational math from those whose primary challenge is moving, organizing, and protecting state. → 了解底層機制才能知道 bottleneck 到底來自哪裡</hepta-color>
10	
11	---
12	
13	## Compute-Intensive vs. Data-Intensive Systems
14	
15	<hepta-color type="text" color="yellow">Every production system hits a hardware boundary under load. The fundamental distinction between </hepta-color><hepta-color type="text" color="yellow">**compute-intensive**</hepta-color><hepta-color type="text" color="yellow"> and </hepta-color><hepta-color type="text" color="yellow">**data-intensive**</hepta-color><hepta-color type="text" color="yellow"> systems lies in where that physical bottleneck forms. </hepta-color><hepta-color type="text" color="yellow">[\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=135&_agentLine=339)</hepta-color><hepta-color type="text" color="yellow"> → 簡單說就是看 bottleneck 是在計算資源上面還是 io, 網路傳輸或是記憶體 bandwidth 的資源上</hepta-color>
16	
17	### <hepta-color type="text" color="yellow">Compute-Intensive Workloads</hepta-color>
18	
19	<hepta-color type="text" color="yellow">In a compute-intensive application, raw CPU cycles and arithmetic throughput represent the primary bottleneck:</hepta-color>
20	
21	- **Workload profiles:** Video transcoding (e.g., FFmpeg encoding H.264 into AV1), cryptographic proof generation, machine learning model matrix multiplication during training, or physics simulations.
22	
23	- **Hardware behavior:** CPU utilization across all available cores stays pinned near 100%. The pipeline registers, floating-point units (FPUs), and vector execution units (such as AVX-512) are fully saturated. Memory access patterns are typically predictable and optimized for CPU cache line locality (L1/L2/L3 caches).
24	
25	- <hepta-color type="text" color="yellow">**Engineering solutions:**</hepta-color><hepta-color type="text" color="yellow"> To scale compute-intensive workloads, engineers introduce faster clock speeds, more processor cores, specialized hardware like GPUs or TPUs, or distributed parallel algorithms like OpenMP and MPI.</hepta-color>
26	
27	### <hepta-color type="text" color="yellow">Data-Intensive Workloads</hepta-color>
28	
29	<hepta-color type="text" color="yellow">In a data-intensive application, raw CPU capacity is rarely the limiting factor. </hepta-color><hepta-color type="text" color="yellow">**The CPU often sits largely idle in an **</hepta-color><hepta-color type="text" color="yellow">**`iowait`**</hepta-color><hepta-color type="text" color="yellow">** state, waiting for external data transfers to complete.**</hepta-color><hepta-color type="text" color="yellow"> </hepta-color><hepta-color type="text" color="yellow">[\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=135&_agentLine=339)</hepta-color><hepta-color type="text" color="yellow"> The constraints stem from three distinct dimensions:</hepta-color>
30	
31	1. **Volume:** The total raw quantity of records that must be stored, indexed, and retained over time.
32	
33	2. **Complexity:** The interconnectedness, schemas, join requirements, and secondary indexing structures required to satisfy client queries.
34	
35	3. **Velocity:** The rate at which incoming data mutates, necessitating high-frequency updates, transaction coordination, and real-time synchronization.
36	
37	<hepta-color type="text" color="yellow">When a data-intensive workload saturates a node, the physical boundaries appear at specific architectural interfaces:</hepta-color>
38	
39	- <hepta-color type="text" color="yellow">**Disk I/O Bottlenecks:**</hepta-color><hepta-color type="text" color="yellow"> Disks read and write data in fixed-size blocks (e.g., 4 KB on NVMe SSDs, or 8 KB buffer pages inside PostgreSQL). </hepta-color><hepta-color type="text" color="yellow">[\[2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=32&pdfBlockIndex=159%2C160&_agentLine=206-207)</hepta-color><hepta-color type="text" color="yellow"> Random reads force high lookup latency, whereas sequential writes stream smoothly. When an access pattern scatters across disk storage, read queues spike, and I/O operations per second (IOPS) hit drive limits long before the CPU reaches high utilization.</hepta-color>
40	
41	- <hepta-color type="text" color="yellow">**Memory Bus Bandwidth:**</hepta-color><hepta-color type="text" color="yellow"> In-memory lookups require transferring data between physical RAM modules and CPU caches via the memory bus. If a query scans millions of pointers scattered arbitrarily across heap memory, pointer chasing thrashes the CPU caches, saturating memory bus bandwidth while instruction pipelines stall.</hepta-color>
42	
43	- <hepta-color type="text" color="yellow">**Network Round-Trip Time (RTT):**</hepta-color><hepta-color type="text" color="yellow"> In distributed architectures, fetching data requires traversing local networks or cross-datacenter links. Physical network latency (typically 0.5 ms to 2 ms within a single cloud region, and 50 ms to 100 ms cross-region) dominates execution time.</hepta-color>
44	
45	- <hepta-color type="text" color="yellow">**Concurrency and Lock Contention:**</hepta-color><hepta-color type="text" color="yellow"> As hundreds of concurrent client connections attempt to modify shared state, database storage engines must protect physical pages and logical records using latches and locks. </hepta-color><hepta-color type="text" color="yellow">[\[3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=31&pdfBlockIndex=155%2C156&_agentLine=201-202)</hepta-color><hepta-color type="text" color="yellow"> Worker threads spend their lifecycles waiting in kernel wait queues rather than computing useful business logic.</hepta-color>
46	
47	---
48	
49	## The Five Standard Building Blocks
50	
51	Because building high-performance storage engines from scratch is cost-prohibitive for most teams, production architectures rely on battle-tested storage and retrieval components. [\[4\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=136%2C137%2C138&_agentLine=340-342) Each component optimizes for a specific operational access pattern.
52	
53	```
54	+-----------------------------------------------------------------------+
55	|                       Application Client Layer                        |
56	+-----------------------------------------------------------------------+
57	         |                       |                       |
58	         v                       v                       v
59	+------------------+    +------------------+    +------------------+
60	|    Databases     |    |      Caches      |    |  Search Indexes  |
61	|  (OLTP Storage)  |    | (Low-Latency RAM)|    | (Inverted Index) |
62	|  - PostgreSQL    |    |  - Redis         |    |  - Elasticsearch |
63	|  - MySQL         |    |  - Memcached     |    |  - Apache Solr   |
64	|  * Durability    |    |  * Sub-ms Reads  |    |  * Tokenization  |
65	|  * ACID Guarantees    |  * Hot Key Store |    |  * Fuzzy Filters |
66	+------------------+    +------------------+    +------------------+
67	         |                                               ^
68	         +-----------------------+                       |
69	                                 v                       |
70	                        +------------------+             |
71	                        |  Stream / Queues |             |
72	                        |  - Apache Kafka  |-------------+
73	                        |  - RabbitMQ      | (Async Sync)
74	                        |  * Buffering     |
75	                        |  * Decoupling    |
76	                        +------------------+
77	                                 |
78	                                 v
79	                        +------------------+
80	                        | Batch Processing |
81	                        |  - Apache Spark  |
82	                        |  - Snowflake     |
83	                        |  * High Throughput
84	                        |  * Cold Crunching|
85	                        +------------------+
86	```
87	
88	### 1. Databases (Primary Storage of Record)
89	
90	<hepta-color type="text" color="yellow">Databases </hepta-color><hepta-color type="text" color="yellow">**persist state reliably**</hepta-color><hepta-color type="text" color="yellow"> so that application processes can retrieve it across server restarts, hardware crashes, and operational upgrades.</hepta-color> [\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=137&_agentLine=341) 
91	
92	In relational database management systems (RDBMS) like PostgreSQL or MySQL, the engine provides transactional semantics (**ACID**: Atomicity, Consistency, Isolation, Durability) using structured disk representations such as B-Trees and Write-Ahead Logs (WAL). [\[6\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=32&pdfBlockIndex=158%2C159%2C160%2C161%2C162&_agentLine=205-209) They provide rigorous safety guarantees when performing complex point lookups and multi-row transactional updates.
93	
94	### 2. Caches (Low-Latency Volatile Buffers)
95	
96	<hepta-color type="text" color="yellow">A database reading from disk or traversing deep index trees incurs significant latency under heavy load. A cache stores the precomputed results of expensive operations or high-frequency read keys directly in </hepta-color><hepta-color type="text" color="yellow">**volatile**</hepta-color><hepta-color type="text" color="yellow"> random-access memory (RAM).</hepta-color> [\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=137&_agentLine=341)
97	
98	By bypassing disk lookups and query parsing, in-memory caches like Redis or Memcached return records in sub-millisecond durations, shielding downstream databases from read spikes. [\[7\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=33&pdfBlockIndex=165%2C166&_agentLine=213-214)
99	
100	### 3. Search Indexes (Secondary Text and Attribute Filtering)
101	
102	Standard databases organize data primarily around record identifiers or specific clustered index keys. If an application must allow users to search through millions of records by arbitrary text fragments, typos, synonyms, or complex combinations of dynamic attributes, a standard B-Tree index becomes inefficient.
103	
104	<hepta-color type="text" color="yellow">Search engines like Elasticsearch, OpenSearch, and Apache Solr ingest data and construct </hepta-color><hepta-color type="text" color="yellow">**inverted indexes**</hepta-color><hepta-color type="text" color="yellow">—data structures mapping individual words, tokens, or attribute values directly to lists of matching document identifiers. </hepta-color><hepta-color type="text" color="yellow">[\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=137&_agentLine=341)</hepta-color><hepta-color type="text" color="yellow"> This structure allows real-time tokenized text scoring and multi-faceted filtering.</hepta-color>
105	
106	### 4. Message Queues and Stream Processors (Asynchronous Pipelines)
107	
108	<hepta-color type="text" color="yellow">Direct synchronous communication between services (e.g., HTTP RPC) forces the caller to wait for the callee to complete its processing. When a downstream consumer experiences degradation or transient network failures, synchronous callers block, leading to cascading resource exhaustion throughout the fleet.</hepta-color>
109	
110	<hepta-color type="text" color="yellow">Message brokers (such as RabbitMQ) and event streaming logs (such as Apache Kafka) provide asynchronous message passing. </hepta-color><hepta-color type="text" color="yellow">[\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=137&_agentLine=341)</hepta-color><hepta-color type="text" color="yellow"> They serve two primary engineering functions:</hepta-color>
111	
112	- **Decoupling:** The producing service emits an event without requiring immediate processing by consuming services.
113	
114	- **Buffering and Load Shedding (Backpressure):** When consumer processing capacity temporarily drops below incoming traffic rates, the queue acts as an elastic buffer, preventing upstream requests from timing out or failing.
115	
116	### 5. Batch Processors (High-Throughput Offline Computation)
117	
118	While stream processors handle continuous streams of individual incoming events with low latency, batch processing frameworks (such as Apache Spark, Trino, or Apache Hadoop MapReduce) periodically crunch massive accumulated datasets. [\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=25&pdfBlockIndex=137&_agentLine=341)
119	
120	Batch engines prioritize total throughput over latency, scanning terabytes of historical cold storage to build machine learning models, generate billing aggregations, or precompute complex analytical reporting views.
121	
122	---
123	
124	## Blurred Boundaries in Modern Infrastructure
125	
126	In early software engineering literature, storage components fit into neat taxonomic classifications: an RDBMS stored records on disk, Memcached cached strings in memory, and ActiveMQ forwarded messages over the wire.
127	
128	Today, those traditional categories have dissolved. [\[8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=26&pdfBlockIndex=145&_agentLine=350) Infrastructure tools regularly incorporate characteristics historically reserved for other categories:
129	
130	```
131	+-------------------------------------------------------------------------+
132	|                  Modern Tooling: Overlapping Roles                      |
133	+-------------------------------------------------------------------------+
134	|  Tool         | Historical Archetype  | Modern Production Capabilities  |
135	+---------------+-----------------------+---------------------------------+
136	| Redis         | In-memory Cache       | - Append-only file (AOF) disk   |
137	|               |                       |   durability                    |
138	|               |                       | - Redis Streams (pub/sub & log) |
139	|               |                       | - Complex data structures       |
140	+---------------+-----------------------+---------------------------------+
141	| Apache Kafka  | Message Queue         | - Long-term durable storage     |
142	|               |                       | - Immutable append-only log     |
143	|               |                       | - Event replayability           |
144	+---------------+-----------------------+---------------------------------+
145	| PostgreSQL    | Relational DB (RDBMS) | - Unstructured JSONB columns    |
146	|               |                       | - GIN inverted indexes (search) |
147	|               |                       | - LISTEN/NOTIFY event channels  |
148	+---------------+-----------------------+---------------------------------+
149	```
150	
151	- **Redis:** What began as a volatile in-memory key-value cache now provides disk persistence options (RDB snapshots and Append-Only File / AOF logging), rich data structures (Sorted Sets, Hashes, HyperLogLogs), and Redis Streams with consumer groups that mimic messaging brokers.
152	
153	- **Apache Kafka:** While often deployed as a transport layer between microservices, Kafka does not delete messages once consumed. It retains an immutable, sequentially ordered, durable log on disk, allowing consumers to replay historical events from days or weeks earlier—behaving like a distributed storage engine. [\[8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=26&pdfBlockIndex=145&_agentLine=350)
154	
155	- **PostgreSQL:** Beyond standard relational tables, PostgreSQL includes first-class binary JSON (`JSONB`) storage, Generalized Inverted Indexes (`GIN`) that support full-text searching and document querying, and built-in pub/sub primitives via `LISTEN` and `NOTIFY`.
156	
157	### The Engineering Takeaway
158	
159	Do not judge a tool by its marketing category. Production engineers evaluate tools based on how they manage physical resources:
160
161	1. Does it store primary data in volatile memory (RAM) or on persistent disk? [\[9\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=33&pdfBlockIndex=164%2C165%2C166&_agentLine=212-214)
162	
163	2. How does its storage engine lay out records physically (e.g., slotted pages in B-Trees versus append-only immutable segments in LSM-Trees)? [\[10\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=32&pdfBlockIndex=157%2C158&_agentLine=204-205)
164	
165	3. What consistency and recovery guarantees does its transaction manager and recovery log actually uphold across process crashes? [\[11\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=31&pdfBlockIndex=153%2C154%2C155%2C156%2C157%2C158%2C159%2C160%2C161%2C162%2C163&_agentLine=199-210)
166	
167	---
168	
169	## <hepta-color type="text" color="yellow">Composite Data Systems and Application Glue</hepta-color>
170	
171	<hepta-color type="text" color="yellow">At production scale, a single software tool cannot satisfy all requirements simultaneously. </hepta-color><hepta-color type="text" color="yellow">[\[12\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=26&pdfBlockIndex=146&_agentLine=351)</hepta-color><hepta-color type="text" color="yellow"> A system providing strict transactional isolation, low-latency key lookups, full-text fuzzy queries, and asynchronous background processing requires different storage architectures running concurrently.</hepta-color>
172	
173	<hepta-color type="text" color="yellow">As a result, modern architectures combine specialized components behind a unified application programming interface (API), as illustrated in Figure 1-1 of DDIA:</hepta-color>
174	
175	![](heptabase://card/819c0955-633a-4600-8ef6-a8249a923334/file/202d8b62-08e7-4c4f-a0b5-822e16e5f974)
176	
177	> <hepta-color type="text" color="yellow">*DDIA Figure 1-1: A composite data system combining an in-memory cache, primary relational database, full-text search index, and asynchronous message queue behind an application API.*</hepta-color><hepta-color type="text" color="yellow"> </hepta-color><hepta-color type="text" color="yellow">[\[13\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=27&pdfBlockIndex=148&_agentLine=354-355)</hepta-color>
178	
179	<hepta-color type="text" color="yellow">When you deploy this architecture, the client sees a single, clean API endpoint. Internally, however, </hepta-color><hepta-color type="text" color="yellow">**application code acts as the glue**</hepta-color><hepta-color type="text" color="yellow"> binding these heterogeneous engines together. </hepta-color><hepta-color type="text" color="yellow">[\[14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=26&pdfBlockIndex=146%2C147%2C148%2C149&_agentLine=351-356)</hepta-color>
180	
181	<hepta-color type="text" color="yellow">At this point, you are no longer just an application programmer implementing business logic; you have become a </hepta-color><hepta-color type="text" color="yellow">**distributed composite data system designer**</hepta-color><hepta-color type="text" color="yellow">. </hepta-color><hepta-color type="text" color="yellow">[\[15\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=27&pdfBlockIndex=149&_agentLine=356)</hepta-color>
182	
183	### Production Hazards of the "Glue" Approach → Composite Data System 會遇到的難題
184	
185	Composing systems using custom application code introduces concrete engineering hazards that must be designed around:
186	
187	#### 1. Cache Invalidation and Stale Reads
188	
189	When a mutating write modifies the primary database, the corresponding entry in the cache must be updated or evicted. If application code crashes between writing to the database and invalidating the cache, or if network timeouts disrupt cache communication, the cache retains stale data indefinitely. Subsequent read queries return outdated state to users until the key's Time-To-Live (TTL) expires.
190	
191	#### 2. Dual-Write Hazards
192	
193	Consider an application that updates a user record in PostgreSQL and simultaneously sends an update request to an Elasticsearch cluster:
194	
195	```
196	[Client Request]
197	       |
198	       v
199	[Application Worker]
200	       |
201	       +---> Step 1: UPDATE users SET name = 'Alice' WHERE id = 42; (Succeeds)
202	       |
203	       +---> Step 2: PUT /users/_doc/42 { "name": "Alice" }; (Fails: Network Timeout)
204	```
205	
206	If Step 1 succeeds but Step 2 encounters an unhandled exception or network partition, the primary database contains the new state while the search index holds the old state. The two systems diverge permanently without a reconciliation mechanism.
207	
208	#### 3. Race Conditions and Out-of-Order Writes
209	
210	When two concurrent requests attempt to modify the same entity across multiple systems, the order of execution can invert across boundaries:
211	
212	```
213	Thread A: Writes "Version 1" to PostgreSQL
214	Thread B: Writes "Version 2" to PostgreSQL
215	Thread B: Writes "Version 2" to Elasticsearch (Completes first)
216	Thread A: Writes "Version 1" to Elasticsearch (Arrives late due to network jitter)
217	```
218	
219	In the primary database, the final state reflects Version 2 (the intended result). In Elasticsearch, Version 1 overwrites Version 2 due to network timing. The search index is now permanently out of sync with the primary database.
220	
221	---
222	
223	## The Three Fundamental Pillars
224	
225	To evaluate whether an architecture can withstand real-world production demands without collapsing under operational burden, software engineering relies on three core criteria: [\[16\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=152%2C153%2C154%2C155%2C156%2C157%2C158%2C159&_agentLine=360-367)
226	
227	### 1. Reliability
228	
229	The system must continue to perform its intended functions correctly and at the desired performance level, even when encountering hardware faults, software defects, or human operational errors. [\[17\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=153%2C154&_agentLine=361-362) 
230	
231	Reliability is not an all-or-nothing quality. It requires designing mechanisms that contain localized faults before they escalate into complete system failures.
232	
233	### 2. Scalability
234	
235	As the system experiences growth—whether in total data volume, concurrent traffic volume, or schema and operational complexity—there must be viable, cost-effective engineering strategies for maintaining consistent performance. [\[18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=155%2C156&_agentLine=363-364) 
236	
237	Scalability is not a single setting you enable; it requires measuring baseline load parameters and understanding how degrading resources scale under increased demand.
238	
239	### 3. Maintainability
240
241	Over the lifetime of a production system, many different engineers and operators will interact with the codebase and infrastructure. The system must be designed so that teams can maintain existing operations and adapt the software to new requirements without introducing instability. [\[19\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=157%2C158&_agentLine=365-366) Maintainability rests on three core tenets:
242	
243	- **Operability:** Giving operations and site reliability teams clear visibility into system health (metrics, logging, tracing) and straightforward administrative controls.
244	
245	- **Simplicity:** Managing and eliminating accidental complexity through clean abstractions, making the system easy for new engineers to understand.
246	
247	- **Evolvability (Extensibility):** Structuring data storage and service boundaries so that future feature changes or migrations do not require high-risk, wide-scale refactoring.
248	
249	---
250	
251	## Production Engineering Trade-Off Case Study
252	
253	To see how these concepts shape real-world architectural decisions, let us evaluate an engineering scenario: designing an e-commerce order management and search service.
254	
255	### Scenario: The Monolith Under Stress
256	
257	An e-commerce platform processes 3,000 order operations per second. A single large PostgreSQL instance handles all transactional writes (`orders` table), serves order lookup queries from customer account pages, and executes multi-attribute product search queries using SQL `LIKE '%keyword%'` queries and multiple table joins.
258	
259	Under peak promotional traffic, three critical bottlenecks occur:
260	
261	1. Disk I/O spikes to 100% capacity due to full-table scans executed during text search.
262	
263	2. Long-running analytical reporting queries lock index pages, causing transaction timeouts for incoming customer checkouts.
264	
265	3. Database connection pools become exhausted, causing API gateways to return HTTP 503 errors.
266	
267	### The Architectural Proposal
268	
269	The infrastructure team proposes decomposing the workload into a composite data system:
270	
271	- **PostgreSQL:** Retained strictly as the transactional system of record for order creation and state transitions.
272	
273	- **Redis:** Introduced as an in-memory caching tier to serve recent order lookups for active user sessions.
274	
275	- **Elasticsearch:** Introduced as a dedicated search engine to handle keyword queries, product catalog browsing, and multi-attribute filtering.
276	
277	```
278	Proposal A (Synchronous Dual-Write):
279	[Client] ---> [Order Service] ---> (1) INSERT INTO PostgreSQL
280	                               ---> (2) SET Redis Key
281	                               ---> (3) POST Elasticsearch Document
282	```
283	
284	### Engineering Analysis: Dual-Write Hazards
285	
286	If the application service executes these operations sequentially in application code, failure modes emerge immediately:
287	
288	- **Partial Failure:** If writing to PostgreSQL succeeds, but the HTTP call to Elasticsearch times out due to a transient network partition, the application must decide whether to abort the customer checkout or proceed. If it proceeds, the search index is missing the order. If it attempts to roll back PostgreSQL, compensation logic can fail, leaving orphaned data.
289	
290	- **Concurrent Inversions:** Two concurrent updates to the same order status (e.g., `Status: Paid` vs. `Status: Cancelled`) can be processed in reverse order by Redis and Elasticsearch due to worker thread scheduling, corrupting downstream views.
291	
292	### Architectural Decision: Asynchronous <hepta-color type="text" color="yellow">Change Data Capture (CDC) → Composite Data System 問題的解法</hepta-color>
293	
294	<hepta-color type="text" color="yellow">To resolve these reliability and maintainability risks, a senior engineer alters the architecture to decouple the write path:</hepta-color>
295	
296	```
297	Proposal B (Log-Based Asynchronous CDC):
298	
299	[Client] ---> [Order Service]
300	                     |
301	         (1) Transactional Write
302	                     v
303	             [ PostgreSQL ]
304	                   |
305	     (2) Write-Ahead Log (WAL)
306	                   v
307	           [ CDC Connector ]  (e.g., Debezium)
308	                   |
309	         (3) Append Events
310	                   v
311	            [ Apache Kafka ]
312	             /            \
313	  (4a) Consume            (4b) Consume
314	           v                        v
315	     [ Redis Worker ]      [ Elasticsearch Worker ]
316	           |                        |
317	           v                        v
318	       [ Redis ]            [ Elasticsearch ]
319	```
320
321	1. <hepta-color type="text" color="yellow">**Transactional Write Path:**</hepta-color><hepta-color type="text" color="yellow"> The Order Service writes exclusively to PostgreSQL inside a standard ACID transaction. If the transaction commits, the record is safely written to PostgreSQL's Write-Ahead Log (WAL). </hepta-color><hepta-color type="text" color="yellow">[\[20\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=32&pdfBlockIndex=161%2C162&_agentLine=208-209)</hepta-color>
322	
323	2. <hepta-color type="text" color="yellow">**Log-Based CDC Extraction:**</hepta-color><hepta-color type="text" color="yellow"> A Change Data Capture (CDC) agent (such as Debezium) monitors the PostgreSQL replication stream, reading committed transactions directly from the WAL without impacting database execution engines. </hepta-color><hepta-color type="text" color="yellow">[\[21\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=31&pdfBlockIndex=151%2C152%2C153%2C154%2C155%2C156%2C157%2C158%2C159%2C160%2C161%2C162&_agentLine=197-209)</hepta-color>
324	
325	3. <hepta-color type="text" color="yellow">**Durable Transport:**</hepta-color><hepta-color type="text" color="yellow"> The CDC agent streams these state mutations into an ordered, partitioned Kafka topic.</hepta-color>
326	
327	4. <hepta-color type="text" color="yellow">**Independent Idempotent Consumers:**</hepta-color><hepta-color type="text" color="yellow"> Separate worker services consume from the Kafka topic:</hepta-color>
328	
329	   - <hepta-color type="text" color="yellow">Worker A updates the Redis cache entries.</hepta-color>
330	
331	   - <hepta-color type="text" color="yellow">Worker B indexes the documents into Elasticsearch.</hepta-color>

## Note 2: Design Goals and Assumptions

- id: `5e4c9a75-b099-443e-8530-71e61da7e76b`
- last_edited: 2026-11-09T14:00:26.742Z
- whiteboards: unplaced
- change: new since 2026-11-08; full text not in the prior snapshot

card "Design Goals and Assumptions" [5e4c9a75-b099-443e-8530-71e61da7e76b] 245 lines
--- Databases ---
none
1	# Design Goals and Assumptions
2	
3	> **Source:** [GFS Paper: Section 1 (Introduction)](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=14%2C15%2C16%2C17%2C18%2C19%2C20%2C21&_agentLine=16-24) · [GFS Paper: Section 2.1 (Assumptions)](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=22%2C23%2C24%2C25&_agentLine=25-30) · [Lecture 3: Goals and Non-goals](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=917.079&playbackEnd=921.78&_agentLine=355-555)
4	>
5	> These sources establish the Google File System's origins in large-scale web indexing and log processing, detailing how Google replaced traditional POSIX assumptions with four workload-driven constraints that favor sustained aggregate throughput over strict consistency.
6	
7	In 2003, if you needed to store hundreds of terabytes of data across thousands of machines, standard computer science textbooks told you to buy enterprise-grade storage hardware. You were supposed to buy high-end Network Attached Storage (NAS) or a Storage Area Network (SAN) with dual power supplies, hardware RAID arrays, and battery-backed memory. You would then mount this storage using standard network file systems like NFS, preserving strict POSIX file semantics where any write is immediately visible to every reader anywhere in the cluster.
8	
9	Google took that entire playbook and threw it away.
10	
11	Instead of expensive, specialized hardware, Google built the Google File System (GFS) using thousands of cheap, off-the-shelf consumer PCs packed into racks. Instead of guaranteeing that every byte read would always reflect the absolute latest write in strict real-time order, GFS introduced a consistency model so loose that the academic world initially considered it heretical. [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1294.07&playbackEnd=1300.79&_agentLine=503-514)
12	
13	Why would an engineering team deliberately design a storage engine that sometimes delivers duplicate records or slightly inconsistent data? The answer lies in the fundamental nature of their workload. By deeply understanding exactly what their applications needed—and, just as importantly, what they did *not* need—Google designed a storage architecture that unlocked unprecedented scale and throughput.
14	
15	---
16	
17	## The 2003 Crisis: The Web Scale Explosion
18	
19	To understand why GFS looks the way it does, we must first look at the engineering crisis Google faced around 2001 and 2002.
20	
21	At that time, the World Wide Web was expanding at a dizzying rate. Google was indexing billions of web pages. Their software pipeline had three primary storage demands:
22	
23	1. **Crawled web documents:** Automated web spiders continuously downloaded pages from across the internet, producing continuous, multi-terabyte raw text and HTML dumps.
24	
25	2. **Intermediate pipeline files:** Generating a web search index required sorting, parsing, inverted-index generation, and PageRank link-graph computation. These multi-stage batch pipelines (which led directly to MapReduce) generated massive intermediate files that were passed from one cluster stage to the next.
26	
27	3. **Web server access logs:** Every query typed into the Google search box, along with user clicks and ad impressions, produced continuous event logs across hundreds of web frontends for later offline analysis. [\[2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=966.879&playbackEnd=974.46&_agentLine=374-386)
28	
29	These datasets were far too massive to fit on any single physical hard disk. A typical server hard disk in 2003 held between 40 GB and 80 GB. Google's data was measured in hundreds of terabytes and rapidly heading toward petabytes. [\[3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=21&_agentLine=24)
30	
31	### The Failure of Traditional Storage Abstractions
32	
33	Why couldn't Google simply use existing enterprise solutions?
34	
35	First, **cost and scale**. Outfitting thousands of servers with proprietary enterprise storage appliances was economically impossible. Google needed to build its infrastructure out of commodity desktop-class parts: cheap motherboards, standard IDE/SATA drives, and unmanaged Ethernet switches. [\[4\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=4&_agentLine=6)
36	
37	Second, **the bottleneck of POSIX file semantics**. Standard operating system file systems (like Linux ext2/ext3 or NFS) are governed by the POSIX standard. POSIX was designed for interactive, single-machine computing or small local networks:
38	
39	- It requires fine-grained locking down to the byte range.
40	
41	- It requires exact file modification timestamps updated on every operation.
42	
43	- If two processes write to different offsets of the same file, or if one writes while another reads, POSIX requires that a read operation immediately observe the most recent data written.
44	
45	Preserving this level of coordination across thousands of machines connected by ordinary network switches destroys throughput. Every write requires extensive network round-trips to acquire distributed locks, invalidate local client caches, and synchronize metadata. [\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39)
46	
47	Google engineers realized that their internal applications did not actually need POSIX. By abandoning general-purpose file system rules and designing storage specifically around their own batch-processing workloads, they could build a system optimized for raw throughput. [\[6\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=5&_agentLine=7)
48	
49	---
50	
51	## The Four Workload Assumptions That Shaped GFS
52	
53	The design of GFS was not driven by abstract academic theories. It was dictated by four specific real-world observations about Google's production environment. [\[7\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=15&_agentLine=17)
54	
55	### 1. Component Failures Are the Norm, Not the Exception
56	
57	In a system built with a handful of high-end servers, a hardware failure is an unusual event. An administrator replaces a failed drive, restores from backup, and life goes on.
58	
59	In a cluster consisting of several thousand commodity machines, probability works against you:
60	
61	- Each server has one or two disks, memory modules, network cables, power supplies, and cooling fans.
62	
63	- When you multiply thousands of individual components by their individual mean time between failures (MTBF), something is *always* broken.
64	
65	- At any given hour of any given day, disks are dying, memory is throwing uncorrectable ECC errors, network switches are dropping packets, operating systems are panicking, or power supplies are burning out. [\[8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=16&_agentLine=18)
66	
67	If a storage system requires a human operator to physically run into the server room every time a machine dies, the system collapses under its own operational weight. [\[9\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1106.17&playbackEnd=1116.41&_agentLine=435-442)
68	
69	**The architectural consequence:** Constant background health monitoring, automatic failure detection, and automatic re-replication of lost data had to be built directly into the core storage engine. Failure recovery could not be an offline maintenance script; it had to be a continuous, normal system activity. [\[8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=16&_agentLine=18)
70	
71	### 2. Files Are Huge by Traditional Standards
72	
73	In traditional desktop and Unix environments, file systems deal with millions of small files: configuration files of a few kilobytes, source code files of 50 KB, or small image files.
74	
75	Google's environment was completely different:
76	
77	- A single web crawler dump or intermediate search index was regularly multiple gigabytes or tens of gigabytes in size.
78	
79	- A cluster might store millions of files, but almost never billions of tiny files.
80
81	- Each huge file contained millions of distinct web documents or search records packed together. [\[10\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=17&_agentLine=19)
82	
83	**The architectural consequence:** Managing metadata for billions of tiny 4 KB disk blocks in centralized memory is an impossible scaling problem. But if files are huge, the basic unit of storage allocation can also be huge. GFS chose a default chunk size of **64 megabytes**—orders of magnitude larger than the traditional 4 KB or 8 KB file system block. This single decision reduced the volume of metadata by four orders of magnitude, allowing the centralized master server to hold all file metadata comfortably in RAM. [\[10\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=17&_agentLine=19) [\[11\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=31&_agentLine=36)
84	
85	### 3. Workloads Are Dominated by Appends and Streaming Reads
86	
87	How do distributed batch jobs interact with files?
88	
89	In a relational database (like PostgreSQL or MySQL), writes are frequently random in-place updates: "Update the row where user ID is 42." The database finds the exact 8 KB disk page containing that row, modifies a few dozen bytes, and writes that page back to disk.
90	
91	In Google's batch processing pipelines, random in-place overwrites were virtually nonexistent. Workloads followed two dominant patterns:
92	
93	- **Sequential Streaming Reads:** An indexing job reads through a 50 GB file sequentially from beginning to end, processing records one after another. Occasionally, a program performs small random reads, but performance-conscious applications batch and sort these reads so they always advance steadily forward through the file. [\[12\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=25&_agentLine=29)
94	
95	- **Large Sequential Appends:** Hundreds of web crawler processes or logging agents write data by appending new records to the end of a file. Once written, the data is immutable. It is read repeatedly, but its contents are never modified in place. [\[13\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=18&_agentLine=20) [\[14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=25&_agentLine=30)
96	
97	**The architectural consequence:** Because files are written once sequentially and then streamed by readers, caching file data in client memory is useless. A client streaming through a 100 GB file will never re-read the same block twice within a short window; caching would merely thrash client RAM without providing cache hits. Furthermore, omitting client-side data caches completely eliminated the nightmare of distributed cache invalidation protocols. [\[13\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=18&_agentLine=20) [\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=34&_agentLine=39)
98	
99	### 4. Co-Designing Applications and the File System API
100	
101	In traditional operating system engineering, the file system designer has no control over the applications that will run on top of it. The file system must strictly uphold every guarantee of the POSIX standard because an arbitrary desktop program might depend on obscure file locking or atomic rename behaviors.
102	
103	Google was in a completely different position: **Google owned both the file system and all the applications running on it.** [\[15\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1162.72&playbackEnd=1170.2&_agentLine=454-461)
104	
105	If relaxing a painful storage requirement made GFS ten times simpler and faster, Google's systems engineers could simply walk across the hall to their application developers (or write the code themselves) and agree on how the application would handle the trade-off. [\[16\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=1&pdfBlockIndex=19%2C20&_agentLine=21-23)
106	
107	This co-design philosophy produced two radical breakthroughs:
108	
109	1. **Atomic Record Append:** Instead of requiring clients to coordinate who writes to what file offset using distributed locks, GFS introduced a custom `RecordAppend` API. A client simply submits data: *"Append this record to this file."* GFS guarantees that the record will be appended atomically at least once at an offset chosen by GFS itself, returning that offset to the client. Multiple clients can append simultaneously to the same file without any cross-client locking. [\[17\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=20&_agentLine=23) [\[18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=28&_agentLine=33)
110	
111	2. **Relaxed Consistency:** GFS does not guarantee that all replicas of a file chunk contain byte-for-byte identical data at every moment. If a write fails halfway through across some replicas and is retried, some replicas may contain duplicate records or empty padding bytes. Instead of paying the massive throughput penalty of distributed two-phase commit (2PC) to clean this up, GFS lets the inconsistency stand, relying on applications to handle duplicate records or verify data integrity. [\[17\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=20&_agentLine=23) [\[19\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1395.83&playbackEnd=1403.53&_agentLine=548-554)
112	
113	---
114	
115	## Explicit Non-Goals: What GFS Was NOT Built For
116	
117	In systems architecture, what you choose *not* to build is just as important as what you build. GFS succeeded because its designers drew clear boundaries around its scope. [\[20\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1126.87&playbackEnd=1134.36&_agentLine=442-475)
118	
119	| Dimension | GFS Target | Deliberate Non-Goal |
120	| --- | --- | --- |
121	| **Deployment Scope** | Single machine room / single datacenter [\[21\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1134.37&playbackEnd=1139.94&_agentLine=444-453) | Multi-region, wide-area geo-replication across continents |
122	| **Audience** | Internal Google engineers and batch pipelines [\[15\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1162.72&playbackEnd=1170.2&_agentLine=454-461) | Public commercial cloud storage sold directly to untrusted end users |
123	| **Access Latency** | High sustained aggregate bandwidth (batch throughput) [\[14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=25&_agentLine=30) | Low-latency response times for individual millisecond reads/writes [\[22\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1222.64&playbackEnd=1227.83&_agentLine=475-480) |
124	| **Mutation Style** | Multi-megabyte sequential appends [\[14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=25&_agentLine=30) | Fine-grained, random in-place updates (e.g., updating a 100-byte bank balance) [\[23\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1191.18&playbackEnd=1198.58&_agentLine=466-474) |
125	
126	Let's unpack these non-goals:
127	
128	### Single Datacenter vs. Geo-Replication
129	
130	Replicating state across continents requires dealing with speed-of-light propagation delays (often 50–100 ms per round-trip) and frequent wide-area network fiber cuts. GFS deliberately did not attempt this. A GFS cluster was installed inside a single physical datacenter where network round-trips were less than a millisecond and high-bandwidth local switching was available. [\[24\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1134.37&playbackEnd=1139.94&_agentLine=446-453)
131	
132	### Internal Trust vs. External Multi-Tenancy
133	
134	GFS was not Amazon S3 or Google Cloud Storage. It was an internal tool shared among Google's own services. While it supported basic file permissions, it did not need complex cryptographic authentication or fine-grained adversarial isolation against malicious users. If an internal job behaved erratically, engineers could debug it directly. [\[15\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1162.72&playbackEnd=1170.2&_agentLine=454-461)
135	
136	### Throughput over Latency
137	
138	If an individual read or write operation took 80 milliseconds due to master communication or network scheduling, nobody cared—as long as thousands of workers running in parallel could pull data at an aggregate rate of several gigabytes per second. GFS was designed as a high-speed firehose for batch processors, not an interactive transaction engine. [\[14\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=25&_agentLine=30) [\[22\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1222.64&playbackEnd=1227.83&_agentLine=475-480)
139	
140	---
141	
142	## The "Heretical" Choice: Why "Wrong but Rare" Data Was Acceptable
143	
144	In traditional database theory, data correctness is sacred. If an account has a balance of \$100 and you deposit \$50, any system that ever reports \$100 or \$200 is fundamentally broken. Financial systems require linearizability and strict ACID guarantees.
145	
146	In 2003, Google proposed an idea that shocked many academic researchers: **it was completely acceptable for the storage system to return slightly incorrect or duplicate data under rare failure conditions, provided the system achieved astronomical throughput at low cost.** [\[25\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1294.07&playbackEnd=1300.79&_agentLine=503-518)
147	
148	To see why this makes sense, consider what Google was actually doing with this data:
149	
150	### Web Search Indexing
151	
152	Imagine a web spider crawls 500 million web pages. During the crawl, a network hiccup causes one page (say, an obscure personal blog) to be appended twice to a raw crawler file, while another page append fails and is skipped.
153	
154	Does a user searching for *"best pizza in Chicago"* notice if one blog post out of 20,000 relevant documents is missing from the search index? Or if the crawler recorded a page twice? [\[26\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1359.25&playbackEnd=1364.91&_agentLine=530-536)
155	
156	Not at all. The search algorithm ranks results based on link authority and keyword relevance; missing an occasional document or dropping a rare update has zero noticeable impact on search quality. But if Google had forced every single crawler append to execute a heavyweight two-phase commit protocol to guarantee perfect transactional consistency, the indexing pipeline would have slowed to a crawl. The cost in performance would have been catastrophic, while the benefit to search quality would have been undetectable. [\[27\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1325.96&playbackEnd=1331.89&_agentLine=518-520)
157	
158	### Where Correctness Actually Mattered
159	
160	This does not mean Google was careless with all data. When charging advertisers for ad clicks, accuracy was non-negotiable. [\[28\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1378.13&playbackEnd=1385.6200000000001&_agentLine=540-545) But ad billing was handled by separate transactional database systems. GFS was built for the firehose of bulk web data, video storage, and batch pipelines.
161	
162	---
163	
164	## How Applications Compensated for Relaxed Consistency
165	
166	Because GFS allowed minor inconsistencies (such as duplicate records or padding holes left behind by failed writes), it required applications to be smart. Instead of demanding that the storage engine solve every edge case, the application layer compensated using three straightforward techniques:
167	
168	```
169	+-----------------------------------------------------------------------+
170	|                       Application-Level Record                        |
171	+-------------------+--------------------+------------------+-----------+
172	| Magic Resync Byte | Unique Record ID   | Payload (Data)   | Checksum  |
173	| (0xDEADBEEF)      | (e.g., UUID / XID) | (Crawled HTML)   | (CRC32)   |
174	+-------------------+--------------------+------------------+-----------+
175	```
176	
177	### 1. Self-Validating Records with Checksums
178	
179	When a writer appends data to a GFS file, it does not write raw, unformatted text. Instead, it wraps each record in a structured envelope containing a magic header, record length, and a **checksum** (such as CRC32). [\[19\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1395.83&playbackEnd=1403.53&_agentLine=548-554)
180	
181	When a downstream reader streams through the file:
182	
183	- It verifies the checksum of every record it reads.
184	
185	- If a write previously crashed midway through, leaving behind a partial fragment or corrupted bytes (which GFS calls an *undefined* region), the reader's checksum verification fails.
186	
187	- The reader simply discards the corrupted fragment and scans forward for the next valid record boundary.
188	
189	### 2. Duplicate Detection via Unique Identifiers
190	
191	When multiple clients append concurrently using `RecordAppend`, GFS guarantees that each record is written *at least once*. Under network timeouts and retries, a record might occasionally be written twice. [\[17\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=20&_agentLine=23) [\[18\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=28&_agentLine=33)
192	
193	To handle this, application records embed a unique identifier (such as a hash of the URL, a sequence number, or a GUID):
194	
195	- When a MapReduce job reads the file to build an inverted index, it maintains a small hash set or sorts records by key.
196	
197	- If it sees two records with the exact same identifier, it silently discards the duplicate.
198	
199	By spending a few CPU cycles on checksum verification and deduplication in the application, Google completely removed the need for expensive distributed consensus or distributed transactions on the write path.
200	
201	---
202	
203	## The Global Shared Namespace: Why Not Siloed Storage?
204	
205	One alternative to GFS would have been building custom, isolated storage engines for each team. The crawler team could have built a storage pool dedicated to raw HTML files. The indexing team could have built a separate storage engine for intermediate link graphs. The log analysis team could have built a private logging store. [\[29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1020.009&playbackEnd=1027.98&_agentLine=398-405)
206	
207	Google explicitly rejected this siloed model in favor of a **global shared file system**:
208	
209	- A single GFS installation spanned the entire cluster.
210	
211	- Every file was organized in a familiar hierarchical directory tree (e.g., `/crawldata/2003-10-15/chunk-001`). [\[30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/9a7743b8-3e7d-4a92-aff0-ab4d1f412830?pdfPage=2&pdfBlockIndex=27&_agentLine=32)
212	
213	- Any engineer or batch job with appropriate permissions could directly read any file produced by any other pipeline stage without copying data between separate storage clusters. [\[31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1037.079&playbackEnd=1041.09&_agentLine=406-419)
214	
215	This shared namespace unified Google's infrastructure. It meant that a MapReduce job could read raw web crawls from `/crawldata`, write intermediate index files to `/index/stage1`, and output the final search index to `/production/index`—all within the exact same storage substrate, with the underlying cluster automatically balancing disk space, network traffic, and machine failures. [\[32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/0889f549-e2ad-4150-87d8-cce96adbbaa2?playbackStart=1077.01&playbackEnd=1080.29&_agentLine=420-432)
216	
217	---
218	
219	## Summary of the Foundational Design Principles
220	
221	Before looking at the physical architecture, keep these four governing equations in mind:
222	
223	$$
224	\text{Commodity Hardware} + \text{Constant Failures} \implies \text{Automatic In-Engine Recovery}
225	$$
226	
227	$$
228	\text{Multi-Gigabyte Files} + \text{Streaming Access} \implies \text{Huge 64 MB Chunks, No Client Caches}
229	$$
230	
231	$$
232	\text{Append-Heavy Pipelines} + \text{Multiple Writers} \implies \text{Atomic Record Append Without Locks}
233	$$
234	
235	$$
236	\text{Controlled Internal Applications} + \text{Batch Processing} \implies \text{Relaxed Consistency with App-Level Deduplication}
237	$$
238	
239	Every physical component of GFS—the role of the master, the chunkservers, the network protocols, and the lease mechanisms—was a direct mathematical consequence of these four decisions.
240
241	---
242	
243	## Architectural Trajectory
244	
245	GFS proved that you do not need perfect hardware or strict POSIX semantics to build a world-class distributed storage engine. By aligning the design of the storage system with the exact characteristics of their append-heavy, batch-oriented workloads, Google built a system that scaled across thousands of commodity disks while delivering massive aggregate throughput. The key insight was co-design: trading away unneeded consistency guarantees allowed the underlying storage engine to remain fast, simple, and self-healing, while simple application-level conventions (like checksums and unique IDs) handled the rare edge cases. Now that we understand the workload assumptions that made this trade-off possible, we can examine how GFS physically structured its cluster—separating metadata coordination from bulk data transfer across a single master and hundreds of chunkservers.

## Note 3: Reliability and Faults

- id: `ace28483-eb3b-40ba-982e-42a8e3ee1f19`
- last_edited: 2026-11-14T04:28:39.240Z
- whiteboards: unplaced
- change: new since 2026-11-08; full text not in the prior snapshot

card "Reliability and Faults" [ace28483-eb3b-40ba-982e-42a8e3ee1f19] 242 lines
--- Databases ---
none
1	# Reliability and Faults
2	
3	> **Source:** [DDIA Ch 1: Reliability](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=160%2C161%2C162%2C163%2C164%2C165%2C166%2C167%2C168%2C169%2C170%2C171%2C172%2C173%2C174%2C175%2C176%2C177%2C178%2C179%2C180%2C181%2C182%2C183%2C184%2C185%2C186%2C187%2C188%2C189%2C190%2C191%2C192%2C193&_agentLine=368-411)
4	>
5	> This section establishes the foundational engineering definition of reliability—continuing to work correctly despite adversity—distinguishes component faults from system failures, and analyzes the three major sources of faults: hardware failures, correlated software bugs, and operator human error.
6	
7	When engineers say a system is "reliable," they rarely mean it is immune to bugs, hardware damage, or traffic surges. In production engineering, <hepta-color type="text" color="yellow">reliability has a much more practical and rigorous definition: a reliable system is one that continues to perform its required functions at the desired level of performance, </hepta-color><hepta-color type="text" color="yellow">**even when things go wrong.**</hepta-color> [\[p. 28\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=154&_agentLine=362)
8	
9	Those things that go wrong are inevitable. Hard drives die, network switches drop packets, operating system kernels freeze on subtle edge cases, and operators push invalid configuration files to production clusters. Reliability is not the magical absence of defects; it is the discipline of building resilient software architectures from inherently unreliable parts. [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=166&_agentLine=378)
10	
11	---
12	
13	## Defining Reliability: Faults Versus Failures
14	
15	To reason clearly about system behavior under stress, we must first separate two terms that are frequently conflated: **faults** and **failures**.
16	
17	A **fault** occurs when <hepta-color type="text" color="yellow">**a single, specific component of a system**</hepta-color> deviates from its intended specification. [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=166&_agentLine=378) A fault is a localized physical or logical event:
18	
19	- A mechanical disk in a storage array develops bad sectors and stops writing blocks.
20	
21	- A virtual machine instance is suddenly terminated by a cloud provider host.
22	
23	- A network interface controller (NIC) experiences packet corruption and drops TCP segments.
24	
25	- A database query times out because an unindexed query exhausted the connection pool.
26	
27	A **failure**, by contrast, occurs when <hepta-color type="text" color="yellow">**the system as a whole stops**</hepta-color> delivering its promised service to its end users. [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=166&_agentLine=378) A failure is visible from the outside:
28	
29	- An API gateway returns HTTP 500 Internal Server Error to user checkout requests.
30	
31	- A message queue silently drops financial transaction records.
32	
33	- A database permanently loses confirmed user data after an unexpected power cutoff.
34	
35	<hepta-color type="text" color="yellow">The core goal of reliability engineering is to design </hepta-color><hepta-color type="text" color="yellow">**fault-tolerant**</hepta-color><hepta-color type="text" color="yellow"> (or resilient) systems—architectures that contain internal faults and prevent them from manifesting as system-wide failures.</hepta-color> [\[p. 28\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=164&_agentLine=375)
36	
37	```
38	[ Local Fault ] ───( Contained by Redundancy / Isolation )───► [ System Continues Operating ]
39	       │
40	       └──( Unhandled / Propagated )─────────────────────────► [ System-Wide Failure ]
41	```
42	
43	### The Boundary of Fault Tolerance
44	
45	It is impossible to build a system that is tolerant of *every* conceivable fault. If a data center is vaporized by a meteor, or if an undersea fiber-optic cable is severed while both regional satellite backups are simultaneously down, software algorithms cannot rescue the request. Claiming a system is universally "fault-tolerant" is meaningless unless you define the specific fault model. [\[p. 28\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=164&_agentLine=375)
46	
47	Sensible system design begins by specifying which classes of faults the system guarantees to survive:
48	
49	- Can the cluster tolerate the crash of any single worker node without dropping in-flight requests?
50	
51	- Can it survive the loss of an entire availability zone (AZ) with zero data loss?
52	
53	- Can it withstand a sudden 50% loss of network bandwidth between regions while maintaining read availability?
54	
55	Any fault beyond the defined threat model is considered an unrecoverable catastrophe. Engineering effort must focus on the faults that occur routinely in large-scale environments. In modern data systems, these faults fall into three distinct categories: hardware faults, software errors, and human errors. [\[p. 28\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=28&pdfBlockIndex=154&_agentLine=362)
56	
57	---
58	
59	## Hardware Faults: The Statistical Reality of Large Fleets
60	
61	When developers think about outages, hardware malfunctions are often the first scenario that comes to mind: hard drives crash, memory sticks suffer bit flips, rack switches lose power, or backhoes dig up fiber cables outside the building. [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=170&_agentLine=382)
62	
63	On a single server, hardware failure feels like a rare, exceptional disaster. But as systems grow, hardware failure shifts from an exception to a continuous statistical guarantee.
64	
65	### Mean Time to Failure at Scale
66	
67	A standard metric for hardware durability is **Mean Time to Failure (MTTF)**—the expected operational lifespan of a component before it breaks under normal conditions. Enterprise hard disk drives (HDDs) typically have an MTTF quoted between 10 and 50 years (equivalent to an annualized failure rate of roughly 2% to 10%). [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=171&_agentLine=383)
68	
69	<hepta-color type="text" color="yellow">For an individual engineer running a workstation or a small company running two database servers, an MTTF of 30 years means you might never witness a spontaneous disk crash in several years of operation. </hepta-color><hepta-color type="text" color="yellow">**However, consider a medium-sized cloud storage fleet or search index cluster consisting of 10,000 disks:**</hepta-color>
70	
71	$$
72	\text{Expected Failures per Day} = \frac{10,000 \text{ disks}}{30 \text{ years} \times 365 \text{ days/year}} \approx \frac{10,000}{10,950} \approx 0.91 \text{ disks/day}
73	$$
74	
75	<hepta-color type="text" color="yellow">**In a 10,000-disk cluster, approximately one hard drive will die every single day.**</hepta-color><hepta-color type="text" color="yellow"> </hepta-color><hepta-color type="text" color="yellow">[\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=171&_agentLine=383)</hepta-color><hepta-color type="text" color="yellow"> If your architecture requires human intervention or scheduled system downtime whenever a disk fails, your operational staff will spend every workday handling emergency incidents. At datacenter scale, hardware faults are not unexpected accidents; they are background noise.</hepta-color>
76	
77	### From Hardware Redundancy to Software Fault Tolerance
78	
79	Historically, enterprise architectures addressed hardware faults by adding physical redundancy inside each machine: [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=172&_agentLine=384)
80
81	- **Storage:** RAID (Redundant Array of Independent Disks) arrays mirror data or compute parity blocks so a failed disk can be hot-swapped without stopping the file system.
82	
83	- **Power:** Dual power supplies plugged into separate electrical phases, backed by uninterruptible power supplies (UPS) and diesel generators.
84	
85	- **Compute:** Dual-socket motherboards with error-correcting code (ECC) RAM and hot-swappable cooling fans.
86	
87	This hardware-centric approach worked well when an entire business ran on a few large mainframe or monolithic database servers. [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=173&_agentLine=386) But <hepta-color type="text" color="yellow">modern data-intensive systems have outgrown single-machine redundancy for two reasons</hepta-color>:
88	
89	1. <hepta-color type="text" color="yellow">**Cost and Commodity Hardware:**</hepta-color><hepta-color type="text" color="yellow"> Building hyper-reliable specialized hardware is extraordinarily expensive. Modern distributed systems prefer clusters of cheaper, commodity machines, where component failures are expected and handled by the software layer.</hepta-color>
90	
91	2. <hepta-color type="text" color="yellow">**Cloud Ephemerality:**</hepta-color><hepta-color type="text" color="yellow"> In public cloud platforms (such as AWS, GCP, or Azure), virtual machine instances can be preempted, rebooted, or terminated without notice due to underlying hypervisor maintenance or rack rebalancing. </hepta-color><hepta-color type="text" color="yellow">[\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=174&_agentLine=387)</hepta-color><hepta-color type="text" color="yellow"> Hardware virtualization abstracts the physical server away, which means you cannot rely on specialized dual power supplies to protect your application.</hepta-color>
92	
93	Modern data systems therefore shift the burden of hardware fault tolerance into the **software layer**. [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=175&_agentLine=388) Systems replicate state across independent nodes using consensus algorithms (such as Raft or Paxos) and leader-follower replication. If a node loses a disk or its CPU overheats, peer nodes detect its absence, elect a replacement, and continue serving traffic without human intervention.
94	
95	This architectural shift yields an operational advantage: **rolling upgrades**. [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=175&_agentLine=388) In a system that tolerates node loss, operators do not need scheduled maintenance windows to patch operating systems or upgrade database engines. They can deliberately take down one node at a time, update it, verify its health, bring it back into the cluster, and move on to the next.
96	
97	---
98	
99	## Software Errors: The Danger of Correlated Faults
100	
101	Hardware failures are mostly **independent**: the fact that disk A in rack 1 failed does not make disk B in rack 4 any more likely to fail. Unless there is a shared physical cause—such as an overheating rack or a power surge—hardware faults do not cluster together. [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=177&_agentLine=390)
102	
103	Software errors are fundamentally different. They represent **systematic errors** that are correlated across multiple machines. [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=178&_agentLine=391) Because every instance of a microservice runs identical code, a latent bug can be triggered on every node simultaneously, bypassing multi-machine redundancy entirely.
104	
105	```
106	Hardware Fault:   [ Node 1 (Disk Dead) ]  ──►  [ Node 2 (Healthy) ]  ──►  Cluster Survives
107	Software Error:   [ Payload X ] ──────────┬─►  [ Node 1 Crashes   ]
108	                                          ├─►  [ Node 2 Crashes   ]  ──►  Total Outage
109	                                          └─►  [ Node 3 Crashes   ]
110	```
111	
112	### Common Manifestations of Correlated Software Faults
113	
114	Systematic software faults usually lie dormant until an unusual operational condition exposes an unexamined assumption in the code: [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=181&_agentLine=396)
115	
116	- **The Poison Pill Payload:** An edge-case HTTP request or malformed serialized record triggers an unhandled nil pointer dereference or infinite recursion. When the first node crashes, a load balancer or message consumer automatically retries the identical payload on the next node. The second node crashes immediately, followed by the third, taking down the entire fleet within seconds.
117	
118	- **Time and Clock Assumptions:** On June 30, 2012, an inserted "leap second" exposed a bug in the Linux kernel's handling of the `futex` system call. The bug caused CPU cores across thousands of servers worldwide to lock up at 100% utilization simultaneously, crippling applications regardless of how many redundant instances were running. [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=179&_agentLine=392)
119	
120	- <hepta-color type="text" color="yellow">**Resource Leaks:**</hepta-color><hepta-color type="text" color="yellow"> A slow memory leak, connection leak, or Goroutine leak may take days to consume available memory. If all service instances were deployed at the same time, their resource exhaustion curves will be synchronized, causing them to run out of memory (OOM) within minutes of one another.</hepta-color> [\[p. 30\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=30&pdfBlockIndex=179&_agentLine=393)
121	
122	- **Cascading Failures:** A **cascading failure** is an operational chain reaction where a localized fault in one component propagates and amplifies across the entire architecture. [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=180&_agentLine=395)
123	
124	### Anatomy of a Cascading Failure
125	
126	Cascading failures illustrate how local faults transform into full system failures. Consider a backend service cluster of 10 nodes, each handling 100 requests per second (total capacity: 1,000 req/s under an incoming load of 800 req/s):
127	
128	1. **Initial Trigger:** Node 1 runs out of file descriptors due to an unclosed network socket and crashes.
129	
130	2. **Load Redistribution:** The load balancer detects Node 1 is offline and redirects its 80 req/s evenly among the remaining 9 nodes. Each node now handles approximately 89 req/s.
131	
132	3. **Queue Saturation:** The increased load causes Node 2's request queue to fill up. Its garbage collection pauses increase, causing database queries to queue up. Node 2 fails its health check and is removed from the pool.
133	
134	4. **The Avalanche:** The remaining 8 nodes must now absorb the entire 800 req/s (100 req/s per node, right at their absolute limit). Their CPU utilization hits 100%, request latencies spike, client timeouts fire, and upstream callers begin issuing retries.
135	
136	5. **System Collapse:** The flood of retries triples the incoming request rate. Within two minutes, all remaining nodes crash under the stampede.
137	
138	```
139	[ Normal State ]
140	Load: 800 req/s  ──► [ 10 Nodes (80 req/s each) ]  (Healthy, 20% Headroom)
141	
142	[ Phase 1: 1 Node Dies ]
143	Load: 800 req/s  ──► [ 9 Nodes (89 req/s each) ]   (Heavier load, higher queue depth)
144	
145	[ Phase 2: Latency Spikes, Client Retries Kick In ]
146	Load: 1600 req/s ──► [ 8 Nodes (200 req/s each) ]  (Exceeds capacity -> All nodes crash)
147	```
148	
149	### Engineering Defenses Against Systematic Software Faults
150	
151	Because systematic software faults cannot be eliminated by simple server duplication, software systems must incorporate defensive mechanisms directly into their communication paths: [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=182&_agentLine=397)
152	
153	- **Strict Timeouts and Deadlines:** Never issue a remote network call without an explicit timeout. Unbounded network waits tie up worker threads, connection pools, and memory buffers indefinitely, quickly exhausting caller resources.
154	
155	- **Circuit Breakers:** When a downstream service starts failing or timing out repeatedly, an upstream **circuit breaker** trips open. Instead of continuing to hammer the failing dependency with doomed requests, the circuit breaker fails fast immediately, returning an error or fallback response to the caller and allowing the downstream service room to recover.
156	
157	- **Backpressure and Rate Limiting:** If an upstream client produces requests faster than a downstream service can process them, the downstream service must apply **backpressure**—either by slowing down the TCP window, returning HTTP 429 Too Many Requests, or rejecting excess queue items. Dropping requests under overload is far better than crashing the entire process.
158	
159	- <hepta-color type="text" color="yellow">**Process Isolation and Crash-Only Design:**</hepta-color><hepta-color type="text" color="yellow"> Design components so that individual worker processes can crash and restart quickly without leaving behind corrupted disk or memory state. </hepta-color><hepta-color type="text" color="yellow">**If state is decoupled from compute, a crashing process can be restarted cleanly by an orchestrator like **</hepta-color><hepta-color type="text" color="yellow">**`Kubernetes`**</hepta-color><hepta-color type="text" color="yellow">** or **</hepta-color><hepta-color type="text" color="yellow">**`systemd`**</hepta-color><hepta-color type="text" color="yellow">**.**</hepta-color>
160
161	- **Self-Checking Invariants:** Systems should continually check internal invariants during execution. [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=182&_agentLine=397) For example, an accounting ledger or message-routing system should continuously verify that the total count of incoming messages equals the sum of processed, dead-lettered, and in-flight messages. If an invariant is violated, the system should raise an alert immediately before the corruption compounds over time.
162	
163	---
164	
165	## Human Errors: The Dominant Cause of Production Outages
166	
167	Software is designed and operated by humans. Even the most diligent, skilled engineers make mistakes when under stress, fatigued, or working with complex mental models.
168	
169	<hepta-color type="text" color="yellow">Production empirical studies show that </hepta-color><hepta-color type="text" color="yellow">**human errors—particularly configuration mistakes by operators—are the single largest cause of large-scale service outages.**</hepta-color> [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=184&_agentLine=399) While developers spend substantial time guarding against exotic hardware quirks, hardware faults account for only 10% to 25% of major outages. The remaining 75% or more are triggered by humans pushing malformed routing tables, applying incorrect security group policies, issuing `DROP TABLE` in production instead of staging, or making flawed manual deployment choices.
170	
171	Making a system reliable requires designing mechanisms that tolerate human fallibility. A production-ready architecture embraces several structural defenses: [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=185&_agentLine=400)
172	
173	### 1. Minimizing Opportunities for Error Through Thoughtful Abstractions
174	
175	Systems should make the correct operational action the easiest path, and make destructive operations difficult or obvious. [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=186&_agentLine=401) If an admin command can wipe an entire production database cluster with a single flag, the system's interface has failed. Well-designed administrative interfaces enforce sanity checks, demand confirmation for destructive operations, provide dry-run capabilities, and restrict access using the principle of least privilege.
176	
177	However, interfaces must not become so restrictive that engineers build unvetted, unmonitored scripts to bypass them. The goal is guardrails, not roadblocks. [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=186&_agentLine=401)
178	
179	### 2. Decoupling and Sandbox Environments
180	
181	Provide isolated, fully functional **sandbox environments** where engineers can safely test schema migrations, configuration changes, and script runs against realistic data without risking live production traffic. [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=31&pdfBlockIndex=186&_agentLine=402) By separating the environment where humans experiment from the environment where live users interact, you dramatically reduce the blast radius of human mistakes.
182	
183	### 3. Progressive Delivery and Fast Rollback
184	
185	Human errors will still reach production. When they do, the architecture must limit their **blast radius** (the percentage of users or services impacted by the error) and ensure rapid recovery: [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=187&_agentLine=405)
186	
187	- **Canary Deployments:** When releasing a new application version or updating configuration parameters, route traffic to a single instance (the canary) first. Monitor its error rates and latency profiles for 15 minutes. Only when the canary demonstrates health do you roll out the change to 10%, 50%, and finally 100% of the fleet. If the canary encounters elevated error rates, deployment stops automatically.
188	
189	- **Fast Rollback Mechanisms:** Rolling back a bad deployment or invalid configuration must take seconds, not hours. If a rollback requires a full 45-minute recompile and CI/CD pipeline run, the service will remain down for the duration. True resilience requires decoupled configuration management where bad configs can be reverted with an atomic pointer swap or feature-flag toggle.
190	
191	- **Recomputable Data Structures:** If a software bug corrupts derived data (such as a search index or materialized cache), recovery should not depend on restoring yesterday's cold tape backup. As we will see in later topics on batch and stream processing, storing immutable, append-only logs allows you to easily recompute downstream data representations from the source of truth whenever a processing bug occurs. [\[p. 31\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=187&_agentLine=405)
192	
193	### 4. Telemetry and Observability
194	
195	You cannot fix a fault if you cannot see it. In complex distributed systems, detailed instrumentation—known across engineering disciplines as **telemetry**—is mandatory. [\[p. 32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=188&_agentLine=406)
196	
197	Telemetry consists of three core pillars:
198	
199	- **Metrics:** Continuous numeric time-series measurements (CPU utilization, heap memory usage, request counts, P99 latency, error rates). Metrics provide early warning signals when behavior deviates from the baseline.
200	
201	- **Logs:** Detailed, structured event records (JSON payloads detailing request context, database query parameters, and stack traces) that provide visibility into specific execution paths.
202	
203	- **Distributed Tracing:** Context propagation across microservice boundaries, tracking a single user request as it traverses API gateways, message queues, backend services, and database storage engines.
204	
205	Telemetry provides immediate visibility when an assumption is violated, enabling fast debugging before a localized degradation balloons into a total outage. [\[p. 32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=188&_agentLine=406)
206	
207	---
208	
209	## Deliberate Fault Injection and Chaos Engineering
210	
211	Once you have implemented redundancy, circuit breakers, and telemetry, a subtle psychological trap emerges: engineers assume their fault-tolerance mechanisms work because they wrote unit tests for them.
212	
213	<hepta-color type="text" color="yellow">In reality, error-handling code is notorious for harboring bugs. Because error-handling paths run infrequently under normal conditions, they are rarely exercised in production.</hepta-color> Unexercised code degrades: a library update might change an exception class, an environment variable might go missing, or an automated failover script might timeout because the cluster has grown larger than when the script was first written. [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=167&_agentLine=379) When a real disaster strikes, the untested fault-handling logic fails, compounding the disaster.
214	
215	<hepta-color type="text" color="yellow">This brings us to a foundational principle of modern reliability engineering: </hepta-color><hepta-color type="text" color="yellow">**to ensure fault tolerance works, you must deliberately increase the rate of faults in a controlled manner.**</hepta-color> [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=167&_agentLine=379)
216	
217	This approach was popularized by Netflix through tools like **Chaos Monkey**. [\[p. 29\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=29&pdfBlockIndex=167&_agentLine=379) <hepta-color type="text" color="yellow">In production environments, Chaos Monkey runs continuously during normal business hours, randomly selecting virtual machine instances or containers and killing them without warning.</hepta-color>
218	
219	```
220	[ Normal Traffic Flow ]
221	Clients ──► [ Load Balancer ] ──┬──► [ Pod A ]
222	                                ├──► [ Pod B ]
223	                                └──► [ Pod C ]
224	                                       ▲
225	[ Chaos Monkey ] ──────────────────────┘ (Randomly terminates Pod C)
226	```
227	
228	By actively breaking things on a Tuesday afternoon when the entire engineering team is at their desks, Chaos Monkey converts catastrophic emergencies into routine background events:
229	
230	- If terminating a node drops active user sessions, engineers immediately fix the session replication logic.
231	
232	- If killing a database replica causes queries to hang instead of failing over immediately to another replica, the connection timeout settings are promptly adjusted.
233	
234	- Automated recovery systems are continuously exercised, ensuring that when an Amazon Web Services availability zone actually catches fire on a holiday weekend, the system absorbs the loss automatically.
235	
236	<hepta-color type="text" color="yellow">**Chaos engineering**</hepta-color><hepta-color type="text" color="yellow"> proves an essential truth: you cannot build a reliable distributed system by hoping that components will not fail. You build reliability by proving, continuously and mechanically, that component failure does not matter.</hepta-color>
237	
238	---
239	
240	## Connecting Reliability to Scalability
241	
242	In Part 1, we established that modern data architectures are composed of diverse, specialized tools glued together by application code. Here, we examined why those components inevitably fail—whether through statistical hardware degradation, correlated software bugs, or human configuration slips—and how defensive boundaries keep local faults from escalating into system-wide failures. But surviving component failures is only the first dimension of building robust systems. Even if your architecture handles broken disks and killed processes without dropping a single request, it faces an equally relentless threat: growth. In the next part, we will explore **Scalability**, defining how to quantify system load using concrete load parameters and analyzing Twitter's famous fan-out trade-off to see how data architecture shifts as traffic multiplies.

## Note 4: Describing Load

- id: `1072f5b3-eb31-4767-92a1-4bb8d36b2af1`
- last_edited: 2026-11-14T05:34:15.370Z
- whiteboards: unplaced
- change: new since 2026-11-08; full text not in the prior snapshot

card "Describing Load" [1072f5b3-eb31-4767-92a1-4bb8d36b2af1] 334 lines
--- Databases ---
none
1	# Describing Load
2	
3	> **Source:** [Ch. 1: Describing Load](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=194%2C195%2C196%2C197%2C198%2C199%2C200%2C201%2C202%2C203%2C204%2C205%2C206%2C207%2C208%2C209%2C210%2C211%2C212%2C213%2C214%2C215&_agentLine=412-438)
4	>
5	> This section defines scalability through quantifiable load parameters and analyzes Twitter's architecture evolution—from fan-out on read to fan-out on write and ultimately a hybrid model—to illustrate how skewed workloads dictate system design.
6	
7	In engineering discussions, you often hear claims like *"PostgreSQL cannot scale for social networks,"* or *"Kafka is inherently scalable."* These statements sound decisive, but from an architectural standpoint, they are completely meaningless. 
8	
9	No system is simply "scalable" or "unscalable" in the abstract. A database that handles millions of sensor writes per second might collapse under a hundred complex analytical join queries. A service designed to stream video to millions of passive viewers might crash if thousands of those viewers try to send simultaneous chat messages. 
10	
11	<hepta-color type="text" color="yellow">Scalability is not a black-and-white badge you pin on a technology. Before you can evaluate whether a system can handle growth, you must answer a much more concrete question: </hepta-color><hepta-color type="text" color="yellow">**what does your load actually look like?**</hepta-color> [\[p. 32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=196&_agentLine=414) [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=199&_agentLine=418)
12	
13	---
14	
15	## Redefining Scalability from First Principles
16	
17	In the previous part, we examined reliability: how to keep software functioning correctly when hardware components fail, networks drop packets, or humans make mistakes. But even a completely bug-free system running on fault-tolerant hardware will eventually degrade if traffic grows beyond what its architecture was built to absorb. [\[p. 32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=195&_agentLine=413)
18	
19	<hepta-color type="text" color="yellow">This brings us to the formal engineering definition of </hepta-color><hepta-color type="text" color="yellow">**scalability**</hepta-color><hepta-color type="text" color="yellow">:</hepta-color>
20	
21	> <hepta-color type="text" color="yellow">**Scalability**</hepta-color><hepta-color type="text" color="yellow"> is the ability of a system to maintain acceptable performance when its load increases along specific dimensions, by adding computing resources or making targeted architectural adjustments.</hepta-color> [\[p. 32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=196&_agentLine=414)
22	
23	Notice three critical aspects of this definition:
24	
25	1. **Scalability is multidimensional.** Growth does not happen uniformly. Your application might experience a tenfold increase in stored data volume while request traffic stays flat. Or request traffic might explode while the dataset remains tiny.
26	
27	2. <hepta-color type="text" color="yellow">**Scalability requires a performance baseline.**</hepta-color><hepta-color type="text" color="yellow"> "Handling load" means keeping latency, error rates, and throughput within defined Service Level Objectives (SLOs), not merely preventing the process from crashing.</hepta-color>
28	
29	3. **Scalability is a trade-off curve.** It asks: *"If our traffic doubles next quarter, what exact resources (CPU, RAM, disk I/O, network bandwidth) must we add, or what software architectural shifts must we make, to keep our response times stable?"* [\[p. 32\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=32&pdfBlockIndex=196&_agentLine=414) [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=218&_agentLine=441-442)
30	
31	<hepta-color type="text" color="yellow">To reason about this trade-off curve rigorously, you cannot rely on vague impressions like "high traffic." You must describe your workload using specific numeric indicators called </hepta-color><hepta-color type="text" color="yellow">**load parameters**</hepta-color><hepta-color type="text" color="yellow">. </hepta-color><hepta-color type="text" color="yellow">[\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=199&_agentLine=418)</hepta-color>
32	
33	---
34	
35	## What Are Load Parameters?
36	
37	A **load parameter** is a measurable metric that captures the primary stress placed on a specific system component. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=199&_agentLine=418) 
38	
39	There is no universal load parameter. The parameter that dictates your system's bottleneck depends entirely on its architecture and the physical resources it consumes:
40	
41	| **Architecture Layer** | **Critical Load Parameters** | Primary Physical Bottleneck |
42	| --- | --- | --- |
43	| **Stateless Web API** | <hepta-color type="text" color="yellow">Requests per second (RPS / QPS)</hepta-color>, payload size | CPU cycles, network interface bandwidth, OS thread contexts |
44	| **Relational Database (OLTP)** | <hepta-color type="text" color="yellow">Read/write ratio</hepta-color>, active <hepta-color type="text" color="yellow">concurrent connections</hepta-color>, transaction rate | Disk random I/O (IOPS), buffer pool hit rate, lock contention |
45	| **In-Memory Cache (Redis/Memcached)** | <hepta-color type="text" color="yellow">Cache hit ratio</hepta-color>, key eviction rate, <hepta-color type="text" color="yellow">read/write throughput</hepta-color> | Memory bus bandwidth, network saturation, total RAM capacity |
46	| **Real-Time Communication (Chat/WebSocket)** | <hepta-color type="text" color="yellow">Concurrent open connections</hepta-color>, message broadcast <hepta-color type="text" color="yellow">fan-out rate</hepta-color> | File descriptors, memory per socket buffer, epoll event-loop overhead |
47	| **Search Engine (Elasticsearch)** | Document indexing rate, query complexity, term cardinality | Heap memory for inverted indexes, segment merge I/O, CPU |
48	
49	<hepta-color type="text" color="yellow">If you pick the wrong load parameter to monitor, you will optimize the wrong layer. For example, measuring only raw requests per second on a database tells you very little. A database handling 10,000 read queries per second that hit an in-memory index might sit at 5% CPU utilization. The exact same database handling 200 write queries per second involving multiple secondary indexes and disk writes might completely saturate its storage controller.</hepta-color>
50	
51	To see how identifying the true load parameter completely reshapes system architecture, let us look at one of the most famous scaling case studies in distributed data systems: Twitter's timeline architecture. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=200&_agentLine=419)
52	
53	---
54	
55	## The Twitter Case Study: Fan-Out
56	
57	In November 2012, Twitter published the operational metrics of their core service. At that time, the platform had two primary user operations: [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=200&_agentLine=419)
58	
59	- **Post Tweet (Write Path):** A user publishes a new message to their followers. The average write rate was **4,600 requests per second**, with peak traffic exceeding **12,000 requests per second**. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=201%2C202&_agentLine=420-421)
60	
61	- **Home Timeline (Read Path):** A user opens the application to view the latest tweets posted by all the accounts they follow. The read rate was **300,000 requests per second**. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=203%2C204&_agentLine=422-423)
62	
63	```
64	+-------------------------------------------------------------+
65	| Twitter Core Operations (November 2012)                     |
66	+-------------------------------------------------------------+
67	| Write Rate (Post Tweet):       4.6k req/s (Peak: 12k req/s) |
68	| Read Rate  (Home Timeline):  300.0k req/s                   |
69	+-------------------------------------------------------------+
70	  Read-to-Write Ratio: ~65 : 1
71	```
72	
73	If you look at these numbers strictly through the lens of raw throughput, a peak write volume of 12,000 inserts per second is not an impossible engineering hurdle. A well-tuned relational database cluster or a sharded key-value store can ingest 12,000 append-only writes per second across several nodes without extraordinary effort. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=205&_agentLine=424)
74	
75	Twitter's core scaling problem was not the volume of tweets. It was **fan-out**. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=205&_agentLine=424)
76	
77	> <hepta-color type="text" color="yellow">**Fan-out**</hepta-color><hepta-color type="text" color="yellow"> is a term borrowed from digital logic design. In software architecture, it describes the number of downstream operations or recipients that must be triggered by a single incoming request. </hepta-color><hepta-color type="text" color="yellow">[\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=205&_agentLine=424)</hepta-color>
78	
79	In a social network, every user follows many people, and every user is followed by many people. When user $A$ posts a tweet, that single event needs to reach hundreds, thousands, or millions of different timeline feeds. 
80
81	How you handle this fan-out fundamentally determines whether you pay the computational cost on the **write path** or on the **read path**.
82	
83	---
84	
85	## Approach 1: Fan-Out on Read (Pull Model)
86	
87	Twitter's original architecture was straightforward relational design. It relied on a normalized schema containing users, tweets, and follow relationships: [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=206&_agentLine=425)
88	
89	![](heptabase://card/1072f5b3-eb31-4767-92a1-4bb8d36b2af1/file/7ab0ca20-d6a0-4f9d-9624-014ab3ca834f)
90	
91	> *Simple relational schema for implementing a social home timeline using users, follows, and tweets tables* [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=209&_agentLine=429-430)
92	
93	In this design, the two operations behave as follows:
94	
95	### 1. Write Path (Post Tweet)
96	
97	When a user posts a tweet, the application executes a single, clean insert into a global collection of tweets: [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=206&_agentLine=425)
98	
99	```sql
100	INSERT INTO tweets (sender_id, text, timestamp)
101	VALUES (17055506, 'Hello world!', 1672531199);
102	```
103	
104	This write path is exceptionally cheap. It requires no coordination with followers, no background workers, and no secondary cache mutations. The write cost is $O(1)$.
105	
106	### 2. Read Path (Home Timeline)
107	
108	When user `17055506` opens their application to view their home timeline, the database must find everyone that user follows, collect all tweets produced by those users, sort them in reverse chronological order, and paginate the top results: [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=206%2C207&_agentLine=425-426)
109	
110	```sql
111	SELECT tweets.*, users.*
112	FROM tweets
113	JOIN users   ON tweets.sender_id = users.id
114	JOIN follows ON follows.followee_id = users.id
115	WHERE follows.follower_id = 17055506
116	ORDER BY tweets.timestamp DESC
117	LIMIT 50;
118	```
119	
120	### Why Approach 1 Broke Down
121	
122	Approach 1 is called **Fan-out on Read** (or the **Pull model**), because no fan-out occurs when a tweet is written. Instead, the reading client pulls the data together dynamically at query time.
123	
124	Consider what this query requires under the hood:
125	
126	1. The database looks up the `follows` table to retrieve the list of people user `17055506` follows (suppose they follow 500 accounts).
127	
128	2. It performs an index scan across the `tweets` table for each of those 500 `sender_id`s to find their recent posts.
129	
130	3. It merges these candidate sets in memory, sorts thousands of rows by `timestamp DESC`, and extracts the top 50 rows.
131	
132	Doing this once takes a few milliseconds if all relevant pages are cached in the database buffer pool. But remember the load parameter for reads: **300,000 requests per second**. [\[p. 33\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=33&pdfBlockIndex=204&_agentLine=423)
133	
134	Executing 300,000 multi-table joins and sort operations every second caused immense pressure on database buffer pools, saturated CPU cores with sort algorithms, and generated continuous disk I/O when index pages fell out of memory. Under this relentless read load, the database tier struggled to maintain acceptable response times, leading to the infamous "Fail Whale" outages of early Twitter. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=211&_agentLine=433)
135	
136	---
137	
138	## Approach 2: Fan-Out on Write (Push Model)
139	
140	To solve the read bottleneck, Twitter fundamentally inverted the computational trade-off by switching to **Fan-out on Write** (the **Push model**, or **precomputed materialized views**). [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=208&_agentLine=428)
141	
142	Instead of assembling timelines on the fly when users ask for them, the system precomputes and maintains an explicit timeline cache for every single registered user—acting like a personalized in-memory mailbox: [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=208&_agentLine=428)
143	
144	![](heptabase://card/1072f5b3-eb31-4767-92a1-4bb8d36b2af1/file/821f2346-c226-4948-bf72-0a23aaa80bde)
145	
146	> *Twitter's data pipeline for delivering tweets to followers using precomputed in-memory timeline caches* [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=210&_agentLine=431-432)
147	
148	### 1. Read Path (Home Timeline)
149	
150	Under Approach 2, reading a home timeline requires zero database joins and zero runtime sorting. When user `17055506` opens their app, the service queries their dedicated in-memory timeline structure (such as a Redis list storing recent tweet IDs): [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=208&_agentLine=428)
151	
152	```
153	LRANGE timeline:17055506 0 49
154	```
155	
156	This is an $O(1)$ memory lookup. Handling 300,000 read requests per second across an in-memory caching tier is straightforward because memory bandwidth is orders of magnitude higher than disk I/O, and no computational joins are required. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=208&_agentLine=428)
157	
158	### 2. Write Path (Post Tweet)
159	
160	However, look at what happens to the write path. Posting a tweet is no longer a simple database insert. Instead, it triggers an extensive distributed fan-out pipeline: [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=208&_agentLine=428)
161	
162	1. The author submits a new tweet to the write API.
163	
164	2. The tweet is persisted to global permanent storage.
165	
166	3. The system queries the social graph service to retrieve the list of all users who follow this author.
167	
168	4. <hepta-color type="text" color="yellow">An asynchronous worker pool iterates through that follower list and pushes the new tweet ID into each follower's timeline cache.</hepta-color>
169	
170	<hepta-color type="text" color="yellow">This shift introduced a major architectural trade-off: </hepta-color><hepta-color type="text" color="yellow">**write amplification**</hepta-color>. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)
171	
172	### The Mathematics of Write Amplification
173	
174	In Twitter's dataset, a user had an average of approximately 75 followers. [. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434) 
175	
176	Let us calculate the downstream write rate triggered by the average publishing rate:
177	
178	$$
179	\text{Downstream Cache Writes} = 4,600 \text{ tweets/sec} \times 75 \text{ followers/tweet} = 345,000 \text{ writes/sec}
180	$$
181	
182	A modest write load of 4.6k requests per second was amplified into **345,000 cache writes per second**. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)
183	
184	Why was Twitter willing to accept this massive amplification? Because of their read-to-write ratio:
185	
186	$$
187	\frac{\text{Read Requests}}{\text{Write Requests}} = \frac{300,000}{4,600} \approx 65
188	$$
189	
190	<hepta-color type="text" color="yellow">The read rate was nearly two orders of magnitude higher than the write rate. In any system where reads vastly outnumber writes, spending computational work upfront at write time to make the read path instantaneous is usually the correct engineering decision</hepta-color>. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=211&_agentLine=433)
191	
192	This approach worked remarkably well—until it hit a fundamental property of real-world human networks. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)
193	
194	---
195	
196	## Skewed Distributions and The Celebrity Problem
197	
198	The calculation above contains a dangerous flaw common in system design: **it relies on the arithmetic average.** [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)
199	
200	In nature and physical systems, measurements often follow a normal distribution (a bell curve), where most observations cluster tightly around the average. But in software, data systems, and social graphs, workloads almost never follow a bell curve. Instead, they follow a **skewed distribution** (often characterized by a power law or Zipf's law). [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434) [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=214&_agentLine=437)
201	
202	```
203	Number of Users
204	  ^
205	  | *
206	  | *
207	  | *  <-- Millions of ordinary users with 10 - 100 followers
208	  | *
209	  |  *
210	  |   *
211	  |     *
212	  |       * * * * * * * * * * * * * * * * * * * * * * * * * * * * * --> (The Long Tail)
213	  +-------------------------------------------------------------> Number of Followers
214	                                                           30M+ (Celebrities)
215	```
216	
217	<hepta-color type="text" color="yellow">While the </hepta-color><hepta-color type="text" color="yellow">*average*</hepta-color><hepta-color type="text" color="yellow"> Twitter user had 75 followers, the distribution was wildly asymmetric. A large majority of users had fewer than 50 followers, while a tiny handful of high-profile accounts (celebrities, politicians, global news outlets) had </hepta-color><hepta-color type="text" color="yellow">**over 30 million followers**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color> [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)
218	
219	<hepta-color type="text" color="yellow">Now observe what happens to Approach 2 when a celebrity posts a single message: </hepta-color><hepta-color type="text" color="yellow">[\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)</hepta-color>
220	
221	1. <hepta-color type="text" color="yellow">The celebrity clicks "Tweet."</hepta-color>
222	
223	2. <hepta-color type="text" color="yellow">The fan-out worker service retrieves their follower list: </hepta-color><hepta-color type="text" color="yellow">**30,000,000 user IDs**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
224	
225	3. <hepta-color type="text" color="yellow">The fan-out service must enqueue and execute </hepta-color><hepta-color type="text" color="yellow">**30,000,000 discrete cache write operations**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
226	
227	### The Anatomy of a System Chokepoint
228	
229	When 30 million writes hit the background worker queues at once, the system experiences severe structural strain:
230	
231	- **Message Queue Saturation:** The ingestion queues fill up with millions of write tasks for a single tweet, delaying timeline updates for all other normal users whose messages are trapped behind this massive batch.
232	
233	- **Network and Socket Exhaustion:** Fan-out workers open thousands of parallel TCP connections to the caching cluster, consuming network interface bandwidth and saturating cache connection pools.
234	
235	- **SLA Violations:** Twitter established an internal Service Level Agreement (SLA) to deliver posted tweets to followers' timelines within **5 seconds**. Fan-out on write for 30 million users can take minutes to complete, directly breaching that operational target. [\[p. 34\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=34&pdfBlockIndex=212&_agentLine=434)
236	
237	This phenomenon is known across system design as **the celebrity problem** (or the **hotspot problem**). It demonstrates why the simple metric "4,600 writes/sec" was not the true load parameter. The true load parameter that governed Twitter's scalability was **the distribution of followers per user, weighted by the frequency of their tweets**. [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=214&_agentLine=437)
238	
239	---
240
241	## The Production Solution: The Hybrid Architecture
242	
243	Faced with this tension, engineers often ask: *"Should we use Approach 1 or Approach 2?"*
244	
245	The key architectural insight is that **you do not have to choose one mechanism for the entire dataset**. When a workload is heavily skewed, applying a single uniform architecture to both ordinary users and extreme outliers produces failure at one of the extremes. [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
246	
247	Twitter evolved its production architecture into a **Hybrid Model** that combines the strengths of both approaches by explicitly separating hot entities: [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
248	
249	```
250	[ User Posts Tweet ]
251	         |
252	         v
253	+-----------------------------+
254	| Is Follower Count > 10,000? |
255	+-----------------------------+
256	         |
257	         +---------------------------------------+
258	         | NO (99.9% of users)                   | YES (Celebrity Outlier)
259	         v                                       v
260	+-------------------------------+       +-------------------------------+
261	| Approach 2: Fan-Out on Write  |       | Approach 1: Fan-Out on Read   |
262	| Push tweet ID into follower   |       | Skip write fan-out!           |
263	| in-memory timeline caches     |       | Store tweet in primary store  |
264	+-------------------------------+       +-------------------------------+
265	                                                         |
266	=========================================================|==============
267	READ PATH (User requests Home Timeline)                  |
268	=========================================================|==============
269	                                                         v
270	  +-------------------------------+             +-------------------------------+
271	  | Read precomputed timeline     |             | Fetch latest tweets from      |
272	  | from user's cache (Redis)     |             | followed celebrities only     |
273	  +-------------------------------+             +-------------------------------+
274	                  \                                     /
275	                   \                                   /
276	                    v                                 v
277	             +-----------------------------------------------+
278	             | Merge-Sort both streams in memory by time     |
279	             | Return combined top 50 tweets to client       |
280	             +-----------------------------------------------+
281	```
282	
283	### How the Hybrid Mechanism Works
284	
285	1. **For 99% of users (Normal Accounts):**
286	   When an ordinary user with 150 followers posts a tweet, the system uses **Fan-out on Write** (Approach 2). Writing to 150 timeline caches takes a few milliseconds, produces negligible queue lag, and guarantees that their followers get instant $O(1)$ reads. [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
287	
288	2. **For the 1% outliers (Celebrity Accounts):**
289	   When an account with millions of followers (e.g., above a configured threshold such as 10,000 or 100,000 followers) posts a tweet, the system **bypasses fan-out entirely**. The tweet is written once to the celebrity's primary post history and committed to storage. No background fan-out tasks are placed on the worker queues. [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
290	
291	3. **On the Read Path (Timeline Aggregation):**
292	   When a user requests their home timeline:
293	
294	   - The service reads the user's precomputed timeline cache containing tweets from all ordinary people they follow (fast in-memory fetch). [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
295	
296	   - In parallel, the service checks whether the user follows any celebrities. Since an individual user rarely follows more than a few dozen celebrities, the system performs a small, targeted query to fetch the recent tweets of only those specific celebrity IDs. [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
297	
298	   - The application tier merges the two lists in memory, sorts them by timestamp, and returns the paginated result to the client. [\[p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=215&_agentLine=438)
299	
300	This hybrid architecture resolves the operational paradox:
301	
302	- It eliminates the catastrophic 30-million-write fan-out spikes that broke Approach 2.
303	
304	- It eliminates the massive 300,000-query join operations across millions of rows that broke Approach 1.
305	
306	- It shifts the remaining computational work to a tiny, bounded in-memory merge of two sorted arrays on the read path.
307	
308	---
309	
310	## Architectural Lessons for Data Systems
311	
312	The Twitter fan-out problem is more than just social media trivia. It embodies core architectural principles that apply across all data-intensive systems:
313	
314	### 1. <hepta-color type="text" color="yellow">Averages Lie </hepta-color>
315	
316	<hepta-color type="text" color="yellow">Whenever you design or evaluate a system, treat the arithmetic mean with deep suspicion.</hepta-color> <hepta-color type="text" color="yellow">The average request size, average user activity, and average fan-out count almost always conceal the tail behavior that actually determines whether your system remains stable or crashes. Always examine the distribution: the 95th, 99th, and 99.9th percentiles, and the maximum values. → 設計的時候也可以先簡單 apply 8/2 法則去稍微估算 peak request</hepta-color>
317	
318	### <hepta-color type="text" color="yellow">2. Identify the True Load Parameter Early</hepta-color>
319	
320	<hepta-color type="text" color="yellow">Before debating database choices or caching layers, identify the parameter that actually exerts stress on your hardware:</hepta-color>
321	
322	- If you build an e-commerce platform, is your load parameter total products, checkout transactions per second, or the flash-sale concurrency on a single SKU?
323	
324	- If you build an IoT telemetry platform, is your bottleneck the network packet rate, disk write throughput, or range-query latency over historical time series?
325	
326	### 3. Separate the Hot Path from the Outliers
327	
328	Do not compromise your main architecture to accommodate extreme edge cases if doing so degrades performance for the standard 95% of traffic. Similarly, do not ignore outliers and hope they will not occur. Isolate hot keys, high-cardinality entities, and skewed partitions, and handle them with dedicated mechanisms.
329	
330	---
331	
332	## Moving from Load to Performance
333	
334	Describing your system's load with precise parameters is the essential first step in evaluating scalability. Once you have quantified the load—whether it is 300k reads per second, a 65:1 read-to-write ratio, or a skewed follower distribution—you can begin testing what happens when those numbers grow. In the next part, we will explore how to measure the system's response to that load by examining response time distributions, percentiles (P50, P99, and P99.9), tail latency amplification, and the trade-offs between scaling up and scaling out.

## Note 5: Performance and Scaling

- id: `e5f0749e-7fae-47f1-9439-d93fa9338988`
- last_edited: 2026-11-14T09:10:53.129Z
- whiteboards: unplaced
- change: new since 2026-11-08; full text not in the prior snapshot

card "Performance and Scaling" [e5f0749e-7fae-47f1-9439-d93fa9338988] 189 lines
--- Databases ---
none
1	# Performance and Scaling
2	
3	> **Source:** [DDIA Ch. 1: Describing Performance and Coping with Load](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=216%2C217%2C218%2C219%2C220%2C221%2C222%2C223%2C224%2C225%2C226%2C227%2C228%2C229%2C230%2C231%2C232%2C233%2C234%2C235%2C236%2C237%2C238%2C239%2C240%2C241%2C242%2C243%2C244%2C245%2C246%2C247%2C248%2C249%2C250%2C251%2C252&_agentLine=439-483) · [DI Preface: Scaling Out vs Scaling Up](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=6&pdfBlockIndex=20%2C21%2C22%2C23%2C24&_agentLine=27-31)
4	>
5	> These passages examine how to measure system performance using response-time percentiles rather than misleading averages, explain why tail latencies compound dramatically across parallel backend calls, and evaluate the architectural trade-offs between vertical scale-up and horizontal scale-out.
6	
7	Imagine your monitoring dashboard reports an enviable average response time of 45 milliseconds across your production API. Management is delighted, yet your customer support channel is flooded with urgent tickets from enterprise users complaining that the application feels sluggish and frequently times out. 
8	
9	How can a system with a 45-millisecond average feel broken to your most critical users? 
10	
11	The answer lies in a fundamental statistical reality of software systems: the arithmetic mean hides the truth about performance. In systems handling thousands of requests per second, performance is never a single fixed number—it is a wide probability distribution. To design systems that remain reliable under stress, we must master how to measure performance rigorously, understand why individual delays compound into systemic slowdowns, and choose the right architectural strategies to absorb load as our data systems grow.
12	
13	## Measuring Performance: Throughput vs. Response Time
14	
15	When system load increases—whether due to more requests per second, larger payloads, or a growing user base—we ask two foundational engineering questions:
16	
17	1. <hepta-color type="text" color="yellow">If load increases and we keep hardware resources fixed, how badly does performance degrade?</hepta-color>
18	
19	2. <hepta-color type="text" color="yellow">If load increases, how many additional resources must we provision to maintain our baseline performance?</hepta-color> [\[DDIA p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=217%2C218%2C219&_agentLine=440-443)
20	
21	<hepta-color type="text" color="yellow">To answer either question, we must first measure performance using the right metric for the workload.</hepta-color>
22	
23	<hepta-color type="text" color="yellow">In </hepta-color><hepta-color type="text" color="yellow">**batch processing systems**</hepta-color><hepta-color type="text" color="yellow"> (such as Apache Spark or Hadoop workflows), our primary concern is </hepta-color><hepta-color type="text" color="yellow">**throughput**</hepta-color><hepta-color type="text" color="yellow">. Throughput measures the volume of work completed per unit of time</hepta-color>—for instance, the number of records processed per second, or the total wall-clock time required to execute a transformation over a 500-gigabyte dataset. The latency of any individual record inside that job is largely irrelevant; what matters is the completion time of the entire bounded batch. [\[DDIA p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=220&_agentLine=444)
24	
25	<hepta-color type="text" color="yellow">In </hepta-color><hepta-color type="text" color="yellow">**online, interactive systems**</hepta-color><hepta-color type="text" color="yellow"> (such as web APIs, payment gateways, and user-facing applications), the governing metric is </hepta-color><hepta-color type="text" color="yellow">**response time**</hepta-color><hepta-color type="text" color="yellow">: the elapsed time between a client dispatching a request and receiving the completed response.</hepta-color> [\[DDIA p. 35\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=35&pdfBlockIndex=220&_agentLine=444)
26	
27	### Latency vs. Response Time
28	
29	Engineers frequently use the terms *latency* and *response time* interchangeably, but they represent distinct concepts:
30	
31	- <hepta-color type="text" color="yellow">**Latency**</hepta-color><hepta-color type="text" color="yellow"> is the time a request spends waiting to be handled</hepta-color>—a duration during which the request is latent, dormant, or sitting idle in an operating system socket buffer, an event loop queue, or a database connection pool. [\[DDIA p. 36\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=36&pdfBlockIndex=221%2C222&_agentLine=446-447)
32	
33	- <hepta-color type="text" color="yellow">**Response time**</hepta-color><hepta-color type="text" color="yellow"> is the total end-to-end duration perceived by the </hepta-color><hepta-color type="text" color="yellow">**client**</hepta-color><hepta-color type="text" color="yellow">. It encompasses the round-trip network transit time across the internet, the queueing latency while waiting for available worker threads, and the actual </hepta-color><hepta-color type="text" color="yellow">**service time**</hepta-color><hepta-color type="text" color="yellow"> during which the CPU or storage engine processes the query.</hepta-color> [\[DDIA p. 36\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=36&pdfBlockIndex=221%2C222&_agentLine=446-447)
34	
35	Because response time includes network propagation, DNS lookups, TCP handshakes, and client-side serialization, server-side execution logs only capture a fraction of the real delay experienced by the end user.
36	
37	## Why the Arithmetic Mean Lies
38	
39	<hepta-color type="text" color="yellow">If you send the exact same HTTP request to a server one hundred times in succession, you will not receive one hundred identical response times. Even in a controlled environment, response times fluctuate due to non-deterministic operating conditions:</hepta-color>
40	
41	- CPU context switching between your service thread and background OS daemons.
42	
43	- Transient packet loss causing TCP retransmissions and exponential backoff.
44	
45	- Garbage collection pauses in managed runtimes (such as Go's runtime STW marks or JVM full-GC sweeps).
46	
47	- Operating system page faults requiring memory pages to be swapped in from NVMe storage.
48	
49	- Hardware resource contention, hyper-threading cache misses, and even mechanical rack vibrations affecting drive heads. [\[DDIA p. 36\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=36&pdfBlockIndex=223%2C224&_agentLine=448-449)
50	
51	<hepta-color type="text" color="yellow">Because of this constant variation, response time cannot be treated as a single scalar value. It is a distribution.</hepta-color>
52	
53	![](heptabase://card/e5f0749e-7fae-47f1-9439-d93fa9338988/file/82d81217-5122-4a7f-877d-a3ac0c7e62f0)
54	
55	> *Response times for a sample of 100 requests to a service, illustrating how the arithmetic mean obscures both the typical user experience and extreme tail latencies.* [\[DDIA p. 36\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=36&pdfBlockIndex=225&_agentLine=450-451)
56	
57	Reporting the **arithmetic mean** (adding all values and dividing by the count $n$) is a dangerous operational habit. The mean tells you nothing about how many users actually suffered long delays. A tiny cluster of extreme outliers—say, three requests taking 10 seconds because of an unindexed database query—will pull the arithmetic mean upward, making typical fast requests look worse than they are, while completely obscuring the severity of those three catastrophic failures. [\[DDIA p. 36\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=36&pdfBlockIndex=226&_agentLine=452)
58	
59	### Percentiles and Tail Latencies
60	
61	To understand the real user experience, we sort all measured response times from fastest to slowest and calculate **percentiles**:
62	
63	- **Median (P50 / 50th Percentile):** The exact midpoint of the sorted distribution. If your median response time is 200 ms, exactly 50% of your requests complete faster than 200 ms, and 50% take longer. The median is the gold standard for describing the **typical** user experience. [\[DDIA pp. 36–37\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=36&pdfBlockIndex=227%2C228%2C229&_agentLine=453-456)
64	
65	- **Tail Latencies (P95, P99, P99.9):** High percentiles measure the worst-case experiences. A **P99** of 1.5 seconds means that 99 out of 100 requests finish within 1.5 seconds, while the slowest 1% of requests exceed 1.5 seconds. The **P99.9** pinpoints the threshold for the slowest 1 in 1,000 requests. [\[DDIA p. 37\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=37&pdfBlockIndex=230&_agentLine=457)
66	
67	Why should engineering teams spend significant time and money optimizing P99 and P99.9 when those delays affect only 1% or 0.1% of requests?
68	
69	Production experience at scale reveals that tail latency is not evenly distributed across random users. At Amazon, internal services are strictly governed by P99.9 thresholds. The reason is directly tied to business value: the customers with the slowest requests are rarely random bots; they are the most valuable customers on the platform. These power users have massive order histories, expansive account metadata, dozens of saved items, and large active shopping carts. Because their records require processing more data and querying more database partitions, their requests hit the tail of the latency curve. Making the tail slow means degrading the experience for the highest-spending customers. Amazon demonstrated that every 100 ms of additional latency directly reduced overall sales by 1%. [\[DDIA p. 37\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=37&pdfBlockIndex=231&_agentLine=458)
70	
71	For this reason, formal operational contracts—**Service Level Agreements (SLAs)** and internal **Service Level Objectives (SLOs)**—are defined using percentiles rather than averages. An SLO might mandate: *"99% of requests to **`/checkout`** must return in under 300 ms over any 5-minute rolling window, and P99.9 must not exceed 1,000 ms."* [\[DDIA p. 37\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=37&pdfBlockIndex=233&_agentLine=460)
72	
73	Going beyond P99.9 (such as P99.99, or 1 in 10,000 requests) is usually cost-prohibitive. At that extreme edge, variations are driven by unpredictable external events—random internet routing blips, operating system kernel stalls, or hardware thermal throttling—yielding diminishing engineering returns. [\[DDIA p. 37\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=37&pdfBlockIndex=232&_agentLine=459)
74	
75	### Queueing Delays and Head-of-Line Blocking
76	
77	<hepta-color type="text" color="yellow">Why do high percentiles spike so sharply when a server approaches high utilization? The primary culprit is </hepta-color><hepta-color type="text" color="yellow">**queueing delay**</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
78	
79	<hepta-color type="text" color="yellow">A server has a finite number of worker threads and CPU cores. When load increases, incoming requests must wait in an in-memory queue. If a few complex requests take an unusually long time to execute, they occupy the available worker threads. All subsequent requests—even lightweight queries that only need 2 ms of CPU execution—are stuck waiting in the backlog. This phenomenon is known as </hepta-color><hepta-color type="text" color="yellow">**head-of-line blocking**</hepta-color><hepta-color type="text" color="yellow">. </hepta-color><hepta-color type="text" color="yellow">**The client sees a severe response time spike, not because the request was expensive to compute, but because it spent 95% of its lifespan sitting dormant in a queue.**</hepta-color> [\[DDIA p. 37\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=37&pdfBlockIndex=234&_agentLine=461)
80
81	This dynamic highlights a common flaw in artificial load testing. If a load-testing tool uses a closed loop (waiting for request $A$ to complete before sending request $B$), it artificially throttles request arrivals when the server slows down. This keeps server-side queues unnaturally short and masks real-world queueing delays. Accurate load generation requires an **open-loop** model: sending requests at a target arrival rate completely independent of whether previous requests have returned. [\[DDIA pp. 37–38\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=38&pdfBlockIndex=236&_agentLine=464)
82	
83	### The Statistical Trap: Never Average Percentiles
84	
85	When collecting metrics across multiple instances in a cluster, engineers often make a disastrous mathematical error: they compute the P99 on each individual server and then take the average of those P99 values to display a single cluster-wide metric.
86	
87	Averaging percentiles is mathematically invalid. Percentiles are rank-order metrics, not linear sums. If Node A processes 10,000 requests with a P99 of 50 ms, and Node B processes 100 requests with a P99 of 2,000 ms, averaging 50 ms and 2,000 ms gives roughly 1,025 ms. That number is completely meaningless; it misrepresents the actual 99th percentile across the combined 10,100 requests. 
88	
89	To aggregate percentiles accurately across a cluster or over time windows, services must maintain compact statistical representations such as **histograms** (for example, HdrHistogram or t-digest). Histograms allow you to merge raw frequency distributions from hundreds of nodes and calculate a mathematically rigorous global P99 or P99.9 on the fly. [\[DDIA p. 38\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=38&pdfBlockIndex=240&_agentLine=468)
90	
91	## Tail Latency Amplification
92	
93	In monolithic applications, an end-user request is typically handled by a single server process talking to a database. But in modern distributed and microservice architectures, an end-user request acts as a coordinator, fanning out into multiple parallel Remote Procedure Calls (RPCs) across internal backend services.
94	
95	Consider a modern e-commerce dashboard. Serving a single user click requires querying the User Profile service, Inventory service, Pricing engine, Recommendation pipeline, Ads service, and Customer Reviews service simultaneously.
96	
97	![](heptabase://card/e5f0749e-7fae-47f1-9439-d93fa9338988/file/23813e98-6282-4e39-a0c3-01157f23717d)
98	
99	> *When multiple backend calls are executed in parallel to serve an end-user request, the slowest backend call dictates the overall response time.* [\[DDIA pp. 38–39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=241&_agentLine=470-471)
100	
101	Even though all backend RPCs execute concurrently, the client cannot finish rendering until the slowest individual call completes. This creates a severe systemic issue called **tail latency amplification**. [\[DDIA p. 38\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=38&pdfBlockIndex=238&_agentLine=466)
102	
103	Let us examine the underlying mathematics. Suppose each individual backend service has a P99 of 1 second. That means each backend call has a 99% probability of returning quickly (under 1 second) and only a 1% probability ($p = 0.01$) of being slow.
104	
105	If a single end-user page requires $N$ independent parallel backend calls, the probability that *all* $N$ calls return quickly is:
106	
107	$$
108	P(\text{all fast}) = (1 - 0.01)^N = 0.99^N
109	$$
110	
111	The probability that the user experiences a slow request (hitting at least one slow backend call) is the complement:
112	
113	$$
114	P(\text{at least one slow}) = 1 - 0.99^N
115	$$
116	
117	- If your web tier makes $N = 10$** backend calls**, the chance that the user experiences a P99 slowdown is:
118	
119	  $$
120	  1 - 0.99^{10} = 1 - 0.9044 \approx 9.56\%
121	  $$
122	
123	  Nearly 1 out of every 10 user requests is now slow, even though 99% of individual backend calls are fast.
124	
125	- If a complex dashboard triggers $N = 100$** backend calls**, the probability of hitting a slow call skyrockets:
126	
127	  $$
128	  1 - 0.99^{100} = 1 - 0.3660 \approx 63.4\%
129	  $$
130	
131	  Now, **nearly two-thirds of all user requests are slow.**
132	
133	As systems fan out into dozens of microservices, individual component jitter ceases to be a rare edge case—it becomes the governing operational reality. This is why distributed systems employ specialized latency-reduction techniques such as hedged requests (sending a duplicate request to a second replica if the first takes longer than the P95) and strict timeout deadlines.
134	
135	## Coping with Growth: Scaling Up vs. Scaling Out
136	
137	Once you have characterized your load parameters (such as write/read ratios, fan-out factors, and record sizes) and defined your performance targets in percentiles, you must architect the system to withstand future growth. An architecture designed to handle a specific load rarely survives a ten-fold ($10\times$) increase without fundamental changes. [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=243%2C244&_agentLine=473-474)
138	
139	When load grows, engineering teams evaluate two foundational strategies: scaling up and scaling out.
140	
141	### Scaling Up (Vertical Scaling)
142	
143	**Scaling up**, or <hepta-color type="text" color="yellow">**vertical scaling**</hepta-color>, <hepta-color type="text" color="yellow">means moving the system to a single, more powerful physical or virtual machine—adding more CPU cores, expanding RAM, upgrading network interfaces, or migrating to faster NVMe storage arrays.</hepta-color> [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=245&_agentLine=475)
144	
145	- **Advantages:** Simplicity. A single-node system avoids the overhead of distributed network communication, avoids network partition hazards, and eliminates the complexity of distributed consensus and cross-node transaction coordination. Application code can rely on local locks and ACID guarantees without distributed operational friction.
146	
147	- **Limitations:** Physical limits and cost. Hardware costs do not scale linearly. A commercial server with 128 cores and 2 terabytes of RAM is exponentially more expensive than sixteen commodity servers with 8 cores and 128 gigabytes of RAM. Furthermore, vertical scaling has an absolute hardware ceiling; once you reach the maximum memory and PCIe bus throughput of the largest commercially available motherboard, you have run out of road. Migrating a stateful production database to larger hardware also requires maintenance windows and runs the risk of costly downtime. [\[DI Preface p. 6\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=6&pdfBlockIndex=22&_agentLine=29)
148	
149	### <hepta-color type="text" color="yellow">Scaling Out (Horizontal Scaling / Shared-Nothing Architecture)</hepta-color>
150	
151	**Scaling out**, or <hepta-color type="text" color="yellow">**horizontal scaling**</hepta-color>, <hepta-color type="text" color="yellow">distributes the computational and storage load across multiple independent machines acting as a coordinated cluster</hepta-color>. In the database literature, this is known as a **shared-nothing architecture**. Each machine runs its own operating system, CPU, memory, and local disks; nodes communicate exclusively by passing messages across a standard network. [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=245&_agentLine=475)
152	
153	- **Advantages:** High theoretical capacity and fault tolerance. In modern cloud environments, provisioning additional commodity virtual machines or containers is rapid and programmatic. If configured properly, a cluster can scale horizontally to petabytes of data and millions of queries per second by partitioning data across nodes. Furthermore, if a single node suffers a hardware fault, the remaining cluster nodes can continue serving traffic. [\[DI Preface p. 6\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=6&pdfBlockIndex=22&_agentLine=29)
154	
155	- **Limitations:** Immense operational and architectural complexity. Moving from a single machine to a shared-nothing cluster introduces the entire spectrum of distributed systems hazards: network latency, packet loss, partial failures, split-brain conditions, distributed deadlocks, and the need for distributed consensus protocols to maintain consistency.
156	
157	In real-world engineering, effective architectures rarely adhere to a pure ideological extreme. <hepta-color type="text" color="yellow">A pragmatic architecture often combines both: running on a moderate number of fairly powerful machines is frequently simpler and far more cost-effective than managing hundreds of tiny, underpowered virtual machines</hepta-color>. [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=245&_agentLine=475)
158	
159	### Elasticity vs. Manual Capacity Scaling
160
161	Systems can be categorized by how they adjust capacity when load shifts:
162	
163	- **Elastic systems:** These platforms automatically provision or deprovision compute instances in real time in response to measured metric triggers (such as CPU utilization exceeding 70% or queue depth surpassing 5,000 items). Elasticity is particularly effective when traffic is volatile and unpredictable, such as sudden surges during a flash sale. [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=246&_agentLine=476)
164	
165	- **Manually scaled systems:** Here, human engineers monitor traffic trends, model upcoming capacity requirements, and deliberately provision additional infrastructure ahead of time. [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=246&_agentLine=476)
166	
167	While auto-scaling sounds appealing on paper, manually scaled systems are often preferred for stateful storage tiers. Automatic elasticity in a database cluster can introduce dangerous cascading feedback loops. For example, if a sudden query spike overloads several database nodes, an elastic orchestrator might attempt to spin up new nodes and immediately trigger data rebalancing. The massive network and disk I/O required to transfer data partitions across nodes can push the already struggling cluster into a complete collapse. Manual scaling avoids these operational surprises. [\[DDIA p. 39\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=39&pdfBlockIndex=246&_agentLine=476)
168	
169	### The Stateless vs. Stateful Divide
170	
171	The effort required to scale depends fundamentally on whether a component is stateless or stateful:
172	
173	- **Stateless services:** Web servers, API gateways, and microservice business-logic containers store no persistent state locally. Scaling them horizontally is straightforward: spin up ten additional instances behind a load balancer and register them in DNS or a service discovery registry. If an instance crashes, it can be terminated and replaced instantly with zero data loss. [\[DDIA pp. 39–40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=40&pdfBlockIndex=247&_agentLine=478)
174	
175	- **Stateful services:** Databases, message brokers, and distributed file systems must preserve persistent state across restarts. Distributing stateful systems introduces partition routing, distributed locking, replication lag, schema synchronization, and data migration challenges. [\[DDIA pp. 39–40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=40&pdfBlockIndex=247&_agentLine=478)
176	
177	For this reason, standard architectural practice is to scale the stateless layer horizontally as early as needed, while keeping the stateful database layer on a single, vertically scaled node (often with read-only replicas) for as long as possible. A database should only be horizontally partitioned across a cluster when write volume, storage size, or strict geographic availability requirements make a single machine physically incapable of handling the workload. [\[DDIA pp. 39–40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=40&pdfBlockIndex=247&_agentLine=478)
178	
179	### No "Magic Scaling Sauce"
180	
181	There is no universal, one-size-fits-all scalable architecture—no "magic scaling sauce" that can be poured onto any arbitrary application. [\[DDIA p. 40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=40&pdfBlockIndex=249&_agentLine=480)
182	
183	A system handling 100,000 requests per second where each payload is 1 kilobyte faces a completely different set of architectural bottlenecks (network packet processing, TCP connection overhead, context switching, CPU cache invalidation) than a system processing 3 requests per minute where each payload is a 2-gigabyte video file (disk sequential I/O, memory buffering, network stream bandwidth). Both systems move identical total data volumes across the network, but their internal data pipelines, storage formats, and threading models must be designed in fundamentally different ways. [\[DDIA p. 40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=40&pdfBlockIndex=250&_agentLine=481)
184	
185	Scalable architecture is always tailored to specific load parameters: the ratio of reads to writes, the fan-out distribution, the degree of skew in data access, and latency SLOs. Designing for scale is the discipline of selecting the right foundational building blocks—relational tables, key-value stores, append-only logs, and caches—and connecting them to absorb the specific mechanical pressures generated by your workload. [\[DDIA p. 40\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=40&pdfBlockIndex=251%2C252&_agentLine=482-483)
186	
187	## Looking Ahead: Maintainability and Database Internals
188	
189	Understanding load parameters and measuring performance with percentiles gives us the tools to evaluate a system's scalability. But scalability is only the second pillar of robust data systems; a system that scales effortlessly is useless if it is too brittle to operate, too complex to understand, or impossible to modify safely. In the next lessons, we will explore the third pillar—**Maintainability**—breaking down operability, simplicity, and evolvability, before peering directly into the mechanical heart of a database engine to see how memory, disk layouts, and storage invariants shape system performance from the ground up.

## Note 6: Course Roadmap

- id: `71b2ecbe-a37e-4763-88cc-2011bc86e971`
- last_edited: 2026-11-10T15:46:43.704Z
- whiteboards: unplaced
- change: new since 2026-11-08; full text not in the prior snapshot

card "Course Roadmap" [71b2ecbe-a37e-4763-88cc-2011bc86e971] 216 lines
--- Databases ---
none
1	# Course Roadmap
2	
3	> **Source:** [DDIA Preface: Outline of This Book](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=18&pdfBlockIndex=88%2C89%2C90%2C91%2C92%2C93&_agentLine=282-288) · [DI Preface: Audience of This Book](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=8&pdfBlockIndex=27%2C28%2C29%2C30%2C31%2C32%2C33&_agentLine=36-42)
4	>
5	> **Martin Kleppmann (Author of DDIA)** outlines how *Designing Data-Intensive Applications* structures the modern data landscape across single-machine foundations, distributed data challenges, and derived data pipelines. **Alex Petrov (Author of DI)** establishes that understanding the internal mechanisms of storage and distributed protocols turns arbitrary tooling choices into predictable engineering decisions.
6	
7	Imagine you are in a system design interview for a senior backend position. The interviewer asks: *"Our user profile service experiences a 50x read spike during flash sales. How do you handle this?"*
8	
9	A typical response sounds like this: *"We should add Redis in front of the database because Redis is fast and caches the data."*
10	
11	The interviewer pauses and asks: *"Why is Redis fast? What happens if two concurrent updates hit the database while the cache is being invalidated? What happens to your memory footprint when the working set exceeds physical RAM?"*
12	
13	At that moment, the conversation changes. The candidate who relies on engineering intuition or high-level architecture buzzwords hits a wall. But a candidate who understands systems from first principles answers very differently:
14	
15	*"Redis is an in-memory, single-threaded key-value store. It achieves sub-millisecond read latency because it avoids random disk I/O entirely and eliminates thread contention locks on its primary execution loop. However, introducing it creates two concrete trade-offs: first, cost and capacity limits, because RAM costs roughly 10 to 20 times more per gigabyte than SSD storage; second, consistency risks, because cache invalidation across two independent systems without two-phase commit creates race conditions and stale reads. For user profiles, if eventual consistency of a few seconds is acceptable, we can use a cache-aside pattern with a bounded TTL; if strict freshness is mandatory, we should instead look at read replicas with monotonic read guarantees."*
16	
17	The difference between those two answers is not years of experience or natural talent. It is **precise vocabulary grounded in internal mechanisms**.
18	
19	When you understand the exact physical and algorithmic trade-offs inside your tools, system design stops feeling like an arbitrary guessing game. You no longer memorize canned architecture templates. Instead, you analyze requirements, identify bottlenecks, and defend every design decision out loud.
20	
21	This course builds that mental model from the ground up by weaving together two landmark works: Martin Kleppmann's *Designing Data-Intensive Applications* (DDIA) [\[1\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=18&pdfBlockIndex=88&_agentLine=282) and Alex Petrov's *Database Internals* (DI) [\[2\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=8&pdfBlockIndex=28&_agentLine=37). Here is the map of how they fit together and where we are heading.
22	
23	---
24	
25	## Moving Beyond Intuition: The Power of Mechanistic Vocabulary
26	
27	In backend engineering, intuition is valuable. It helps you quickly spot an N+1 query bug or guess that an index is missing. But in architecture reviews and system design interviews, pure intuition has a fatal flaw: it cannot clearly state trade-offs.
28	
29	Every architectural decision is a compromise:
30	
31	- If you optimize for low-latency writes, you usually pay with more expensive reads or background compaction overhead.
32	
33	- If you replicate data across three datacenters for high availability, you must either tolerate stale reads or pay the latency cost of distributed coordination.
34	
35	- If you choose a schemaless document store for fast feature iteration, you push schema validation, migration overhead, and join complexity into your application code.
36	
37	When engineers lack mechanistic vocabulary, they use vague labels: *"Cassandra is good for big data"*, *"Kafka is real-time"*, *"Postgres is reliable"*. These phrases explain nothing. Buzzwords obscure the physical reality of hardware, operating systems, and network links [\[3\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=18&pdfBlockIndex=86&_agentLine=280).
38	
39	To communicate like a senior engineer, you must describe the concrete mechanism beneath the abstraction:
40	
41	- Instead of saying *"Cassandra handles heavy writes easily"*, you explain: *"Cassandra uses an LSM-tree (Log-Structured Merge-tree) storage engine. Writes are appended sequentially to a write-ahead log and an in-memory memtable, avoiding random in-place disk updates. This maximizes write throughput at the cost of background compaction I/O and multi-file read lookups."*
42	
43	- Instead of saying *"PostgreSQL handles bank transfers well"*, you explain: *"PostgreSQL uses B-tree indexes pointing to heap pages, guarded by a Write-Ahead Log (WAL) and Multi-Version Concurrency Control (MVCC). It provides strict ACID isolation without locking readers, making it ideal for point lookups and complex multi-row transactions."*
44	
45	By learning how databases manage bytes, memory buffers, and network packets, you gain the confidence to defend your choices in any technical setting [\[4\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=8&pdfBlockIndex=31&_agentLine=40).
46	
47	---
48	
49	## The Three-Part Architecture of DDIA
50	
51	Martin Kleppmann organizes modern data systems into three sequential stages, moving from a single machine to a distributed cluster, and finally to an entire enterprise data ecosystem [\[5\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=18&pdfBlockIndex=89&_agentLine=283).
52	
53	```
54	   ┌─────────────────────────────────────────────────────────────────┐
55	   │ Part I: Foundations of Data Systems                             │
56	   │ (Single Node: Data Models, Storage Engines, Binary Formats)     │
57	   └───────────────────────────────┬─────────────────────────────────┘
58	                                   │
59	                                   ▼
60	   ┌─────────────────────────────────────────────────────────────────┐
61	   │ Part II: Distributed Data                                       │
62	   │ (Multiple Nodes: Replication, Sharding, Clocks, Consensus)      │
63	   └───────────────────────────────┬─────────────────────────────────┘
64	                                   │
65	                                   ▼
66	   ┌─────────────────────────────────────────────────────────────────┐
67	   │ Part III: Derived Data                                          │
68	   │ (Ecosystem: Batch Processing, Stream Processing, Integration)   │
69	   └─────────────────────────────────────────────────────────────────┘
70	```
71	
72	### <hepta-color type="text" color="yellow">Part I: Foundations of Data Systems (The Single Machine)</hepta-color>
73	
74	<hepta-color type="text" color="yellow">Before reasoning about distributed clusters, you must understand how a single machine processes, indexes, and encodes data </hepta-color><hepta-color type="text" color="yellow">[\[6\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=18&pdfBlockIndex=90&_agentLine=284)</hepta-color><hepta-color type="text" color="yellow">.</hepta-color>
75	
76	Part I establishes the core foundations:
77	
78	- **Core Metrics (Chapter 1):** How do we rigorously define **reliability** (tolerating hardware faults, software bugs, and human error), **scalability** (measuring load with percentiles like P99 rather than averages), and **maintainability** (operability, simplicity, evolvability)?
79	
80	- **Data Models and Query Languages (Chapter 2):** How do relational tables, document hierarchies, and graph networks represent domain relationships? We examine why the declarative nature of SQL enables query optimizers to find access paths that imperative code cannot match.
81	
82	- **Storage and Retrieval (Chapter 3):** When your application executes `db.save(user)`, what physical operations happen on disk? We trace the two dominant families of storage engines:
83	
84	  1. *Log-structured engines* (LSM-trees, SSTables) that optimize for sequential write throughput.
85	
86	  2. *Page-oriented update-in-place engines* (B-trees) that optimize for predictable read performance.
87	
88	- **Data Encoding and Evolution (Chapter 4):** Code changes frequently, but historical data lives indefinitely in databases. We examine how binary encoding formats (Protocol Buffers, Thrift, Avro) guarantee backward and forward compatibility as schemas evolve over time.
89	
90	A solid grasp of single-node storage mechanics is essential. If you do not know how an engine reads from disk, you cannot predict how it will behave when distributed across fifty nodes.
91	
92	### <hepta-color type="text" color="yellow">Part II: Distributed Data (Multiple Machines and Network Boundaries)</hepta-color>
93	
94	<hepta-color type="text" color="yellow">When data volume, write throughput, or availability requirements exceed the capacity of a single physical machine, you must distribute your data across multiple nodes </hepta-color><hepta-color type="text" color="yellow">[\[7\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=18&pdfBlockIndex=91&_agentLine=285)</hepta-color><hepta-color type="text" color="yellow">. But spreading data across a network introduces fundamental challenges:</hepta-color>
95	
96	- **Replication (Chapter 5):** Keeping identical copies of data on multiple nodes. We examine single-leader, multi-leader, and leaderless architectures. We analyze practical anomalies such as replication lag, stale reads, read-your-writes violations, and write conflicts.
97	
98	- **Partitioning / Sharding (Chapter 6):** Splitting a massive dataset into independent subsets. We compare key-range partitioning (great for range scans, vulnerable to hot spots) with hash-based partitioning (great for even distribution, poor for range scans). We explore secondary index routing and dynamic cluster rebalancing.
99	
100	- **Transactions (Chapter 7):** How do databases guarantee safety amid concurrent access and sudden node crashes? We dissect ACID semantics and isolation levels—from Read Committed and Snapshot Isolation to Serializable Snapshot Isolation (SSI)—and identify anomalies like dirty reads, non-repeatable reads, lost updates, and write skew.
101	
102	- **The Trouble with Distributed Systems (Chapter 8):** The defining characteristic of a distributed system is **partial failure**—one part of the system breaks while the rest continues running without knowing what failed. We confront the harsh realities of physical infrastructure: packet loss, nondeterministic network delays, clock drift, NTP synchronization jumps, and garbage collection pauses.
103	
104	- **Consistency and Consensus (Chapter 9):** How can independent nodes agree on a single source of truth when clocks cannot be trusted and messages can be lost? We analyze linearizability (the recency guarantee), total order broadcast, two-phase commit (2PC), and distributed consensus protocols like Paxos and Raft.
105	
106	### Part III: Derived Data (Heterogeneous Systems and Asynchronous Pipelines)
107	
108	In modern enterprise architectures, no single database satisfies every operational requirement [\[8\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/30b32f2a-80bd-4825-a0b0-6778f3e57dd9?pdfPage=19&pdfBlockIndex=93&_agentLine=288). A production system typically uses:
109	
110	- PostgreSQL for ACID transactional writes (system of record).
111	
112	- Redis for fast in-memory caching.
113	
114	- Elasticsearch for full-text search and analytical filtering.
115	
116	- Snowflake or BigQuery for deep analytics and business reporting.
117	
118	Part III addresses how to coordinate these systems into a unified data architecture without creating distributed transaction nightmares:
119	
120	- **Batch Processing (Chapter 10):** Processing bounded, historical datasets using the Unix pipeline philosophy scaled to clusters (MapReduce, Spark). We examine distributed joins, map-side optimizations, and the resilience of deterministic, immutable inputs.
121	
122	- **Stream Processing (Chapter 11):** Processing unbounded, real-time event streams. We analyze partitioned append-only message logs (Apache Kafka), consumer offset management, Change Data Capture (CDC), event sourcing, event-time windowing, and exactly-once processing semantics.
123	
124	- **The Future of Data Systems (Chapter 12):** Unbundling database primitives. Instead of treating a database as an opaque black box, we treat caches, search indexes, and data warehouses as **derived data views** kept in sync through asynchronous log-based event streams. We conclude with end-to-end correctness guarantees, data integrity checks, and ethical engineering practices.
125	
126	---
127	
128	## Layering Database Internals: The Mechanistic Deep Dive
129	
130	DDIA provides an exceptional macro-level perspective on distributed systems and data architectures. However, to stand out in advanced system design and infrastructure roles, you must also be able to zoom into the engine itself [\[9\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=8&pdfBlockIndex=30&_agentLine=39).
131	
132	This is where Alex Petrov's *Database Internals* (DI) plugs in. Throughout this course, whenever DDIA introduces an architectural abstraction, DI opens the engine to inspect the exact data structures and byte layouts.
133	
134	```
135	DDIA High-Level Concept             Database Internals Deep Dive
136	┌──────────────────────────────┐    ┌──────────────────────────────────────────────┐
137	│ B-Tree Indexes               │───▶│ 4KB/8KB Page Layout, Slotted Pages,          │
138	│ (DDIA Ch 3)                  │    │ Cell Offsets, Node Splits & Sibling Pointers │
139	└──────────────────────────────┘    └──────────────────────────────────────────────┘
140	┌──────────────────────────────┐    ┌──────────────────────────────────────────────┐
141	│ LSM-Trees & SSTables         │───▶│ Memtable Skiplists, Bloom Filters,           │
142	│ (DDIA Ch 3)                  │    │ Leveled vs Size-Tiered Compaction, RUM       │
143	└──────────────────────────────┘    └──────────────────────────────────────────────┘
144	┌──────────────────────────────┐    ┌──────────────────────────────────────────────┐
145	│ Crash Recovery & Durability  │───▶│ Write-Ahead Log (WAL), Steal/No-Force Policy,│
146	│ (DDIA Ch 7)                  │    │ ARIES Recovery (Analysis, Redo, Undo)        │
147	└──────────────────────────────┘    └──────────────────────────────────────────────┘
148	┌──────────────────────────────┐    ┌──────────────────────────────────────────────┐
149	│ Distributed Consensus        │───▶│ Leader Election State Machines, Term Counts, │
150	│ (DDIA Ch 9)                  │    │ Log Matching Invariants, Joint Consensus     │
151	└──────────────────────────────┘    └──────────────────────────────────────────────┘
152	```
153	
154	Consider three concrete examples of how DI deepens DDIA:
155	
156	### 1. From "Page-Based B-Tree" to Slotted Page Mechanics
157	
158	DDIA explains that B-trees break storage down into fixed-size pages (typically 4 KB to 8 KB) and update values in place. 
159	
160	DI takes you inside that single 8 KB block [\[10\]](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/de8cfe5b-0c95-494c-8d1a-6ce44e51609d?pdfPage=8&pdfBlockIndex=29&_agentLine=38). You will see how a **slotted page** is organized:
161	
162	- The page header sits at the very beginning of the block, growing downward.
163	
164	- Actual record data (cells) is written from the very end of the block, growing upward.
165	
166	- An array of cell pointers (indirection slots) in the header tracks the precise byte offset of each record.
167	
168	This indirection allows the database to store variable-length strings and delete records without shifting kilobytes of data across disk sectors. When a page runs out of contiguous space, the engine defragments the page in RAM. When it overflows completely, it triggers a recursive node split up the tree hierarchy.
169	
170	### 2. From "Append-Only Log" to Compaction and Amplification Trade-offs
171	
172	DDIA describes how an LSM-tree buffers writes in memory and flushes sorted runs (SSTables) to disk.
173	
174	DI equips you with the **RUM Conjecture** (Read, Update, Memory/Space amplification) to evaluate write paths mathematically:
175	
176	- You will analyze how **Bloom filters** allow the engine to skip 99% of SSTable disk lookups for missing keys by hashing keys into bit vectors.
177	
178	- You will examine the trade-offs between **Size-Tiered Compaction** (which groups SSTables of similar sizes, offering high write throughput at the cost of high temporary disk space) and **Leveled Compaction** (which splits data into exponentially growing tiers, minimizing read amplification and disk overhead at the expense of higher write amplification).
179	
180	### 3. From "Crash Safety" to WAL and ARIES Recovery
181	
182	DDIA explains that databases use a write-ahead log to recover after a sudden power loss.
183	
184	DI walks you through the exact **ARIES** (Algorithm for Recovery and Isolation Exploiting Semantics) recovery sequence:
185	
186	- Why modern engines use a **Steal/No-Force** buffering policy: they allow uncommitted dirty pages to be written to disk (*Steal*) to free up buffer RAM, and they do not force dirty pages to disk at transaction commit time (*No-Force*) to avoid random synchronous disk writes.
187	
188	- The three distinct recovery phases executed when a crashed database reboots:
189	
190	  1. **Analysis Phase:** Scanning the WAL forward from the last checkpoint to identify active transactions and dirty buffer pages.
191	
192	  2. **Redo Phase:** Replaying all logged actions forward to bring the database back to the exact physical state it had before the crash.
193	
194	  3. **Undo Phase:** Scanning backward to reverse the modifications of all uncommitted transactions, ensuring atomicity.
195	
196	When you master both layers—the macro architecture of DDIA and the micro mechanics of DI—you possess an uncommon engineering depth. You understand not only what components to connect, but precisely how each component executes under load.
197	
198	---
199	
200	## How to Approach This Course
201	
202	To get the most out of this material, keep three principles in mind throughout our journey:
203	
204	1. **Focus on the "Why" Before the "What":** Never memorize architectural patterns in isolation. When we study a data structure or protocol, ask: *What physical hardware limitation or failure scenario forced engineers to invent this?*
205	
206	2. **Translate Mechanism into Trade-Offs:** Every time you learn an internal mechanism (such as multi-version concurrency control or write-ahead logging), immediately formulate its practical trade-off. Ask yourself: *What does this design optimize for, and what does it sacrifice?*
207	
208	3. **Connect Storage Engines to Distributed Systems:** Watch how single-node concepts reappear at scale. A single-node WAL reappears in Part II as a distributed replication stream; a single-node sorted index reappears in Part III as a partitioned log in Apache Kafka.
209	
210	---
211	
212	## Setting the Stage for Data-Intensive Systems
213	
214	We have mapped the road ahead, from single-machine pages and indexes to distributed consensus protocols and stream-processing pipelines. With our compass set and our core mental model established, we are ready to build our foundation from first principles.
215	
216	In the next part, we examine what truly defines a **data-intensive application**, uncover why CPU cycles are rarely the primary bottleneck in modern systems, and explore why production architectures inevitably combine relational engines, in-memory caches, search indexes, and message queues into a single coordinated system.

## Note 7: Lesson 1 note

- id: `9acc0530-d05d-4cf4-a976-bad21bcb4c8e`
- last_edited: 2026-11-14T09:27:55.423Z
- whiteboards: Database and Distributed System
- change: new since 2026-11-08; full text not in the prior snapshot

card "Lesson 1 note" [9acc0530-d05d-4cf4-a976-bad21bcb4c8e] 229 lines
--- Databases ---
none
1	# Lesson 1 note
2	
3	This lesson maps the foundational landscape of data-intensive systems, distinguishing compute-bound from data-bound workloads and exploring why production architectures compose specialized storage tools. It then examines system reliability under hardware, software, and human faults, and analyzes scalability through load parameters, the Twitter fan-out trade-off, and response-time percentiles.
4	
5	### [Course Roadmap](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/71b2ecbe-a37e-4763-88cc-2011bc86e971)
6	
7	- **Moving Beyond Intuition via Mechanistic Vocabulary:**
8	
9	  - Senior system architecture requires articulating concrete physical and algorithmic trade-offs (e.g., sequential vs. random I/O, memory bus limits, lock contention) rather than repeating high-level buzzwords.
10	
11	  - Understanding internal database mechanisms (such as LSM-trees vs. B-trees, WAL, MVCC) allows engineers to systematically defend architectural choices under load.
12	
13	- **The Three-Part DDIA Framework:**
14	
15	  - *Part I (Single-Machine Foundations):* Data models, storage engines, and binary serialization formats governing how a single node processes, stores, and evolves state.
16	
17	  - *Part II (Distributed Data):* Managing state across network boundaries, focusing on replication, partitioning, transactions, partial failures, and distributed consensus.
18	
19	  - *Part III (Derived Data):* Integrating heterogeneous systems asynchronously through batch and stream pipelines (e.g., Kafka, Spark, CDC) to create derived views.
20	
21	- **Layering Database Internals (DI) Mechanistic Depth:**
22	
23	  - Supplements architectural concepts with exact storage engine layouts: slotted pages, cell offsets, and node splits inside 8 KB B-tree blocks.
24	
25	  - Formalizes write-path optimizations using the RUM conjecture (Read, Update, Memory amplification) and compaction trade-offs in LSM-trees.
26	
27	  - Analyzes durability protocols: Steal/No-Force buffer management policies and ARIES crash recovery (Analysis, Redo, Undo phases).
28	
29	### [Data-Intensive Applications](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/819c0955-633a-4600-8ef6-a8249a923334)
30	
31	- **Data-Intensive vs. Compute-Intensive Bottlenecks:**
32	
33	  - Compute-intensive tasks saturate raw CPU arithmetic units (e.g., video transcoding, matrix multiplication).
34	
35	  - Data-intensive systems are constrained by data volume, complexity, or velocity; the CPU is frequently idle in an `iowait` state while waiting for disk blocks, memory bus bandwidth, network RTT, or lock release.
36	
37	- **The Five Standard Building Blocks:**
38	
39	  - *Databases:* Persist primary state of record with ACID guarantees (e.g., PostgreSQL).
40	
41	  - *Caches:* Provide low-latency, volatile in-memory reads to shield disk-bound databases from read spikes (e.g., Redis).
42	
43	  - *Search Indexes:* Organize text and attributes into inverted indexes for tokenized fuzzy search and multi-faceted filtering (e.g., Elasticsearch).
44	
45	  - *Message Queues / Streams:* Decouple producers from consumers and provide asynchronous buffering/backpressure (e.g., RabbitMQ, Kafka).
46	
47	  - *Batch Processors:* Maximize throughput over cold, accumulated datasets offline (e.g., Spark).
48	
49	- **Blurred Boundaries in Modern Tooling:**
50	
51	  - Infrastructure tools increasingly span categories (e.g., Redis supporting disk AOF persistence and streams; Kafka functioning as an immutable distributed storage log; PostgreSQL handling JSONB documents and inverted GIN indexes).
52	
53	  - Tools must be evaluated by their underlying physical storage engine and recovery semantics rather than traditional taxonomic labels.
54	
55	- **Composite Data Systems and the Hazards of Application "Glue":**
56	
57	  - Because no single tool optimizes every access pattern, production systems combine specialized engines behind an API.
58	
59	  - Relying on application code to manually synchronize multiple stores creates major failure modes:
60	
61	    - *Stale Cache:* Failures or crashes between DB commit and cache eviction leave outdated data in cache until TTL expiration.
62	
63	    - *Dual-Write Hazards:* Partial failures during dual writes cause divergent states between the primary database and secondary search index.
64	
65	    - *Out-of-Order Inversions:* Network jitter and concurrent workers cause out-of-order writes, permanently corrupting downstream state.
66	
67	  - *Robust Solution:* Asynchronous Log-Based Change Data Capture (CDC)—writing solely to the primary database's Write-Ahead Log (WAL) and streaming committed mutations through Kafka to downstream consumers.
68	
69	- **The Three Core System Concerns:**
70	
71	  - *Reliability:* Continuing to work correctly despite hardware, software, or human faults.
72	
73	  - *Scalability:* Viable engineering strategies to maintain performance as load parameters grow.
74	
75	  - *Maintainability:* Operability (observability and control), Simplicity (managing accidental complexity), and Evolvability (safe schema and code evolution).
76	
77	### [Reliability and Faults](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/ace28483-eb3b-40ba-982e-42a8e3ee1f19)
78	
79	- **Fault vs. Failure:**
80
81	  - A *fault* is a localized component deviation from specification (e.g., a bad disk, a crashed VM, dropped packets).
82	
83	  - A *failure* occurs when the system as a whole ceases providing service to users (e.g., 500 errors, data loss).
84	
85	  - Fault tolerance aims to isolate and contain localized faults through redundancy before they cascade into systemic failures.
86	
87	- **Hardware Faults at Scale:**
88	
89	  - At single-machine scale, disk failure seems rare; in a cluster of 10,000 disks with a 30-year MTTF, approximately 1 disk fails every day as background statistical noise.
90	
91	  - Modern architecture shifts fault tolerance from expensive single-node hardware redundancy (RAID, dual power supplies) to software-level replication across commodity nodes, enabling continuous rolling upgrades without downtime.
92	
93	- **Software Errors and Cascading Failures:**
94	
95	  - Unlike independent hardware faults, software defects are correlated and systematic across identical nodes.
96	
97	  - *Triggers:* Poison pill payloads, shared clock jumps/leap seconds, synchronized memory/goroutine leaks.
98	
99	  - *Cascading Failures:* One failing node sheds load onto peers, saturating their queues, triggering client retries, and compounding traffic into a total cluster collapse.
100	
101	  - *Defenses:* Strict RPC timeouts, circuit breakers to fail fast, rate limiting/backpressure, decoupled crash-only designs, and self-checking invariants.
102	
103	- **Human Errors:**
104	
105	  - Operator error (misconfigurations, bad deployments, manual schema accidents) is the leading cause of production outages (75%+).
106	
107	  - Mitigated through error-minimizing abstractions, isolated sandbox environments, canary deployments with fast rollback mechanisms, recomputable data derived from append-only logs, and rich telemetry (metrics, logs, distributed traces).
108	
109	- **Chaos Engineering:**
110	
111	  - Error-handling code is rarely executed and degrades silently unless continuously tested.
112	
113	  - Deliberately injecting controlled faults in production during business hours (e.g., Netflix Chaos Monkey) exercises recovery logic and proves the system can withstand failures routinely.
114	
115	### [Describing Load](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/1072f5b3-eb31-4767-92a1-4bb8d36b2af1)
116	
117	- **Quantifying Load Parameters:**
118	
119	  - Scalability cannot be discussed in the abstract; it requires identifying the specific parameters stressing hardware (e.g., read/write ratios, requests per second, cache hit rates, connection counts).
120	
121	  - Monitoring the wrong parameter leads to misdirected optimizations (e.g., high read QPS hitting RAM is cheap, while modest write QPS updating secondary indexes can saturate disk I/O).
122	
123	- **Twitter Timeline Fan-Out Case Study:**
124	
125	  - Core load profile (2012): 4.6k write req/s (peak 12k) vs. 300k read req/s (\~65:1 read-to-write ratio).
126	
127	  - *Approach 1 (Fan-out on Read / Pull):* Posting a tweet is a simple $O(1)$ database insert, but reading a timeline requires joining `tweets`, `users`, and `follows`, sorting thousands of rows on the fly across 300k read requests/sec, causing severe CPU and disk saturation.
128	
129	  - *Approach 2 (Fan-out on Write / Push):* Timelines are precomputed into per-user in-memory mailbox caches (e.g., Redis lists) for instantaneous $O(1)$ reads. However, writes suffer massive *write amplification*: an average of 75 followers turns 4.6k tweets/s into 345k cache writes/s.
130	
131	- **The Skewed Distribution & Celebrity Problem:**
132	
133	  - Averages conceal operational reality. Follower counts follow a power-law distribution: most users have <50 followers, but celebrities have >30 million followers.
134	
135	  - Fan-out on write for a celebrity enqueues 30,000,000 discrete cache updates, saturating worker queues and violating Twitter's 5-second timeline delivery SLA. The true load parameter is the distribution of followers per user weighted by tweet frequency.
136	
137	- **The Hybrid Architecture:**
138	
139	  - Systems do not have to choose a single uniform write path.
140	
141	  - *Normal users (<10,000 followers):* Use Fan-out on Write to provide instant reads for 99% of traffic.
142	
143	  - *Celebrity accounts:* Bypass fan-out on write; write the tweet once to the primary post history.
144	
145	  - *Read Path:* Fetch the user's precomputed cache, query the few followed celebrities in parallel, and merge-sort both streams in memory.
146	
147	### [Performance and Scaling](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/e5f0749e-7fae-47f1-9439-d93fa9338988)
148	
149	- **Measuring Performance:**
150	
151	  - Batch systems optimize for *throughput* (total work completed per unit time).
152	
153	  - Online interactive systems optimize for *response time* (end-to-end client-perceived duration, including network RTT, queueing delay, and service time). *Latency* refers strictly to time spent waiting dormant before processing.
154	
155	- **Percentiles vs. The Arithmetic Mean:**
156	
157	  - The mean obscures outliers and misrepresents the typical experience.
158	
159	  - *Median (P50):* Represents typical user experience.
160
161	  - *Tail Latencies (P95, P99, P99.9):* Measure worst-case user experiences. High-value power users typically accumulate the most data, making them the most likely to experience tail latency.
162	
163	  - Percentiles cannot be averaged across servers; they must be aggregated globally using histograms (e.g., HdrHistogram, t-digest).
164	
165	- **Queueing Delays and Head-of-Line Blocking:**
166	
167	  - Under high utilization, requests spend most of their life waiting in worker queues rather than executing on the CPU. A slow request holding a thread blocks subsequent lightweight queries behind it.
168	
169	  - Artificial load tests must use *open-loop* generation (independent arrival rates) rather than closed-loop testing to avoid masking queueing delays.
170	
171	- **Tail Latency Amplification:**
172	
173	  - When a client request triggers $N$ parallel RPCs to backend services, the client waits for the slowest call.
174	
175	  - If a single backend call has a 99% chance of being fast ($p = 0.01$ slow), the probability of the client hitting a slow call is $1 - (0.99)^N$.
176	
177	    - For $N = 10$, probability of a slow request is $\approx 9.56\%$.
178	
179	    - For $N = 100$, probability of a slow request is $\approx 63.4\%$.
180	
181	- **Scaling Up vs. Scaling Out:**
182	
183	  - *Scaling Up (Vertical):* Simple, preserves ACID transactions and avoids network boundaries, but incurs non-linear hardware costs and hits a hard physical ceiling.
184	
185	  - *Scaling Out (Horizontal / Shared-Nothing):* Provides high theoretical capacity and node fault tolerance, but introduces immense distributed systems complexity (network partitions, split-brain, consensus).
186	
187	  - *Pragmatic Architecture:* Combine moderately powerful machines rather than hundreds of tiny VMs; scale stateless application tiers horizontally while keeping stateful databases vertically scaled until partitioned sharding is physically mandatory.
188	
189	  - *Elasticity Hazards:* Automatic auto-scaling on stateful clusters can trigger catastrophic feedback loops (node overload triggers rebalancing I/O, crashing the remaining cluster).
190	
191	## Q&A
192	
193	- **Q:** What is an Inverted Index, and doesn't it consume significantly more storage space than standard storage?
194	
195	  - Inverted indexes flip the data mapping from "Document $\to$ Content" to "Word/Token $\to$ Document List (Posting List)," enabling instant $O(1)$ or $O(\log N)$ term lookups without full-table text scans.
196	
197	  - It does incur substantial storage overhead (often 50% to 100%+ of the original text volume) to store posting lists, term dictionaries, term frequencies, and token positions for phrase matching.
198	
199	  - Modern engines mitigate this cost using specialized bit-level compression techniques, including Delta Encoding on sorted Doc IDs and Finite State Transducers (FST) for in-memory dictionary prefix/suffix sharing.
200	
201	- **Q:** Are databases and search indexes duplicating data, and is their storage identical?
202	
203	  - Yes, systems intentionally duplicate data across different physical structures (data redundancy) to optimize for different access patterns.
204	
205	  - Primary relational databases store records in 8 KB heap pages with B-tree indexes focused on transactional integrity and row updates, whereas search engines duplicate relevant text fields into inverted index structures, requiring 1.5x to 3x more disk space.
206	
207	  - Production architectures minimize storage amplification by syncing only searchable attributes (ID, title, tags) to the search engine, while leaving heavy operational data in the primary database.
208	
209	- **Q:** Do composite systems sync storage tiers in real time, or is it eventual consistency?
210	
211	  - In high-throughput production systems, synchronization is almost exclusively **eventual consistency** handled asynchronously via CDC or message streams.
212	
213	  - Enforcing immediate strong consistency across heterogeneous stores requires distributed locking (2PC), which causes catastrophic write latency inflation and dramatically reduces system availability if any single downstream engine experiences jitter.
214	
215	  - Real-world systems separate critical write paths (immediate consistency in the primary DB) from read-heavy search or feed paths that tolerate short propagation delays (tens to hundreds of milliseconds).
216	
217	- **Q:** Why does a composite system face tail latency amplification even when all backend services have low P99 latency?
218	
219	  - Tail latency compounds mathematically across independent parallel requests: the overall request is bound by the slowest dependency ($P(\text{slow}) = 1 - (1 - P_{\text{slow}})^N$).
220	
221	  - Even if each microservice individually guarantees a 99% fast rate (P99), issuing 10 parallel RPCs means the client faces nearly a 10% chance of experiencing a tail delay, while 100 parallel RPCs cause over 63% of user requests to degrade.
222	
223	- **Q:** How can an automatic retry mechanism trigger a cascading cluster failure?
224	
225	  - When an edge-case request (poison pill) crashes a server instance due to an unhandled exception or panic, a load balancer often treats the connection drop as a transient network glitch and retries the identical request against a healthy peer.
226	
227	  - The second peer executes the same faulty logic and crashes immediately; the retry cycle repeats across each consecutive node until the entire cluster is taken down.
228	
229	  - Production resilience requires strict retry budgets, circuit breakers, and avoiding naive automatic retries on non-idempotent or systematic error codes.

## Note 8: Local-First Software course design

- id: `0541541e-48b5-42a1-852b-fa3c3d3df2fe`
- last_edited: 2026-11-10T15:43:42.050Z
- whiteboards: Course Material
- change: new since 2026-11-08; full text not in the prior snapshot

card "Design a short follow-on course called "Local-First Software". It is an elective after two existing courses, not a third main track and not another copy of DDIA or MIT 6.824." [0541541e-48b5-42a1-852b-fa3c3d3df2fe] 72 lines
--- Databases ---
none
1	Design a short follow-on course called "Local-First Software". It is an elective after two existing courses, not a third main track and not another copy of DDIA or MIT 6.824.
2	
3	Prerequisites the learner will already have:
4	
5	- Data Systems: reliability, replication lag, multi-leader writes, last-write-wins, the name CRDT, and transactions.
6	
7	- Distributed Systems: CAP, RPC failure semantics, Raft, and why strong consistency needs a leader or a quorum.
8	  Do not reteach storage engines, B-trees, LSM-trees, or Raft from scratch. When a idea depends on those, point back to the earlier course in one sentence.
9	
10	What this course is:
11	Local-first is a set of product principles, not an algorithm. The 2019 essay states the claim. CRDTs are the mechanism that makes the claim possible without a server as the source of truth. The learner should finish able to say what local-first keeps, what it gives up, and which paper actually proves which part.
12	
13	The seven ideals to teach, from the essay, not from a summary:
14	
15	1. No spinners: the working copy is local.
16	
17	2. Work is not trapped on one device.
18	
19	3. The network is optional.
20	
21	4. Collaboration still works.
22	
23	5. Data outlives the company and the app.
24	
25	6. Privacy and security by default.
26	
27	7. The user keeps ownership and control.
28	
29	Materials and the role of each. Do not give every PDF its own equal chapter.
30	
31	- Core, read in this order:
32	
33	  1. Kleppmann, Wiggins, van Hardenberg, McGranaghan. Local-First Software: You Own Your Data, in Spite of the Cloud. Onward! 2019. The claim and the seven ideals.
34	
35	  2. Kleppmann. Research for Practice: Convergence. A map of convergence. Use it to connect the essay to CRDTs, OT, and consensus. Not a separate unit.
36	
37	  3. Kleppmann and Beresford. A Conflict-Free Replicated JSON Datatype. 2017. The data model. This paper is older than the term local-first.
38	
39	  4. Kleppmann. Automerge: real-time data sync between edge devices. 2018. How devices sync and merge while offline.
40	
41	- Optional depth, one short unit, not required to finish the course:
42	
43	  - Litt, Lim, Kleppmann, van Hardenberg. Peritext. Rich-text intent, so formatting is not last-write-wins.
44	
45	  - Kleppmann. Making CRDTs Byzantine Fault Tolerant. What happens if a peer is malicious.
46	
47	  - Kleppmann et al. A highly-available move operation for replicated trees. Why moving a node in a tree is a different problem from editing a register.
48	
49	Course shape:
50	
51	- Short. About 6 to 8 topics, not 100 subtopics.
52	
53	- Each topic has a question, the paper section that answers it, and one trade-off against the server-centric design the learner already knows.
54	
55	- Separate three layers in every topic: the claim, the mechanism, and what is still open. Do not let a fluent summary replace the paper.
56	
57	- End with a design exercise: a note app whose source of truth is the device, not a cloud database. The learner must name what they lose compared with Spanner or a single-leader database: global order, a single current value, easy access control, and a place to run trust decisions. Also name what they keep: offline edits, ownership, and survival if the vendor shuts down.
58	
59	- Optional application, only if it serves the exercise: a desktop app that is the user's main runtime, with a phone or browser as a companion. Do not turn the course into a product spec.
60	
61	Expected outcome, write it in this spirit:
62	After this course the learner can explain local-first as a deliberate consistency trade, trace a concurrent JSON edit to a deterministic merge, and judge whether a product that says "offline-first" or "local-first" actually meets the seven ideals.
63	
64	Do not:
65	
66	- Start the course before the replication and Raft prerequisites.
67	
68	- Treat all seven PDFs as core readings.
69	
70	- Expand into a general distributed-systems survey.
71	
72	- Claim that CRDTs give linearizability or remove the need to think about conflicts. They remove a central merge server. They do not remove semantic conflict.

## Note 9: Lesson 3 note

- id: `dce95ceb-980c-446b-bc33-67440f8eadd1`
- last_edited: 2026-11-09T13:56:08.990Z
- whiteboards: Database and Distributed System
- change: new since 2026-11-08; full text not in the prior snapshot

card "Lesson 3 note" [dce95ceb-980c-446b-bc33-67440f8eadd1] 57 lines
--- Databases ---
none
1	# Lesson 3 note
2	
3	This lesson completed Topic 2 by analyzing RPC delivery semantics (at-least-once, at-most-once, and effective exactly-once) under network ambiguity, followed by essential Go concurrency idioms required to build deadlock-free, race-free Raft implementations.
4	
5	### [RPC Delivery Semantics](https://app.heptabase.com/5c2ef201-88c7-4a10-b65e-73612dc04438/card/f42bdfba-78ea-4137-a1a5-386568f17761)
6	
7	- The Fundamental Ambiguity of distributed communication:
8	
9	  - A client observing an RPC timeout cannot distinguish between four distinct failure scenarios: request dropped before arrival, server crashed pre-execution, server crashed post-execution, or reply dropped on return.
10	
11	  - A timeout represents a "failure to know" rather than a confirmed failure to execute, requiring explicit delivery semantics.
12	
13	- At-least-once delivery and idempotency:
14	
15	  - The client repeatedly retries on timeout until an acknowledgment is received; guarantees execution $\ge 1$ times.
16	
17	  - Safe only for **idempotent** operations (e.g., `Set(k, 10)` or deterministic MapReduce tasks), where executing multiple times yields the exact same final state.
18	
19	  - Dangerous for non-idempotent operations (e.g., `Increment(k, 1)` or account balances).
20	
21	- At-most-once delivery and duplicate detection:
22	
23	  - Guarantees execution 0 or 1 time by detecting and filtering duplicates.
24	
25	  - Requires unique Client IDs, monotonically increasing sequence numbers (XIDs), and a server-side state table caching the last seen XID and its execution result.
26	
27	  - If a duplicate XID arrives, the server returns the cached result without re-executing the operation.
28	
29	  - Key challenges include managing memory bloat from inactive client state and requiring persistent storage/replication so crash restarts do not wipe the deduplication history.
30	
31	- Exactly-once semantics:
32	
33	  - Theoretically impossible in arbitrary network failure environments due to the Two Generals' Problem.
34	
35	  - Practical systems (e.g., Raft-backed state machines, Kafka) provide "effective exactly-once" by coupling at-most-once duplicate detection tables with replicated, consensus-driven state persistence.
36	
37	- Go `net/rpc` default behavior:
38	
39	  - Provides basic "best effort" RPCs with no built-in retries or deduplication; developers must explicitly build fault-tolerant semantics on top.
40	
41	## Q&A
42	
43	- **Q:** What is the precise definition and purpose of an RPC?
44	
45	  - RPC (Remote Procedure Call) is an abstraction that allows a program to invoke a procedure or function on a remote computer across a network while syntactic code structure appears as if it were a local function call.
46	
47	  - It automates network transport, socket handling, and data serialization (marshalling/unmarshalling arguments and replies).
48	
49	  - It is a "leaky abstraction" because remote execution cannot completely mimic local execution: network latency is orders of magnitude higher, and partial failures introduce timeouts where execution status cannot be known with certainty.
50	
51	- **Q:** Is a Web service API also considered an RPC?
52	
53	  - Conceptually yes, because both mechanisms invoke execution on a remote machine across a network and confront identical challenges regarding partial failures and latency.
54	
55	  - Architectural distinction: RESTful Web APIs adopt a resource-oriented style focusing on nouns and HTTP methods (`GET /users/42`), while RPC adoption (e.g., gRPC, Go `net/rpc`) follows a function/action-oriented style focusing on verbs (`UserService.GetUser(42)`).
56	
57	  - Systems implementations and consensus engines favor binary RPCs over HTTP/REST due to significantly lower overhead, compact wire formats, and automatic generation of type-safe client stubs.

## Note 10: 入職後資產配置與 IB 匯款

- id: `ded74cff-c3de-409b-bcc3-3d8e7b02033e`
- last_edited: 2026-11-14T08:26:53.977Z
- whiteboards: Life
- change: new since 2026-11-08; full text not in the prior snapshot

card "入職後資產配置與 IB 匯款" [ded74cff-c3de-409b-bcc3-3d8e7b02033e] 60 lines
--- Databases ---
none
1	# 入職後資產配置與 IB 匯款
2	
3	2026-11 的分配草稿。現有現金 60 萬先全部留在台灣帳戶。下面是領薪水之後，每個月新存下來的錢怎麼扣。
4	
5	目標：40% 美股與美元、40% 台股、20% 現金。台股再對半，所以 0050 和台積自提各占新存款的 20%。
6	
7	假設：生活費一個月 3 萬。台積自提上限用公開新聞的月薪 20%，公司再補助買進金額的 15%（大約是自提的 18%）。補助不從存款扣。實際上限以入職後的計畫說明為準。本薪不是合約數字。
8	
9	## 第一年：每個月扣多少
10	
11	分紅會晚到。IB 那欄是每個月先存起來的錢，沒滿 10 萬不要匯。
12	
13	| 月入帳 | 能存 | 0050 | 台積自提 | 公司補助 | 認股買到 | IB 先存 | 留現金 | 何時匯 IB |
14	| --- | --- | --- | --- | --- | --- | --- | --- | --- |
15	| 5 萬 | 2 萬 | 0.4 萬 | 0.4 萬 | 0.07 萬 | 0.47 萬 | 0.8 萬 | 0.4 萬 | 約一年匯 10 萬 |
16	| 6 萬 | 3 萬 | 0.6 萬 | 0.6 萬 | 0.11 萬 | 0.71 萬 | 1.2 萬 | 0.6 萬 | 約三季匯 10 萬 |
17	| 7 萬 | 4 萬 | 0.8 萬 | 0.8 萬 | 0.14 萬 | 0.94 萬 | 1.6 萬 | 0.8 萬 | 約半年匯 10 萬 |
18	| 8 萬 | 5 萬 | 1 萬 | 1 萬 | 0.18 萬 | 1.18 萬 | 2 萬 | 1 萬 | 半年匯 12 萬 |
19	
20	## 年收平均進帳戶：每個月扣多少
21	
22	150 到 300 萬如果平均進帳戶才用這張。不是 12 月入職的第一年。
23	
24	| 年收 | 月入帳 | 能存 | 0050 | 台積自提 | 公司補助 | 認股買到 | IB 先存 | 留現金 | 實際匯 IB |
25	| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
26	| 150 萬 | 12.5 萬 | 9.5 萬 | 1.9 萬 | 1.9 萬 | 0.3 萬 | 2.2 萬 | 3.8 萬 | 1.9 萬 | 每季匯 11 萬 |
27	| 200 萬 | 16.7 萬 | 13.7 萬 | 2.7 萬 | 2.7 萬 | 0.5 萬 | 3.2 萬 | 5.5 萬 | 2.7 萬 | 每季匯 16 萬 |
28	| 250 萬 | 20.8 萬 | 17.8 萬 | 3.6 萬 | 3.6 萬 | 0.6 萬 | 4.2 萬 | 7.1 萬 | 3.6 萬 | 每季匯 21 萬 |
29	| 300 萬 | 25 萬 | 22 萬 | 4.4 萬 | 4.4 萬 | 0.8 萬 | 5.2 萬 | 8.8 萬 | 4.4 萬 | 每季匯 26 萬 |
30	
31	## 怎麼用
32	
33	- 60 萬先不動。
34	
35	- 每個月：0050 20%、台積自提 20%、IB 40%、現金 20%。
36	
37	- 公司補助是額外的，不從存款扣。認股買到 = 自提 + 補助。
38	
39	- IB 先存台幣，滿 10 萬再一次匯。匯進去就買美股，不要放活存。
40	
41	- 表上的台積自提都低於月薪 20% 上限。想多拿補助，可以把 0050 的一部分改去認股，但不要超過上限。
42	
43	## 分紅進帳的那個月
44	
45	這筆錢另外切，不要跟每月薪水混在一起。一樣 40% 美股、40% 台股、20% 現金。
46	
47	認股吃不到分紅。上限是月薪的 20%，不是分紅的 20%。所以分紅的台股部分全部買 0050，認股維持原來的每月扣款。
48	
49	| 這筆分紅 | 0050 | 台積認股 | IB | 留現金 | 匯不匯 |
50	| --- | --- | --- | --- | --- | --- |
51	| 10 萬 | 4 萬 | 0 | 4 萬 | 2 萬 | 併進存款，沒滿 10 萬不匯 |
52	| 20 萬 | 8 萬 | 0 | 8 萬 | 4 萬 | 併進存款，沒滿 10 萬不匯 |
53	| 30 萬 | 12 萬 | 0 | 12 萬 | 6 萬 | 當月匯 12 萬 |
54	| 50 萬 | 20 萬 | 0 | 20 萬 | 10 萬 | 當月匯 20 萬 |
55	| 80 萬 | 32 萬 | 0 | 32 萬 | 16 萬 | 當月匯 32 萬 |
56	| 100 萬 | 40 萬 | 0 | 40 萬 | 20 萬 | 當月匯 40 萬 |
57	
58	12 月入職，前幾個月通常還沒有季分紅。年終兩個月多半要做滿一個年度。實際金額跟入帳月份以薪資單為準。
59	
60	如果還想多拿認股補助，不要把分紅丟進認股。把每個月的自提拉高到月薪 20% 就好。月薪 6 萬的上限是 1.2 萬，現在表上只扣 0.6 萬。
