---
title: Heptabase knowledge graph snapshot and active learning notes
source_url: heptabase://local-knowledge-graph
captured_at: 2026-12-13
scope: Full card and whiteboard topology plus note text that is new or materially changed since the 2026-11-29 snapshot. Notes already captured there are listed, not copied.
prior_snapshot: raw/2026-11-29-heptabase-knowledge-graph.md
---

# Graph topology

Captured 2026-12-13 from the local Heptabase CLI (1.119.3). Read-only. Compared with [[2026-11-29-heptabase-knowledge-graph]]. Note text already in that snapshot is not copied again.

## Counts

- Cards in the library: 894 (note 451, journal 295, pdf 57, video 51, highlight 40). Prior snapshot: 857 (406 notes, 296 journals, 64 PDFs, 51 videos, 40 highlights).
- Whiteboards: 17. Prior snapshot: 18.
- Tags: one tag, `orphan` (`f7997b95-ff69-45df-b97f-45770bdcff28`), now with 1 card. Prior snapshot: 0. Organization, not a new claim. The tagged card was not read.
- Objects edited on or after 2026-11-29: 54 (51 notes, 3 journals). Journals were not read. No PDF or video was edited in this window.

## Whiteboard hierarchy

Parent boards with no cards of their own are still folders. Counts are live card instances.

- Courses (0 cards, last edited 2026-11-05)
  - Database and Distributed System (4 notes, last edited 2026-11-05). Same count as 2026-11-29.
    - Course Material (67 cards, last edited 2026-08-29). Same instance count. Eight new storage notes sit on this board. The board's own last-edited time did not move.
  - AI Researcher (`f53677db-357e-4ea0-93de-a9cd29c54b37`, 2 notes, last edited 2026-11-23). Same as 2026-11-29.
    - Learn AI Material (47 cards: 39 PDFs, 8 videos). Same count. No card edited on or after 2026-11-29.
- DevOp (0 cards, last edited 2026-11-04)
  - DevOp Intro (67 notes)
  - DevOp All (201 notes)
  - AWS Infrastructure with Terraform (38 notes)
  - Helm and Helmfile (26 notes)
  - Computer Network Foundation (71 notes)
- Backend Engineer (22 notes, last edited 2026-09-26)
  - go-backend (40 cards: 38 notes, 2 PDFs). Same count. No card edited on or after 2026-11-29.
- Life (29 notes, last edited 2025-06-25). Prior snapshot counted 31. Two note instances left this board. Those cards were not in the edited-since-2026-11-29 set, so their text was not re-read.
- Brief Intro About China & Taiwan (`15cffa89-edc5-4195-959d-0df76e47a7fa`, 48 notes, last edited 2026-11-26). Same count as 2026-11-29. No card edited on or after 2026-11-29.
- web frontend (browser domain) (`8522988e-4651-45bc-a990-4260037e888a`, created 2025-11-13, last edited 2026-12-07, 41 notes). The board already existed. The 2026-11-29 snapshot called it Browser Histroy and counted 20 notes, last edited 2025-11-13. It was renamed and filled. Treat the old name as the same board id, not as a deleted board.
- Build Professional Frontend Taste (`f4633b21-4937-47d8-9a13-36e7ecd3876c`, created 2026-12-08, 1 note). New parent board. Its only card is a pointer to the web frontend board.

## What left the whiteboard list

- Work (2 notes in the 2026-11-29 snapshot) is no longer in `whiteboard list`. Its cards were not in the edited-since-2026-11-29 set. Text was not re-read. Do not treat the missing board as a studied retraction.
- AI 開發工作流程研究 (pstack vs Grill Me) is no longer in the list. The prior snapshot already said all five instances were trashed and unread. Still not a studied claim.

## What changed since 2026-11-29

### New durable learning

1. **Storage interfaces, on Course Material.** Eight notes created 2026-12-10. They are a design-review map for a platform engineer, not a vendor bake-off. The one idea: an application talks to an interface, not to a disk. Block, file, and object are three APIs over the same drives.
2. **Browser frontend course, filled.** About 40 notes created 2026-12-07 on the renamed web frontend board, plus a 2026-12-08 parent pointer and a Course Roadmap tutor card. The course starts after HTTP response bytes arrive. It assumes Computer Network Foundation. Nine columns, left to right: HTML contract, bytes to DOM, CSS used values, style/layout/paint/composite, one frame of input, why it is slow, frameworks on the machine, Svelte and SvelteKit, workflow.

### Deeper understanding

- Course Material gained a storage layer under the existing data-systems track. This does not replace the DDIA chapter 1 notes. It names the interfaces those notes called "storage tools."
- The frontend board is not a restatement of the Cometline UI pages. Those pages are product notes. This board is the browser pipeline.

### Reorganization

- Browser Histroy was renamed to web frontend (browser domain) and grew from 20 notes to 41.
- Life dropped from 31 note instances to 29. No edited note text.
- `orphan` went from 0 cards to 1. The tagged card was not read.

### No material wiki change

- Three journals were edited (2026-11-29, 2026-11-30, 2026-12-06). Not read.
- Course Roadmap (`deb259e0-620e-4fc3-a41e-97886358d4bf`, created 2026-12-08) is a tutor summary of the same 41-card board. It is unplaced. It does not add a mechanism the board cards do not already state. Its text is not copied below.
- The parent-board pointer card only mentions the web frontend whiteboard.

### Not read

Journals, PDFs, videos, and highlights were not read. Notes whose text is already in the 2026-11-29 snapshot were not copied again.

## Changed notes

Line-number prefixes from `object read` are stripped. Each note is new since 2026-11-29, so the body is included.

### Storage notes (Course Material, created 2026-12-10)


#### `bc1a10cb-4a3a-4451-8879-5ae2447f2606`

# Storage is three interfaces over the same disks, not three kinds of hardware

This map is for a platform and DevOps engineer who already knows Linux, Kubernetes, and basic networking. The goal is not to become a storage vendor. The goal is to join a design review and ask the questions that change the decision.

Your company already uses file and block storage, and it keeps a Ceph cluster for backup. That cluster is in maintenance mode. A new proposal is not "more Ceph" or "buy NetApp" until you can name the interface, the failure domain, and the access pattern.

## The one idea

An application does not talk to a disk. It talks to an interface. The same physical drives can sit under a block volume, a file share, or an object bucket. The interface decides the API, the consistency story, and who is allowed to write at the same time.

```text
application
    |  block API | file API | object API
    v
storage service (array, Ceph, cloud)
    |
drives + network + protection (RAID or erasure code)
```

## What to learn, in order

1. Block, file, and object: what the client sees.

2. How Kubernetes mounts those interfaces: `ReadWriteOnce`, `ReadWriteMany`, and S3.

3. Block storage itself: a volume is an address space, not a folder.

4. Data protection: RAID 0, 1, 5, 6, 10, then erasure coding.

5. Ceph: one object cluster, three client faces.

6. NetApp, VAST, and software-defined storage: appliance versus software.

7. NVMe and NAND: SLC, TLC, QLC, and why endurance is a capacity number.

## How to use this board

Read the cards from top to bottom. Each card has the mechanism, one example, and the source. Do not start with a vendor brochure. The vendor cards come after the interfaces, because a brochure only makes sense after you know which interface you need.

## Check

- Can you name the interface a database, a home directory, and a backup archive should use, and say why?

- If someone says "we already have Ceph", what three questions do you still need to ask?

#### `18f8264c-5d22-40d3-9f15-62d5309ddeb3`

# Block, file, and object are three APIs, and the API decides who can share the data

A disk stores bytes. A storage service presents those bytes through one of three APIs. Pick the API from the access pattern, not from the vendor logo.

## Block: the client owns the layout

A block volume is a numbered list of fixed-size blocks. The client, usually a filesystem or a database, decides what the bytes mean. The storage system does not know that byte 4096 is a directory entry.

Typical protocols are iSCSI, Fibre Channel, and NVMe-oF. A cloud disk and a Ceph RBD image are the same idea: the guest sees a disk.

Use block when one writer needs low latency and its own filesystem or database format. A database, a virtual machine disk, and a single Kubernetes pod volume are the usual cases.

Do not share one writable block volume between two hosts unless a cluster filesystem is designed for that. Two ext4 mounts on the same disk will corrupt it. The storage system will not stop them.

## File: the server owns the namespace

A file share has directories, file names, permissions, and locks. NFS and SMB are the common protocols. Many clients can open the same path. The server decides who wins a lock and what "the latest write" means.

Use file when people or programs already think in paths: home directories, a build cache, a shared model store, or an application that calls `open`.

The cost is the metadata server. Creating millions of tiny files is often slower than writing the same bytes as objects, because every create is a metadata operation.

## Object: a key, bytes, and metadata

An object is a key, a blob of bytes, and a set of metadata. There is no directory tree that the storage system has to lock. Clients use HTTP, usually an S3-compatible API. Amazon S3 is the interface that most tools copy. Ceph RGW speaks that API on top of RADOS.

Use object for backups, logs, images, model weights, and data that is written once and read by many jobs. It scales by adding servers, not by growing one filesystem.

Do not use object as a drop-in POSIX disk. A rename, a partial overwrite, and a file lock are not the native operations. Tools can fake them. That fake layer is where surprises live.

## Comparison

|   | Block | File | Object |
| --- | --- | --- | --- |
| What the client sees | A disk | Paths and locks | A key and a blob |
| Who structures the data | The client | The file server | The application |
| Typical share mode | One writer | Many readers and writers | Many clients, HTTP |
| Usual protocols | iSCSI, FC, NVMe-oF, RBD | NFS, SMB, CephFS | S3, Swift |
| Strong fit | Database, VM disk | Shared files, home dirs | Backup, logs, large blobs |
| Weak fit | Many uncoordinated writers | Billions of tiny files | POSIX apps that need locks |

## A wrong idea to drop

"Object is newer, so it replaces file and block." It does not. A database still wants a block device or a local filesystem. A shared home directory still wants a file protocol. Object wins when the application can live with a key and a whole-object write.

## Sources

- Ceph clients: RBD, CephFS, and RGW are three interfaces on one cluster. https://docs.ceph.com/en/latest/architecture/ceph-clients/

- NVM Express defines how host software talks to non-volatile memory, including NVMe over Fabrics. https://nvmexpress.org/specifications/

- SNIA, File vs. Block vs. Object Storage (2018): https://www.snia.org/educational-library/file-vs-block-vs-object-storage-2018

- SNIA, Storage Basics (Emerald training): https://www.snia.org/sites/default/files/Emerald%20Training%20-%20Storage%20Basics.pdf

## Check

- Why can two pods corrupt one ext4 volume even when the storage array is healthy?

- A backup tool can write to NFS or to S3. Which metadata problem goes away with S3, and which POSIX feature do you lose?

#### `8af22941-c5e0-4f57-924c-278a40052b5f`

# In Kubernetes, ReadWriteOnce limits nodes, not pods, and S3 is not a volume mode

Kubernetes does not invent a fourth storage family. A PersistentVolume is a request for an existing interface: usually a block or file volume. Object storage stays outside that API.

## The two objects

A PersistentVolume (PV) is storage in the cluster. An administrator creates it, or a StorageClass creates it when a claim arrives. A PersistentVolumeClaim (PVC) is a user's request for size and access mode. A Pod binds to the claim. The claim is not the disk.

This split matters in a review. "We need 1 TiB" is not a design. You still need the access mode, the StorageClass, and what happens when the node dies.

## Access modes

The official names are:

| Mode | What it allows | What people confuse it with |
| --- | --- | --- |
| `ReadWriteOnce` (RWO) | Read-write mount by a single **node** | "Only one pod" |
| `ReadOnlyMany` (ROX) | Read-only mount by many nodes | A way to share writes |
| `ReadWriteMany` (RWX) | Read-write mount by many nodes | Proof that the filesystem is safe |
| `ReadWriteOncePod` (RWOP) | Read-write mount by a single **pod** | The same thing as RWO |

`ReadWriteOnce` is the correction to the phrase "read-write only". The limit is the node. Two pods on that same node can still mount the volume. If those pods both write and the filesystem is ext4, they can corrupt it. The access mode does not add cluster locking.

`ReadWriteOncePod` is the stricter mode. The scheduler and the mount path allow only one pod. Use it when the application cannot tolerate a second writer, including a second pod on the same node.

`ReadWriteMany` needs a filesystem that already supports many writers, such as NFS or CephFS. Asking for RWX on an iSCSI LUN does not create that filesystem. The volume either fails to mount on the second node, or it mounts and the data is unsafe. Check the CSI driver, not the YAML word.

## Where each family lands

```text
Pod
  |-- PVC accessMode
  |     RWO / RWOP  -> block (iSCSI, RBD, cloud disk)
  |     RWX / ROX   -> file (NFS, CephFS) or a CSI that implements it
  |
  +-- app code
        S3 API      -> object (RGW, AWS S3). Not a PV access mode.
```

There is no access mode called S3. A pod that needs an object bucket uses the HTTP API, a secret for credentials, and usually a bucket name in config. The CSI object-storage work exists, but the normal path is still application code, not a mount.

A mount helper such as s3fs can make a bucket look like a directory. Treat that as a compatibility tool. It hides latency, missing locks, and whole-object writes. Do not put a database on it.

## What to ask in a design review

- Is the volume RWO because the app has one writer, or because the driver cannot do RWX?

- If the pod is rescheduled to another node, can the volume attach there, and how long does that take?

- For RWX, which filesystem serializes writes, and what is the metadata path?

- For backups and artifacts, why is this a PVC instead of an object bucket?

## Sources

- Kubernetes, Persistent Volumes. The PV and PVC model, and the four access modes: https://kubernetes.io/docs/concepts/storage/persistent-volumes/

- Kubernetes blog, ReadWriteOncePod. Why RWO is per node, and why a single-pod mode was added: https://kubernetes.io/blog/2021/09/13/read-write-once-pod-access-mode-alpha/

- Kubernetes API, PersistentVolume v1: https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/persistent-volume-v1/

## Check

- Two pods on one node both mount an RWO ext4 volume and write. Is that allowed by Kubernetes? Is it safe?

- A team asks for RWX so three app replicas can share uploads. What must the storage system provide that a normal cloud disk does not?

#### `1d4b0729-2b40-4af6-9a27-90a5bc518298`

# A block volume is an address space of sectors, and the filesystem is a client choice

Block storage is the layer under most databases and virtual machine disks. If you only remember "it is a disk", you will miss the questions that matter in a review: sector size, who formats it, and what happens on a partial write.

## What the client receives

The storage system exports a logical block address space. Address 0 is the first sector. Address 1 is the next. A sector is often 512 bytes or 4096 bytes. The client reads and writes ranges of those sectors. It does not send a file name.

Something above the block layer puts structure on those sectors:

- a filesystem such as ext4 or XFS, then files

- a database storage engine that uses the raw device

- a volume manager such as LVM, which splits one address space into several

The array, or Ceph RBD, does not know which choice you made. A snapshot of the volume is a snapshot of sectors, not of files. That is why a crash-consistent snapshot can capture a torn filesystem unless the application flushed its writes first.

## Thin versus thick

A thick volume reserves the full size on day one. A thin volume reports a large size but allocates physical space as writes arrive. Thin provisioning is useful. It is also how a storage pool fills up while every guest still thinks it has free space.

In a review, ask what happens when the thin pool is full. Some systems pause writes. Some return errors. A paused database looks like a network incident until someone checks the pool.

## How the bytes travel

On a SAN, the host sends SCSI commands over Fibre Channel or iSCSI. NVMe-oF sends NVMe commands over a network. Inside one server, the same idea is a local NVMe namespace or a device-mapper target.

Ceph RBD is a block image striped across many RADOS objects. The guest still sees one disk. The cluster sees many objects, each placed by CRUSH. Striping is why one RBD image can be faster than one disk, and why one slow OSD can still show up in the guest's latency.

## What block is bad at

Block has no shared namespace. If two hosts need the same files, you add a file protocol or a cluster filesystem. Block also has no per-file metadata. Backup tools that want "changed files since yesterday" either track that themselves or sit on a filesystem snapshot, not on the raw device.

## A small map

```text
database or filesystem
        |
   block address space     <-- this is the volume
        |
   iSCSI / FC / NVMe-oF / RBD
        |
   protection: RAID or erasure code
        |
   drives
```

## Sources

- Ceph Block Device: a thin, snapshotable image striped across the cluster. https://docs.ceph.com/en/latest/architecture/ceph-clients/

- NVM Express specifications, including NVMe over Fabrics transports: https://nvmexpress.org/specifications/

- SNIA Storage Basics: https://www.snia.org/sites/default/files/Emerald%20Training%20-%20Storage%20Basics.pdf

## Check

- A snapshot is taken while PostgreSQL is writing. Why can the restored filesystem need journal replay even though the array says the snapshot succeeded?

- Thin provisioning saved money last year. What new failure mode did it add?

#### `b770a63c-8c5e-495c-8453-ad0a75e335b1`

# RAID protects a shelf of disks; erasure coding protects a cluster, and both trade space for rebuild time

Data protection here means "a disk dies and the data is still readable". Backup is a different problem. RAID and erasure coding do not replace a backup, because they do not save you from a bad delete.

## RAID, from the Linux md driver

Linux `md` is the kernel software RAID driver. Its manual is a clean primary source for the levels you were asked to learn.

| Level | Layout | Survives | Cost | Use |
| --- | --- | --- | --- | --- |
| RAID 0 | Stripe, no parity | Nothing | Full speed, full capacity | Scratch only |
| RAID 1 | Mirror | All but one copy | 50% capacity for two disks | Small, important volumes |
| RAID 5 | Stripe plus one distributed parity | One disk | One disk of capacity | Avoid for large modern disks |
| RAID 6 | Stripe plus two parity blocks | Two disks | Two disks of capacity | The usual parity RAID |
| RAID 10 | Stripe of mirrors | Depends on which disks die | About 50% capacity | Databases that need rebuild speed |

RAID 5 and RAID 6 spread parity so one disk is not the parity bottleneck. RAID 5 can rebuild after one failure. During that rebuild every remaining disk is read. A second failure, or an unreadable sector found during the rebuild, loses the stripe. Large disks make that window long. That is why RAID 6 exists: it keeps a second parity block.

RAID 10 fails only if both disks in one mirror pair fail. A rebuild copies one mirror to a spare. It does not recompute parity across the whole stripe. That is why databases often prefer RAID 10 even though it costs more capacity than RAID 6.

The 1988 Patterson, Gibson, and Katz paper is the origin of the RAID idea. It used "inexpensive" disks. The industry later said "independent". The mechanism is the same: stripe data, add redundancy, and survive a disk failure that a single large disk would not.

## Erasure coding

Erasure coding splits an object into K data chunks and M coding chunks. Any K of the K+M chunks can rebuild the object. Lose up to M chunks and the data is still there.

Ceph's default profile is `k=2, m=2`. Two data chunks and two coding chunks. It stores 1 TB of user data in about 2 TB, and it can lose two OSDs. A three-copy replica pool stores the same 1 TB in 3 TB and can also lose two copies. The erasure-coded pool uses less space. The cost moves to CPU, network, and recovery IO, because a read of a missing chunk must fetch other chunks and decode them.

Ceph also says the simplest pool, `k=2, m=1`, is like RAID 5 and needs three hosts. Do not put that profile across one host. If the failure domain is the host, K+M chunks must land on K+M hosts, or one host failure removes more chunks than M.

```text
user object
   |  split
   +-- D1 D2 D3     data chunks (K = 3)
   +-- C1 C2        coding chunks (M = 2)
   |
   any 3 of these 5 chunks rebuild the object
```

RAID is the same math inside one array, usually with small K and M, and with disks that share a controller. Erasure coding is how a distributed system applies that math across servers. A vendor who says "we use erasure coding, so we do not need RAID" may still use RAID inside a node. Ask which failure they mean: a drive, a node, or a rack.

## What neither one does

A parity rebuild does not notice that someone ran `rm -rf` on the share. It also does not notice silent corruption unless the system scrubs and has a checksum. Ceph scrubbing and a filesystem checksum are part of protection. RAID level alone is not.

## Sources

- Linux `md(4)`: RAID 0, 1, 4, 5, 6, and 10, and how many disks each level survives. https://man7.org/linux/man-pages/man4/md.4.html

- Patterson, Gibson, Katz, *A Case for Redundant Arrays of Inexpensive Disks (RAID)*, 1988. https://www2.eecs.berkeley.edu/Pubs/TechRpts/1987/CSD-87-391.pdf

- Ceph erasure coding operations: replication versus K data chunks and M coding chunks. https://docs.ceph.com/en/latest/rados/operations/erasure-code/

- Ceph architecture, how an object is split into chunks: https://docs.ceph.com/en/latest/architecture/erasure-coding/

- SNIA, *The Pros and Cons of Erasure Coding & Replication vs. RAID*: https://www.snia.org/sites/default/files/SDC15\_presentations/datacenter\_infra/Shenoy\_The\_Pros\_and\_Cons\_of\_Erasure\_v3-rev.pdf

## Check

- RAID 6 and a Ceph `k=4, m=2` pool can both lose two failures. What is different about the failure domain and the rebuild?

- Why is RAID 5 a weak default for 20 TB disks even though the math still survives one failure?

#### `288a269b-ea4f-45a5-8d4e-60667a0d083b`

# Ceph is one RADOS cluster with three client faces: RBD, CephFS, and RGW

If someone says "we have Ceph", ask which interface and which protection profile. The backup cluster you already run is probably one pool and one gateway. It does not prove that the same cluster should serve databases.

## The bottom layer

RADOS is the object store under every Ceph service. Data lives in pools. A pool is either replicated or erasure-coded. CRUSH places each object on OSDs without a central lookup for every write. Monitors keep the cluster map and a quorum. OSDs store the objects and talk to each other for peering, recovery, and heartbeats.

That last sentence is a sizing rule. Recovery is not free. A node that is "only for backup" still needs CPU, RAM, and network for backfill when a disk dies. Ceph's architecture page says this directly.

## The three faces

| Face | What the client sees | Extra daemon | Fits |
| --- | --- | --- | --- |
| RBD | A thin block image, snapshots, clones | none beyond OSDs | VM disks, a single-writer volume |
| RGW | S3 or Swift over HTTP | `radosgw` | Backup, archives, app buckets |
| CephFS | A POSIX filesystem, `mount` or FUSE | MDS | Shared files, home directories |

RGW objects are not 1:1 with RADOS objects. One S3 object can map to several RADOS objects. Do not mix the two uses of the word "object" in a design review.

CephFS needs Metadata Servers. The data still lives in RADOS. The MDS is why a filesystem can have directories and why a metadata-heavy workload can be slow even when the disks are idle.

RBD stripes one image across many RADOS objects. The guest sees one disk. Performance comes from that stripe, not from one magic drive.

## Kubernetes

Ceph CSI can turn RBD into an RWO volume and CephFS into an RWX volume. RGW stays an S3 endpoint. A pod that wants a bucket should call the API. Do not assume the CSI driver makes all three faces look like folders.

## What "maintenance mode" should mean

A backup cluster that is only maintained is still a production dependency on restore day. Before a new project lands on it, check:

- release age and whether upgrades are still possible

- pool type: replica 3, or an erasure profile, and the failure domain

- free space during recovery, not only free space today

- whether RBD or CephFS was ever enabled, or only RGW

- network for recovery, separate from client traffic or shared with it

A new file or block service on that cluster is a new product. It needs capacity for recovery, not only for the backup window.

## Sources

- Ceph architecture index: RADOS, CRUSH, pools, erasure coding, clients. https://docs.ceph.com/en/latest/architecture/

- Ceph clients: RBD, RGW, and CephFS. https://docs.ceph.com/en/latest/architecture/ceph-clients/

- Erasure-coded pools versus replicated pools. https://docs.ceph.com/en/latest/rados/operations/erasure-code/

- Ceph CSI is listed beside the other services in the same docs tree: https://docs.ceph.com/en/latest/ceph-csi/

## Check

- Your backup cluster uses RGW. A team wants shared PVC storage for uploads. Which extra service appears, and why is RGW not enough?

- CRUSH can place two replicas on the same host if the map is wrong. Why does "we use replication" not answer the failure-domain question?

#### `6a66de94-136d-4052-9f63-a973b66cd054`

# NetApp and VAST sell a storage system; SDS is a packaging choice, not a protocol

A design review often starts with product names. Translate each name into an interface, a protection method, and who operates the failure. Software-defined storage is not a third family next to block, file, and object.

## Software-defined storage

SDS means the storage features run as software on hardware you can replace, instead of being locked inside one appliance. Ceph is the example you already have. The software decides placement, protection, and the client API. The servers are replaceable.

SDS does not mean "no hardware limits". You still buy drives, NICs, and support. It also does not mean the software is automatically cheaper. The cost moves from the array quote to design, upgrades, and the people who keep CRUSH maps and recovery windows healthy.

SNIA's software-defined storage paper is the industry definition to read before a vendor redefines the term in a slide.

|   | Appliance or array | SDS, such as Ceph |
| --- | --- | --- |
| Who integrates disks, software, and support | The vendor | You, or a vendor who packages Ceph |
| How you scale | Add shelves or controllers the vendor supports | Add servers that match the software's rules |
| Failure you operate | Disk and controller, often with vendor procedures | Disk, node, network, and software version |
| Lock-in | High, features are in the box | Lower on hardware, still real on the software |

## NetApp

ONTAP is NetApp's data management software. It presents NAS, SAN, and S3 from the same product family. The file side is the historical center: WAFL is the Write Anywhere File Layout, the filesystem behind NetApp snapshots and RAID organization.

In a review, NetApp is the appliance end of file storage. You are buying a namespace, snapshots, replication, and a support contract. You are not buying "better POSIX" in the abstract. Ask which protocol the application will use, how snapshots become backups, and what the controller does during a disk rebuild.

Primary sources:

- ONTAP documentation: https://docs.netapp.com/us-en/ontap/

- ONTAP technical reports, including FlexGroup and NFS: https://docs.netapp.com/us-en/ontap-technical-reports/

- Hitz, Lau, Malcolm, *File System Design for an NFS File Server Appliance*, which introduces WAFL: https://pages.cs.wisc.edu/\~remzi/Classes/736/Fall2007/Papers/hitz-usenix94.pdf

## VAST Data

VAST sells a scale-out platform aimed at large file and object workloads, including AI data. Its architecture name is DASE: Disaggregated Shared-Everything. Storage media is separated from the CPUs that serve clients, and every server can see the shared metadata and data. That is the vendor's answer to the old controller pair, where one controller owns the disks.

VAST also advertises similarity reduction. Treat that as a data-reduction claim, like dedupe and compression, until you read the field report and ask which dataset it was measured on. Reduction ratios from a slide are not a sizing input.

Primary sources:

- VAST, What is DASE: https://www.vastdata.com/glossary/disaggregated-shared-everything-architecture-dase

- VAST, Similarity Reduction, report from the field: https://www.vastdata.com/blog/similarity-reduction-report-from-the-field

- VAST platform white paper (vendor PDF, gated mirrors exist; prefer the copy VAST sends): https://www.vastdata.com/whitepaper

## How to compare them without a bake-off myth

Write one row per proposal before anyone talks about price.

| Question | Why it changes the choice |
| --- | --- |
| Block, file, object, or more than one? | The application API is the constraint |
| One writer or many? | Decides RWO versus a shared filesystem |
| Drive, node, or rack failure? | Decides RAID, replicas, or erasure coding |
| Who runs the upgrade and the rebuild? | Appliance support versus your team |
| What is the restore path? | A backup feature is not a backup until you time a restore |

Ceph, NetApp, and VAST can all present file or object. That overlap is why the product name is a bad starting point. Start from the access pattern and the failure you must survive.

## Check

- A slide says "SDS is cheaper than NetApp". Which costs did the slide leave out?

- VAST DASE separates media from the CPUs that serve it. What older array design is that arguing against?

#### `d5676e49-4cf5-4a46-8ac5-5ad95b27656c`

# NVMe is the protocol; SLC, TLC, and QLC are how many bits share one NAND cell

People say "NVMe SSD" as if it were one performance class. It is not. NVMe is how the host talks to the drive. SLC, TLC, and QLC describe the flash inside the drive. A QLC drive behind NVMe can still be the wrong drive for a database log.

## NVMe

NVM Express defines how host software communicates with non-volatile memory. The common transport is PCIe. The same command set also runs over RDMA and TCP. That second form is NVMe-oF: NVMe over Fabrics. It is a block protocol across a network, not a new kind of flash.

NVMe replaced the old SATA and SAS command path for many SSDs because those paths were built for spinning disks and a single deep queue. NVMe allows many queues, which matches a multi-core host. The drive can still be slow if the NAND behind the controller is slow.

## Bits per cell

A NAND cell stores charge. The number of charge levels decides how many bits fit in the cell.

| Name | Bits per cell | Charge levels | What you trade |
| --- | --- | --- | --- |
| SLC | 1 | 2 | Highest endurance, highest cost per TB |
| MLC | 2 | 4 | The older middle ground. Still used as a name for 2-bit flash |
| TLC | 3 | 8 | The common data-center and client mix |
| QLC | 4 | 16 | More TB per wafer, fewer program/erase cycles |

More levels mean the controller must measure charge more carefully. Writes take longer. Cells wear out after fewer program/erase cycles. This is why a QLC drive advertises a lower drive writes per day (DWPD) number than an SLC or TLC drive of the same size.

There is no separate law that says "QLC is cold storage only". There is a budget. If the workload writes a small fraction of the drive per day and reads a lot, QLC can be the right capacity tier. If the workload rewrites a log all day, the endurance number fails before the capacity number does.

## Why a cheap SSD looks fast in a demo

Many QLC and TLC drives keep a small SLC cache. Incoming writes land in that cache quickly, and the drive folds them into denser cells later. A short benchmark hits the cache. A long write fills it, and latency jumps. Ask for the sustained write number, not the burst number.

Endurance on a datasheet is usually TBW (terabytes written) or DWPD over the warranty window. Those numbers assume a write pattern. A workload full of small random writes wears the drive faster than the large sequential writes used in some tests.

## Where this sits in the stack

```text
application
   |
filesystem or database
   |
block protocol: local NVMe, or NVMe-oF / iSCSI / RBD
   |
SSD controller  (SLC cache, wear leveling, spare cells)
   |
NAND cells: SLC / TLC / QLC
```

RAID and erasure coding sit beside this, not inside the cell. They protect you when a drive fails. They do not make a QLC cell accept more writes.

## Sources

- NVM Express specifications: base spec, command sets, PCIe, RDMA, and TCP transports. https://nvmexpress.org/specifications/

- SNIA, *What is an SSD?*: https://www.snia.org/education/what-is-ssd

- SNIA, *Endurance of NVMe, SAS, and SATA SSDs*: https://www.snia.org/sites/default/files/SSSI/NVMe\_SAS\_SATA\_Endurance\_White\_Paper.pdf

- SNIA, *NVMe SSD Classification* (2023): https://www.snia.org/sites/default/files/SSSI/SNIA-NVMe-SSD-Classification-White-Paper-2023.pdf

- Micron, *TN-29-19: NAND Flash 101*: https://user.eng.umd.edu/\~blj/CS-590.26/micron-tn2919.pdf

- Solidigm, QLC NAND for the data center (vendor paper, read it against the endurance table, not as a neutral source): https://www.solidigm.com/content/dam/solidigm/en/site/products/technology/qlc-nand-technology-is-ready/documents/qlc-nand-ready-for-data-center-white-paper.pdf

## Check

- A benchmark shows 3 GB/s writes for 30 seconds on a QLC NVMe drive. Why is that not the number you size a log volume with?

- NVMe-oF and "QLC" answer two different questions. Which question does each one answer?

### Frontend course notes (web frontend board, 2026-12-07, plus two 2026-12-08 cards)

Course Roadmap is a tutor restatement of the board. Its full text is not copied. The pointer card only names the whiteboard.

#### `deb259e0-620e-4fc3-a41e-97886358d4bf`

(Tutor summary of the same board. Not copied. See the change list.)

#### `d4740435-930f-4301-8385-b5ace5fc2d12`

<hepta-mention type="whiteboard" id="8522988e-4651-45bc-a990-4260037e888a">web frontend (browser domain)</hepta-mention>

#### `d84489d3-d09b-43ea-a635-279eb8e1bb6e`

# Start here

A page is not a picture the server sends. The browser receives bytes, builds trees, decides sizes, then asks the GPU to draw tiles. A framework sits on top of that machine. It does not replace it.

**What this board is for.** After you read it, you should be able to explain how HTML becomes pixels, why a change is slow, and where a framework is lying to you about that cost. You should also be able to open a real page and say which stage is the problem.

**Who it assumes.** You already know TCP, HTTP, and TLS from Computer Network Foundation. This board starts after the response bytes arrive. It does not reteach the network.

**Read left to right.** Each column is one stage of the same page. The rightmost column is the judgment you use when you write UI.

1. **HTML is a contract.** What a tag means, and which native element already has the behavior.

2. **Bytes become a DOM.** Parsing, scripts, and why the parser stops.

3. **CSS becomes used values.** Cascade, box model, and which layout mode you are in.

4. **Style, layout, paint, composite.** The real pipeline, and what "reflow" means.

5. **One frame of input.** Events, the main thread, and 16 ms.

6. **Why it is slow.** Measurement first, then the usual causes.

7. **Frameworks on the machine.** Virtual DOM, hydration, and when not to use a framework.

8. **Svelte and SvelteKit.** The same pipeline, in the framework you will ship with. Judgment first, then the compiler, then one page you can trace.

9. **Workflow.** Test the contract, measure one interaction, change one stage. Server components and hydration are models, not slogans.

**How to use a card.** Each card states the mechanism, one concrete case, and the limit. Check questions are for you, not homework to report back. Answer them in your own words on the card if you want.

**Out of scope, on purpose.** Visual design systems, CSS framework catalogs, and interview trivia. Accessibility is in the judgment column because it changes the DOM you are allowed to invent, not because it is a separate hobby.

Primary sources for the pipeline claims: the [HTML Living Standard](https://html.spec.whatwg.org/multipage/parsing.html) for parsing, and Chrome's [RenderingNG architecture](https://developer.chrome.com/docs/chromium/renderingng-architecture) for the stages after the DOM exists. Other engines use different names. The stages are the same idea.

#### `709b23f4-f93f-4d38-bf4e-23cbce518a28`

# Embedded, void, and head elements are not layout toys

Some elements exist to pull another resource into the page, or to configure the document. Treating them as ordinary boxes is how you get layout shift, a blank first paint, or a head that does not do what you think.

**Embedded content has an intrinsic size.**

| Element | What arrives later | What you set now |
| --- | --- | --- |
| `img` | The image file, which has a width and a height | `width` and `height`, or `aspect-ratio`, so layout reserves the box. `alt` is the accessible name when the image is content |
| `video` | A media resource, plus optional `poster` | A box size. Controls if you want the native player |
| `iframe` | Another document, with its own origin | A size, and a `title` so the frame has a name. Sandbox if you do not trust it |
| `picture` / `source` | A choice of file | Still an `img` as the fallback, with a size |

An `img` with no `alt` is either decorative and should be `alt=""`, or broken because assistive tech will try to guess. An empty `alt` is a decision. A missing `alt` is not.

**Void elements have no end tag and no children.** `img`, `input`, `br`, `hr`, `meta`, `link` do not wrap content. In HTML they are written `<img alt="">`. Writing `<img></img>` is not how the HTML parser works. The tree builder may do something you did not mean. JSX and Svelte let you write `<img />`. That is a tool convenience. The DOM element still has no children.

**Head elements configure the document. They are not visible boxes.**

| Element | Job |
| --- | --- |
| `meta charset` | Encoding, and it must be early, as the bytes-to-tokens card said |
| `title` | The document name. Bookmarks, tabs, and the accessibility name of the page |
| `link rel="stylesheet"` | A stylesheet. Render-blocking, from the first-paint card |
| `script` | A program. Parser-blocking unless `defer`, `async`, or `module` |
| `meta name="viewport"` | How the layout viewport is sized on a phone. Missing it makes a desktop layout scale down |

`script` in the body is still the script card. The point here is that these tags are part of HTML's contract with the parser and the network, not a place to put content.

```text
img:    reserve the box + decide alt
input:  no children, type decides behavior
link:   discovery of CSS, blocks first paint
title:  the page already has a name before your JS runs
```

**Case.** A hero is `<img src="hero.jpg">` with no dimensions and `alt` omitted. The file arrives late, the layout jumps, and a screen reader announces a filename or nothing useful. Set width, height, and an `alt` that says what the hero communicates, or `alt=""` if it communicates nothing.

**Limit.** You do not pick a tag to win a Lighthouse point. You pick it because the resource, the name, or the parser rule is real. An `aria` attribute on a `div` is a repair. The element that already had the role is the design.

**Check.**

1. Why do width and height on `img` belong to the layout stage, not to decoration?

2. Why is a missing `alt` different from `alt=""`?

#### `e1f2ed74-7fdf-43f7-ad74-3c1ffbf2873a`

# Form and interactive tags already have behavior

These elements are why the forms card can say "it works before JS". The behavior is in the user agent. Your script should enhance it, not replace it.

**The form contract.**

| Element | Built-in behavior | The usual mistake |
| --- | --- | --- |
| `form` | Submits a list of successful controls to `action`, as GET or POST | A `div` and a `fetch` in a click handler |
| `label` | Clicking the label focuses its control | Placeholder text as the only name |
| `input` | A control whose `type` picks the value, the keyboard, and the validation | `type="text"` for every fact |
| `textarea` | Multiline plain text | A `div` with `contenteditable` for a comment box |
| `select` / `option` | A choice from a list, keyboard included | A custom dropdown for five options |
| `button` | A command. Default `type` is `submit` | `<button>` inside a form that accidentally submits |
| `fieldset` / `legend` | Groups controls under one name | Visual boxes with no group |

`button` is the one that bites. In a form, a button with no `type` is `type="submit"`. A "Cancel" or "Add row" button that omits `type="button"` submits the form. That is the spec, not a browser bug. Set the type.

**`input type`**** is a behavior switch.** `email` and `url` get constraint validation. `checkbox` and `radio` have their own successful-control rules. `file` is not a string you can put back into the DOM. `hidden` is not a secret. It is still in the page. Validation on the element is a hint. The server still checks, because the client can be skipped.

**Interactive elements that are not forms.**

| Element | What it does with no script |
| --- | --- |
| `details` / `summary` | Disclosure. `open` shows the rest. Keyboard works |
| `dialog` | A dialog. `showModal()` makes it modal, inerts the rest of the page, and closes on form `method="dialog"` |
| `progress` | An ongoing task, with a value or indeterminate |
| `a href` | Navigation, including middle-click and "open in new tab" |

`dialog` still needs one script call to open, unless you use the newer invoker attributes where they are supported. The focus trap and the top layer are the part you should not rebuild. A `div` with `z-index: 9999` is not a dialog. The stacking card already showed why that `z-index` can lose.

```text
form + named controls + submit button  -> works with JS off
button type="button"                   -> a command that must not submit
details                                -> show/hide without a framework
dialog                                 -> focus and inert, not a styled div
```

**Case.** A delete control is `<button>Delete</button>` inside the edit form, with no `type`. Pressing Enter in the title field activates the first submit button, which may be Delete. Give the rename button `type="submit"`, and the delete button `type="submit"` with `formaction` to the delete action, or put delete in its own form. Do not leave the default to chance.

**Limit.** Native controls are hard to restyle, and a heavily branded select will tempt you into a custom widget. Build the custom one only when the native behavior cannot meet the design, and then you own keyboard, typeahead, and the accessibility tree. For a notes app, you almost never need that.

**Check.**

1. Why can a button with no `type` submit a form you did not mean to submit?

2. What does `details` give you that a class toggle on a `div` does not?

#### `7a2a12df-30dd-4b03-8c36-3cee43709496`

# Document tags name regions and text

These elements describe the document. They do not, by themselves, fetch data or run your app. Their value is that assistive tech, the reader, and the browser's default styles share one meaning. If you use them as decoration, that shared meaning becomes a lie.

| Element | What it represents | Use it when | Do not |
| --- | --- | --- | --- |
| `main` | The dominant content of the document | Once, around the page's subject | Wrap a footer or a sidebar in it |
| `nav` | A section of navigation links | The primary way around the site | Wrap one unrelated link |
| `search` | A region that contains search controls | The search form's landmark | A results list |
| `article` | A composition that could stand alone | A post, a comment | Every card in an admin table |
| `section` | A thematic grouping, usually with a heading | A real chapter of the page | A styling hook |
| `h1`–`h6` | Ranked headings in the outline | The heading of that region | A big number that is not a heading |
| `p` | A paragraph | Prose | A toolbar |
| `ul` / `ol` / `li` | A list, ordered only for `ol` | Real items | A row of layout columns, unless they are a list |
| `table` | Tabular data | Rows and columns of data | Page layout |
| `a href` | A hyperlink | Navigation to a URL | A button that mutates data |
| `button` | A command | An action on this page | Navigation. Use a link |
| `strong`, `em`, `code` | Importance, stress, code | That meaning | Visual bold. Use CSS |

**One ****`h1`****, then a real outline.** Do not skip from `h1` to `h4` because the design wants a smaller size. Size is CSS. Rank is the outline. A screen reader user navigating by heading will hear the lie.

**Lists and tables are structures, not skins.** `ul` says "these items are peers". `table` says "this cell is the value of this column for this row". CSS grid can lay out both. It does not announce either. Use the element for the data, then lay it out.

```text
region:  main / nav / search / article
outline: h1, then h2 inside that region
peers:   ul > li
data:    table > thead / tbody > tr > th / td
phrase:  a, strong, code — not span with a class
```

**Case.** A dashboard uses `section` around every widget so the author can write `section { padding: 16px }`. The accessibility tree becomes a pile of unnamed regions. Use `div` for the box. Use `section` only when you also have a heading that says what the region is.

**Limit.** You do not need every obscure element on day one. `address`, `figure`, `blockquote` matter when you have that content. The failure mode is the opposite: using `div` for content that already has an element. When you meet a new tag, read its "represents" sentence in the HTML spec before you style it.

**Check.**

1. Why is a `div` with a big font not an `h2`?

2. When is `section` the wrong element for a padded box?

#### `14bc2399-13c5-416a-aa66-60316194356c`

# HTML is a contract, not a way to draw boxes

An HTML tag is an instruction to the parser and to the browser's built-in behavior. The element it creates has a role in the accessibility tree, a default keyboard behavior, and sometimes a default action such as navigation or form submit. CSS can change how it looks. CSS cannot give a `div` that behavior after the fact. You would be rebuilding the contract in JavaScript, and you would miss the cases you did not remember.

**The spec groups elements by job, not by how they look.**

| Kind | Question it answers | Examples |
| --- | --- | --- |
| Sectioning | What region of the document is this? | `main`, `nav`, `search`, `article` |
| Grouping | What block structure is this? | `p`, `ul`, `table`, `div` |
| Text | What is this phrase? | `a`, `strong`, `code`, `span` |
| Forms | What fact is the user sending? | `form`, `input`, `button`, `label` |
| Interactive | What can the user open or toggle without your script? | `details`, `dialog` |
| Embedded | What external resource is this box? | `img`, `video`, `iframe` |

`div` and `span` are the escape hatches. The spec allows them where you need a box and no existing element has the right meaning. They are not the default. If a more specific element exists, the specific one carries behavior you will otherwise rewrite.

**Elements are not only nodes.** The DOM card said a node is an object. An HTML element is a node plus a behavior table: what it represents, what content it may contain, and what the user agent must do with it. `p` represents a paragraph. Its content model is phrasing content, so a `div` inside a `p` is illegal. The tree-construction card already showed the consequence: the parser closes the `p` before the `div`. The tag you wrote and the element you get are different because the contract was broken.

```text
tag in the file
  -> parser, which may repair illegal nesting
  -> element: meaning + default behavior + DOM node
  -> CSS may restyle it
  -> JS may add behavior the element did not have
the last line is the expensive one. prefer the second.
```

**Case.** A clickable card is a `div` with an `onclick` that assigns `location`. It has no role, no href, no middle-click, and no keyboard path unless you add them. An `<a href>` already has those. Style the link as a card. The contract was the feature.

**Limit.** The built-in behavior is the floor, not the whole UI. A combobox still needs script. The rule is to start from the element that already does the closest job, then add the missing piece. Starting from `div` means the missing piece is the entire platform.

**Check.**

1. Why does CSS on a `div` not replace an `<a href>`?

2. Why can the element in DevTools differ from the tag in the file?

#### `7911aba1-fad7-42ee-8704-529cf0805439`

# Put the workflow on the notes page

The build-one-page card is the product. This card is the evidence you keep with it. Do not start a second app to "practice testing". Add these four checks to the notes page, in this order.

**1. Unit.** The filter function, in Vitest, with no DOM. Empty query returns the list. A query matches a title and rejects the others. One case with mixed case. If this needs a component, the logic is in the wrong file.

**2. Component or page.** One browser test. The Rename control is a button with that name. Submitting an empty title shows an error and keeps the user on the form. Query by role.

**3. End to end, against preview.** Playwright loads the route, sees the title in the HTML, submits a valid rename, reloads, and sees the new title. Run one project with JavaScript disabled and assert the form still renames. That single test protects the progressive-enhancement claim.

**4. One trace, saved as a sentence.** After `vite preview`, record a keystroke and a submit. Write one line: "keystroke is N ms of JS in the filter" or "submit waits on the POST". If you cannot write the line, you did not read the trace.

**Definition of done, added.** The page from the build card, plus these four. A dependency you added to make a test easier is a smell. A mock of `load` in the end-to-end test is a failed test: you skipped the server.

```text
Vitest filter
Playwright: role, error, reload
Playwright: JS off, form still works
preview trace: one sentence
```

**Case.** The end-to-end test intercepts the POST and returns a fake 200. It cannot fail when the action starts returning 500. Hit the real action against a test database, or do not call it an end-to-end test.

**Limit.** Four checks are the floor for this page, not a coverage target. A percentage is not a contract. Add a test when you have a new sentence you are afraid will become false. Delete a test that only fails when you rename a class.

**Check.**

1. Why must the JavaScript-disabled run hit the real action?

2. What does the one-sentence trace replace?

#### `0049960f-1a83-4442-8c75-0888b7e55d29`

# Accessibility is a test, not a coat of paint

The accessibility tree is built from the DOM, not from your CSS. The workflow that only checks pixels will ship a page a screen reader cannot use. SvelteKit already does two things for you. It announces client-side route changes, and it moves focus on navigation. Svelte's compiler warns on some missing attributes. Neither one names your buttons.

**The checks that belong in the loop.**

| Check | How | Failure you are catching |
| --- | --- | --- |
| Name and role | Playwright `getByRole`, or the accessibility tree in DevTools | A `div` that looks like a button |
| Keyboard | Tab and Enter in the same Playwright test | A click handler with no key handler |
| Focus on route change | Kit does this if you use `<a>` | A `goto` that leaves focus on a detached node |
| Contrast and hit size | Look, or an axe run in Playwright | Gray text on a tinted card |
| Form errors | The server error is in the DOM, tied to the field | A toast that disappears and was never announced |

**Do not test the warning away.** A compiler a11y warning is a failed contract. Silencing `a11y-click-events-have-key-events` with a comment is the same as deleting the test. Use a `<button>` or an `<a>`. The platform already has the keyboard behavior.

**Hydration and assistive tech.** Before hydration, a real form and a real link still work. A custom widget does not. That is another reason the forms card exists. A screen reader user on a slow phone should not depend on your walk finishing before they can submit.

**Case.** A test asserts a class `btn` and clicks it with a mouse coordinate. The control is a `div`. Keyboard users cannot reach it. The test is green. `getByRole('button', { name: 'Save' })` fails until you fix the DOM. One query replaces a checklist item.

**Limit.** Automated checks catch missing names, some contrast, and some structure. They do not tell you if the reading order makes sense. Use the page with a keyboard yourself once per feature. That is the manual half. It is short if the DOM is real controls.

**Check.**

1. Why does a green click test miss a keyboard bug?

2. What does a screen reader read before hydration if the control is a real form?

#### `fc19b7a0-0f88-45b7-b3f4-d7c92a8ea223`

# Hydration is a second render with a deadline

Hydration walks HTML the browser has already parsed and attaches listeners and state. Until that walk finishes, the painted page is a document, not an app. Clicks hit the DOM and run default actions only. Your `onclick` does not exist yet. That gap is the cost people feel and then misname as "SSR is slow".

**What you pay.**

| Cost | When it shows up |
| --- | --- |
| Download and parse the client bundle | Before the walk can start |
| Walk the tree and attach listeners | Main thread, after parse, often as a long task |
| Mismatch recovery | Extra DOM writes, flash, lost input |
| Duplicate work | Server already rendered. The client renders again to attach |

Kit's page-options docs state the default directly: render on the server, send HTML, render again in the browser to hydrate, then a router takes later navigations. The second render is not a bug. It is the model. The bug is hydrating a tree that did not need listeners.

**How to shrink it, in order.**

1. Do not hydrate what is not interactive. A document can be `csr = false`. It still navigates with real links. No walk, no bundle.

2. Do not ship a component into the client bundle if only the server needed the code. In Kit that means a server-only module, not a directive. In React that means a Server Component.

3. Keep the interactive island small. A comment box on an article should not pull the article's render into the hydrate walk. Kit does not give you per-component skip today. You get the lever by not making the article a client app.

4. Stream a slow part into a hole you reserved, so the shell hydrates without waiting for the slow data. The hole still has to match.

**Partial hydration means "some subtrees never walk".** Islands architectures do this: most of the page is static HTML, and a few roots call `hydrate` on themselves. Kit's `csr = false` is the coarse version, for a whole route. React Server Components are the fine version, for a subtree, and they also keep that subtree's code off the client. Saying "islands" without saying which one you mean is how teams adopt a library they do not need.

```text
HTML painted
  -> download client JS
  -> walk and attach          <- user clicks here do not run your handlers
  -> interactive
csr = false: stop before the download
RSC / islands: walk only the client subtrees
```

**Case.** An article page hydrates a 200 KB app so a theme toggle works. The article was readable at first paint. The toggle waited on the walk. `csr = false` plus a tiny no-framework toggle, or a route that is static, removes the walk. The theme toggle was not worth a long task on every article.

**Limit.** Less hydration is not always the goal. An editor that is the product should hydrate. The mistake is hydrating the marketing page, the document, and the editor with one root bundle because they share a header.

**Check.**

1. Why can a click do nothing on a page that has already painted?

2. What does `csr = false` remove, and what still works?

#### `1188b3e8-7666-4186-a86b-d4d8c7895ec5`

# Three server UI models, not one buzzword

"Server component" is not a single feature. Three different machines get that name in blog posts. They do not hydrate the same way. If you mix them up, you will copy a React pattern into SvelteKit and get a blank page, or copy a SvelteKit pattern into React and ship a secret to the browser.

| Model | Who renders | What the browser receives | What hydrates |
| --- | --- | --- | --- |
| SSR of a client component | Server runs the same component, then the browser runs it again | HTML | The whole page. Kit's default |
| Server-only module | Server runs a function. The component still ships | HTML from `load` or an action | The component, not the secret |
| React Server Component | A separate environment renders ahead of the client bundle | A payload the client runtime stitches in. Not "just HTML" | Only the client components in the tree |

React's docs are explicit. A Server Component renders before bundling, in an environment that is not your client app. It can run at build time or per request. Its code is not in the client bundle. A client component, marked by `'use client'`, is the part that hydrates and holds state. That split is a bundler feature. It is not "`load` plus a component".

**SvelteKit does not have that split today.** A `+page.svelte` is compiled for the server render and for the client. `ssr`, `csr`, and `prerender` choose whether you do the server pass, the client pass, or both. They do not mark one component as "never shipped". Secrets stay out of the client by living in `+page.server.ts`, `+server.ts`, or a server-only module, not by a component directive.

**Remote functions are still the server-only model.** A remote function always runs on the server and can touch the database. The component that calls it still ships and still hydrates. The docs mark this API experimental. It is a typed call across the network. It is not a React Server Component.

```text
Kit default:     component runs twice (server HTML, then hydrate)
server-only:     function runs once on the server; component still hydrates
RSC:             server component never enters the client bundle
                 client children hydrate
```

**Case.** You read that Server Components "don't send the markdown parser to the browser". That claim is about RSC, from the React docs' own example. Moving a markdown parse into a Kit `load` also keeps the parser off the client, and the page component still hydrates. Both can be right. They are not the same lever. Use the one your framework actually has.

**Limit.** Do not wait for SvelteKit to grow an RSC clone before you keep secrets on the server. You already can. Do not describe Kit's `load` as a Server Component in a design review. People will assume the component was not shipped.

**Check.**

1. In Kit's default, does the page component run on the server, the client, or both?

2. Why is a remote function not a Server Component?

#### `863acb2c-3954-4eeb-a9ae-4627251cc9ed`

# Optimize the stage the trace named

An optimization is a change to one stage, checked by recording that interaction again. A list of techniques is not a plan. Apply the row the trace selected. Leave the others alone.

| If the trace shows | Change | Do not |
| --- | --- | --- |
| Render-blocking CSS | Split unused sheets, inline only the rules for first paint | Compress images first |
| Parser-blocking script | `defer` or `module`, move discovery up | Rewrite the component in another framework |
| Long task in a filter | Window the list, or filter on the server | Add a virtual DOM |
| Layout twice in one frame | Batch reads, then writes | Memoize a function that is not in the stack |
| Layout of thousands of rows | Render the window, recycle nodes | `content-visibility` on a table you still measure every row of |
| Paint of the whole page | Narrow the dirty set: stop toggling a class on `body` | Promote every card to a layer |
| Animation of `top` or `height` | `transform` or `opacity`, if the design allows it | `will-change` on the whole list |
| Shift after paint | Width and height on images, a font fallback with matching metrics | Hide the shift with a fade and call it fixed |
| Slow POST | Fix the server. You already know this from backend work | Debounce the button |

**One change, then the same recording.** If you change three things and the frame is faster, you do not know which one paid. That is how cargo-cult optimizations stick around for years.

**Containment is an optimization only when the promise is true.** `contain: layout` and `content-visibility: auto` were on the invalidation card. They are tools in this row, not a default class you sprinkle. A lie clips or overlaps. Check the page, not the metric only.

**Bundle size matters on the hydrate path, not on every click.** A 300 KB client bundle delays hydration and INP for the first interaction. It does not explain a 200 ms layout on a later keystroke if that code is already parsed. Look at which clock is bad before you buy a smaller library.

```text
trace -> one row in the table -> one change -> same trace
faster and still correct: keep it
faster and broken: revert
same speed: the row was wrong, read the trace again
```

**Case.** A panel animates `height` because the surrounding text must reflow. `transform: scaleY` is smoother and the wrong design. Pay the layout, or change the design. Do not ship the transform and claim you optimized the interaction the designer asked for.

**Limit.** Premature structure is a cost too. A virtualized list you do not need is harder to test and easier to get wrong for assistive tech. The trace earns the complexity. A blog post does not.

**Check.**

1. Why is "make the bundle smaller" the wrong first move for a layout-bound keystroke?

2. What do you do if the second recording is not faster?

#### `9d6e9ecd-0a58-4d96-bd14-f65ac9e5e8f4`

# Measure one interaction, then name the stage

Performance work starts with a clock and an interaction, not with a plugin. The measure card named the clocks. This card is how you read them without lying to yourself.

**Lab versus field.**

|   | Lab | Field |
| --- | --- | --- |
| What it is | You record one machine | Real users' devices and networks |
| Tools | Chrome Performance panel, Lighthouse, WebPageTest | CrUX (Chrome User Experience Report), or your own RUM (real user monitoring) |
| Good for | "This click does layout twice" | "Users on phones actually wait" |
| Lie it tells | Your laptop is not their phone | Averages hide one broken route |

Lighthouse is a lab checklist. A 100 does not mean the interaction is fine. INP in the field can be bad while Lighthouse is green, because Lighthouse does not type into your filter. Trust the trace of the interaction over the badge.

**How to record.** Build, open preview, open the Performance panel, start, do one thing, stop. One keystroke. One submit. One scroll. A recording of "using the app for a minute" is a novel. You will not read it.

**What to look for, in order.**

1. A long task (over 50 ms) on the main thread. Read its stack. That is JS.

2. Purple layout more than once in the same frame. That is thrashing or too many boxes.

3. A long request on the critical path. That is the server or a render-blocking file, not a client memo.

4. A shift after paint. Unsized image, late font, or a banner injected above content.

**Kit-specific traps.** Client navigation does not show up as a document request. Record the click anyway. `load` waterfalls still hurt. Dev-server timings do not count. The Kit performance docs say the same thing: diagnose a deployed or preview build, and use the browser's network and performance tools.

```text
preview, not dev
one interaction
long task?  layout x2?  request on the critical path?  shift after paint?
name the stage, then change one thing, then record again
```

**Case.** Lighthouse says "reduce unused JavaScript" and you delete a dependency. The user's complaint was typing. The unused library was not in the keystroke stack. You optimized a lab hint and left the long task. Record the keystroke first. The unused code can wait.

**Limit.** A trace on a desktop with six cores will not show a low-end phone's parse cost. If the page is for phones, throttle CPU in the panel or use a real phone. Do not invent a 10x factor from a blog. Measure the device class you claim to support.

**Check.**

1. Why can Lighthouse be green while typing is slow?

2. What is the difference between a field INP and a lab trace of one click?

#### `c99b5e41-1590-40b1-b71a-4f196b6f825f`

# Test the contract, not the framework

A test is a sentence you are afraid will become false. "Rename keeps the new title after reload." "The filter does not drop a note whose title contains the query." "This button has an accessible name." If you cannot say the sentence without naming a rune, you are testing Svelte. Svelte already has tests. You do not.

**Three layers, and what does not belong in each.**

| Layer | Writes | Does not write |
| --- | --- | --- |
| Unit (Vitest, Node) | Pure functions: filter, validate, format | DOM, `window`, a component |
| Component (Vitest browser, or one Playwright page) | The DOM result of a user action | Every CSS class, every internal function |
| End to end (Playwright) | One real route: load, act, see the server result | Every component in isolation again |

Svelte's testing docs recommend Vitest, and a browser project when the test needs a real DOM. `@testing-library/svelte` is the usual way to render a component and query it the way a user would: by role and name, not by class. Playwright drives a built app in Chromium, Firefox, or WebKit. Use it for the paths that cross the server: form actions, auth, and "JS disabled still submits".

**Query by role.** `getByRole('button', { name: 'Rename' })` fails when you replace the button with a `div`. That failure is the point. A class selector stays green while the accessibility tree breaks. The DOM card and the accessibility tree are what this query is protecting.

**One failure path per feature.** The happy path is not a test of the system. The useful partner is: invalid input shows the server's error and does not wipe the fields. If you only test the click that works, you will ship the `alert` path.

```text
pure rule        -> Vitest in Node
DOM contract     -> role query in a browser
server contract  -> Playwright against preview
hydration flash  -> almost never a unit test; it is a browser test or a trace
```

**Case.** A test does `expect(component.$$.ctx).toBe(...)`. The next Svelte version renames internals and the test fails, while the button still works. Rewrite it as "the user clicks Rename and sees the new title". That sentence survives a compiler upgrade.

**Limit.** Playwright is slow if you use it as a unit runner. Do not open a browser to test a string filter. Do not mock `load` in a unit test and then believe the route works. The mock proved your assumption, not the server.

**Check.**

1. Why is `getByRole` a better query than a CSS class for a button?

2. Which layer should prove that a form action still works with JavaScript disabled?

#### `302b6554-e3c7-421a-99bf-0cbbc6352353`

# The workflow is a loop, not a toolchain

A modern frontend workflow is four questions, in order. What should this page do? Does the HTML already do it? Which stage is slow? Did the change stay fixed? Tools only exist to answer one of those. Collecting tools is not the work.

**The loop.**

```text
1. Write the HTML behavior first (link, form, semantic control)
2. Add the client behavior that HTML cannot do
3. Test the contract you can name
4. Record the interaction a user actually performs
5. Change one stage
6. Re-test and re-record
```

**Where each tool sits.**

| Question | Tool | What a pass means |
| --- | --- | --- |
| Does this pure function return the right value? | Vitest, in Node | A filter, a parser, a price format |
| Does this component update the DOM I named? | Vitest in a browser, or Playwright on one page | A click changes the node you care about |
| Does the route work in a real browser? | Playwright | Load, submit, and one failure path |
| Which stage missed the frame? | Chrome Performance panel, on a preview build | A trace, not a score |
| Is the lab score lying? | Field data, CrUX or your own RUM | Real devices disagree with your laptop |

Svelte's own testing page says the framework is unopinionated. It names Vitest for unit and component tests, and Playwright for end-to-end tests. Use those two. A third runner does not create a third kind of confidence.

**Dev mode is not a measurement.** Vite's dev server transforms modules on request and keeps a socket open for HMR (hot module replacement). That cost is not in the production page. `vite build` then `vite preview`, or a deploy, is the thing you trace. A slow dev session is a clue to look, not a number to optimize.

**Case.** A rename form "feels slow" in `npm run dev`. You add a memo library. Preview shows the POST itself takes 400 ms on the server. The client tool never had a lever. The workflow's job was to force that discovery before the dependency.

**Limit.** This loop does not design the visual. It also does not replace reading the pipeline column. A trace you cannot map to style, layout, paint, or JS is a screenshot, not a diagnosis.

**Check.**

1. Why is a green unit suite not evidence that submit works?

2. Why must a performance number come from preview or production, not from the dev server?

#### `517eec5a-aea9-4f5b-94d5-f6b184ab538b`

# After this board, ship and review

This board is enough to start at a professional standard. It is not a substitute for a page in production. The gap that remains is feedback: real devices, real data, and someone else's code.

**Review your own page with the columns.**

| Symptom | Open |
| --- | --- |
| View source is empty | Kit load card, first-paint card |
| Hydration warning | Hydration card, tree-construction card |
| Typing jank | One-frame card, Svelte compile card, usual-causes card |
| Click does nothing before JS | Forms and links card |
| CSS "random" width | Box model, layout modes |
| Works in dev, slow in preview | Kit on the pipeline card |

**What this board left out, on purpose.** Visual design, animation craft, a full accessibility audit method, and the experimental remote-function API. Accessibility is already a constraint: real controls, names, and focus. A full audit is a practice you apply to the page you build, not a seventh column of terms. When you need a platform feature, read the Svelte or Kit docs page for that feature, then map it back to a stage on this board. If you cannot map it, you do not understand the feature yet.

**Sources when you forget a mechanism.** HTML parsing: the HTML Living Standard. The pipeline after the DOM: Chrome's RenderingNG architecture. Svelte reactivity: the `$state` and `$effect` docs. Kit rendering modes: page options, load, and form actions. Prefer those over a tutorial that starts from a blank client app.

**The practice.** One small page, one trace, one written sentence about which stage you paid for. Repeat. A professional is faster at that loop. They do not carry a larger taxonomy in their head.

**Check.**

1. Which card do you open if view source shows an empty list?

2. What is the difference between rereading this board and reviewing a trace?

#### `5274f459-ee8d-4d17-8080-f98cd1570f39`

# Build one page, then read the trace

The board is the model. The skill is a page you can explain. Build one SvelteKit page that uses every column once. Do not start a second project until you can point at each part and name the stage.

**The page.** A list of notes you can filter, open, and rename.

1. `+page.server.ts` `load` reads the list. The first HTML contains the titles. View source proves it.

2. The filter is `$derived` from the query and the list. If the list is small, filter on the client. If a keystroke is a long task, you have learned the limit without a blog post.

3. Each row is an `<a href>` so preload and middle-click work.

4. Rename is a `<form method="POST">` with an action. It works with JavaScript disabled. Then add `use:enhance`.

5. Images, if any, have width and height. The font does not change line breaks after load, or you accept the shift and can see it in CLS.

6. One component boundary: the row does not own the list. The page does not rerender the header when the query changes, because the header does not read the query.

**Then record three interactions.** First load. One keystroke in the filter. One submit. For each, say which stage was on the clock. If you cannot, you are not done with the board, even if the page looks finished.

**What to refuse while you build.**

- A blank root that fills in after mount.

- A `div` router.

- An effect that copies `load` data into a second list.

- A CSS animation of `top` and `height` for a panel that could use `transform` or `<details>`.

- A new dependency for a checkbox.

**Definition of done.** You can delete `use:enhance` and the form still renames. You can explain a hydration warning if you hit one, including the parser-repair case. You can point at one cost you chose not to pay.

This is the same standard a professional uses on a small page. Larger apps are this page, repeated, with worse data. They are not a different subject.

**Check.**

1. What do you look for in view source to prove `load` was the right layer?

2. Which interaction's trace tells you the filter is too expensive for `$derived` alone?

#### `58facd26-25de-4832-83d4-5638692ad39e`

# Kit features are pipeline choices

SvelteKit's performance page lists work it already does: code-splitting, hashed assets, coalesced server loads, parallel universal loads, inlined `fetch` during SSR, and link preloading. Those are real. They do not aim the work at the right stage. You still do.

**Each default is a stage.**

| Kit behavior | Stage it helps | What you can still break |
| --- | --- | --- |
| SSR HTML | First paint has content | `ssr = false`, or empty shells filled in `$effect` |
| Inlined server `fetch` | No second request after hydrate | Fetching again in an effect "to be safe" |
| Code-splitting | Less JS before hydrate | One giant import in the root layout |
| Link preload | Data ready before click | Navigation that is not an `<a>` |
| Hashed assets | Cache stays valid | HTML that cannot be cached because it embeds user data in a shared file |
| `enhanced-img` | Reserved image box, modern formats | A hero with no width and height, late CSS font |

**Hydration is still a second render.** Kit renders on the server, then hydrates in the browser. The hydration card applies. `browser` checks that change markup, `Date.now()` in the template, and invalid HTML nesting still mismatch. `$effect` does not run on the server, so do not use it to "fix" a mismatch by patching after paint. That patch is the flash.

**Dev mode is not the trace.** The Kit docs say a local dev server behaves differently from the production build. Profile with `vite preview` or a deploy. A slow HMR (hot module replacement) session is not a slow page. HMR is the dev server swapping modules without a full reload.

**Measure the navigation, not only the first load.** Client navigations skip the document request and still run `load`, still patch DOM, still layout. A universal `load` that waterfalls three fetches will feel slow on every click even when first paint was prerendered. Parallelize independent fetches. Do not `await` them in a chain unless the second needs the first.

```text
first document:  SSR HTML + CSS + hydrate JS
later click:     preload? -> load -> DOM patch -> style/layout/paint
dev slowness:    ignore until you reproduce it in preview
```

**Case.** A list page is fast in Lighthouse and slow when the user types into a filter that is already client-side. Kit's SSR work is done. The cost is a `$derived` filter plus 5,000 DOM rows. Preloading links will not touch it. Window the rows, or filter on the server if the list is that large. Pick by the trace, not by the framework feature you just read.

**Limit.** Remote functions are experimental and may replace form actions as the recommended write path. The rule under them does not change: the server validates, the HTML still works if you need a no-JS path, and the client update is an enhancement. Do not bet a design on an experimental API name. Bet it on the request.

**Check.**

1. Why can first load be fast and a click still be slow?

2. Why is a mismatch "fixed" in `$effect` still a flash?

#### `ca34398d-bfa8-4326-8fa1-120fbf3b4b7c`

# Svelte state follows the same cut as the DOM

The state card said: one owner per fact, derive the rest, do not copy DOM-owned facts. Runes are how you write that cut. They do not add a new kind of state.

**`$state`**** is the fact you cannot recompute.** The user's draft, the open menu, data `load` returned that you are about to edit. `$derived` is the filter, the count, the label. `$props` is a fact the parent owns. Do not copy a prop into `$state` unless the child is allowed to diverge, and then the prop is only the initial value. After that, the parent and child will disagree if you keep writing both.

**Bind when the DOM owns the value.** `bind:value` on an input means the input's value and the rune are the same fact, updated together. That is a controlled input. Use it when other markup must change on each keystroke. If nothing else reads it until submit, leave the input uncontrolled and read `FormData` in the action. Binding every field means every keystroke schedules a DOM update. Usually that update is tiny. It is still a choice, not a default.

**A component boundary is a props boundary.** Pass the row item in. Do not reach up to a page-level object from a row. `{#each items as item (item.id)}` uses the id as identity, the same job as React's `key`. Index identity reuses the wrong DOM node after a sort, and the input in that row shows the wrong draft.

**Snippets are templates, not state.** A snippet is a piece of markup you can render in more than one place, including passing it to a child. It replaces slots. It does not own data. If a snippet closes over five fields of page state, you did not create a boundary. You hid the coupling.

```text
load data -> $state only if the user will edit it
           -> $derived for every view of it
parent owns the fact -> $props in the child
DOM owns the fact    -> bind, or read it at submit
```

**Case.** A todo row copies `item` into `$state` so it can toggle `done` locally, and also calls the parent to update the list. The row and the list now disagree until the next `load`. Either the parent owns `done` and the row calls a function prop, or the row owns a draft and the list does not pretend to know until save. Two owners is the bug.

**Limit.** `$state` on a 20,000-row array is a deep proxy. Fine-grained updates do not make rendering 20,000 rows cheap. The browser still styles and lays out the nodes you created. Virtualize when the trace says the nodes are the cost. The rune will not do it for you.

**Check.**

1. When is copying a prop into `$state` a real choice, and when is it a stale copy?

2. What goes wrong with `{#each items as item, i (i)}` after a sort?

#### `8d0d529a-c1f2-4cd8-b570-21c2955bf437`

# Forms and links work before your JS does

SvelteKit form actions are POST handlers on a `+page.server.ts`. The page uses a real `<form method="POST">`. Without JavaScript, the browser submits the form, the server answers, and the next HTML is the result. With JavaScript, `use:enhance` intercepts the submit, sends the same POST, and applies the result without a full document reload. Enhancement is optional. The form is not.

**This is progressive enhancement.** The action exists without the script. The script only removes the full-page reload. If you replace the form with a button and `fetch` in an `onclick`, you drop that path. A failed script, a crawler, or a user mid-hydration cannot submit. You also drop the browser's built-in constraint validation unless you rebuild it.

**Use a named action when one page has several writes.** `action="?/rename"` selects an exported action. The default action is the one with no name. Validation errors return data to the page. They should not be a 500 and a client `alert`. The form fields are still the source of what the user typed. Read them from the request on the server. Do not trust a hidden copy you stashed in a rune.

**Navigation is an ****`<a href>`****, not a click handler.** Kit's client router preloads code and data for a link when you hover or focus it, if preloading is on. It can only do that if the destination is a URL. A `div` with `onclick={() => goto('/item')}` has no URL to preload, no middle-click, and no useful role. `goto` is for the case where you already have a URL from code, such as after a successful create. It is not the normal control.

```text
no JS:  <form method="POST"> -> action -> new document
with JS: use:enhance -> same action -> patch the current document
link:   <a href="/item/1"> -> preload on intent -> client navigation
```

**Case.** A delete control is `<button onclick={deleteTodo}>` and `deleteTodo` calls `fetch('/api/todo', { method: 'DELETE' })`. It works in your dev session after hydration. It does nothing if the script fails, and the control has no accessible name unless you added one. A form with `action="?/delete"` and a button labeled Delete works before hydration and announces itself. Add `use:enhance` if you want to stay on the page.

**Limit.** Not every mutation is a form. A canvas stroke, a drag, or a websocket presence update has no useful no-JS behavior. Do not invent a fake form for those. Do not invent a fake button for a navigation that has a URL.

**Check.**

1. What does `use:enhance` add, and what still has to work if it never runs?

2. Why can Kit preload a real link and not a `div` with `goto`?

#### `6e50c521-a2c1-4937-a08f-490ee30dfdb5`

# SvelteKit is a server that sends HTML, then a router

SvelteKit's default is not a blank `index.html` plus a bundle. It renders the page on the server, sends HTML, then hydrates: the client renders again and attaches listeners to the DOM the server already made. After that, a client router handles later navigations. That sentence is the whole architecture. The files are how you place code on one side or the other.

**Where code runs.**

| File | Runs | Put here |
| --- | --- | --- |
| `+page.server.ts` `load` | Server only | Secrets, cookies, database |
| `+page.ts` `load` | Server first, then again in the browser on client navigation | Public data that may use `fetch` |
| `+page.svelte` | Server render, then client | Markup that must match on both sides |
| `$effect` | Browser only, after mount | DOM and subscriptions, not data loading |
| `+server.ts` | Server | An HTTP endpoint that is not a page |

`load` runs before the page renders. Its return value arrives as the `data` prop. A universal `load` (`+page.ts`) must not touch `window`. If the server and the client return different data, hydration mismatches, for the same reason as the hydration card: the walked tree does not match the HTML already parsed.

**Page options are rendering mode, not flavor.**

| Export | Meaning |
| --- | --- |
| `prerender = true` | HTML is built at deploy time. No per-request data |
| `ssr = false` | No server HTML. First paint waits on JS. This is the blank-page path |
| `csr = false` | No client JS for the page. Links do full document loads |

You can mix them. A marketing page can be prerendered. An editor can be client-only. A document should not be `ssr = false` just because the rest of the app is interactive. That choice throws away first paint.

**Do not fetch in an effect what ****`load`**** can fetch.** An effect runs after paint. The user sees an empty shell, then a second layout when data arrives. `load` blocks render of that page so the first HTML already contains the text. Streaming a slow promise is the exception, and you reserve space for it so the late chunk does not shift layout.

```text
request -> load (server) -> render HTML -> browser parse -> first paint
        -> client JS hydrates the same HTML
later click -> client router -> load again if inputs changed -> patch DOM
```

**Case.** A blog post's title is loaded in `$effect` with `fetch('/api/post')`. View source is an empty heading. A crawler and a user on a slow phone both get nothing useful. Move the fetch to `+page.server.ts` `load` and render `data.title` in the heading. The API route can stay for other clients. The page should not wait for it.

**Limit.** Kit will not invent caching for a `load` that hits your database on every request. That is your server problem, the same one you already know from backend work. The framework boundary is: do not move that query into the browser to hide it.

**Check.**

1. Why does `ssr = false` throw away the first-paint work from the pipeline column?

2. Why must a `+page.svelte` heading render the same text on the server and the client?

#### `aa61e77f-3751-4eb2-ab63-f2506fb001b8`

# Svelte compiles a component into DOM updates

Svelte 5 is a compiler. A `.svelte` file is a component: script, markup, and optional CSS. The compiler turns the markup into code that creates and updates DOM nodes. There is no virtual DOM diff of a whole subtree on each change. The runtime is small because the updates were wired at build time.

**Runes are the reactivity markers.** A rune is a compiler instruction, not a runtime library you call later.

| Rune | What it is | Browser consequence |
| --- | --- | --- |
| `$state` | A value whose writes are tracked | Writes schedule DOM updates for the text or attributes that read it |
| `$derived` | A value recomputed from state it reads | No extra state copy. If you also store the result, you have two sources |
| `$props` | Inputs from the parent | A parent change updates this component's bindings, not the whole page |
| `$effect` | A function that re-runs when state it read changes | Runs in the browser, after DOM updates. Not on the server |

`$state` on an object or array is a deep proxy. A proxy is an object that intercepts reads and writes. `todos[0].done = true` notifies the text nodes that read that property. It does not rerender a virtual tree of every row. That is the invalidation boundary, drawn by the compiler.

**`$effect`**** is not a place to sync state.** The Svelte docs say effects are for side effects: a canvas draw, a subscription, a third-party widget. They run after the component is mounted, in a microtask after state changes, and only in the browser. Setting state inside an effect often loops. If the value can be computed, use `$derived`. If the DOM can show it directly, bind it.

**Scoped CSS is still CSS.** A `<style>` block is rewritten so its selectors only match this component's elements. The browser still cascades, still builds boxes, still invalidates layout. `:global` opts out of the rewrite. Use it at a boundary you mean, not to win a specificity fight you do not understand.

```text
.svelte source
  -> compiler assigns updates to specific DOM operations
  -> browser style / layout / paint / composite
$derived skips a state copy
$effect runs after those DOM updates, in the browser only
```

**Case.** A search page does `let filtered = $state([])` and then `$effect(() => { filtered = items.filter(...) })`. That is a second copy, updated after paint, one frame late. `let filtered = $derived(items.filter(...))` is the same list with one source. If `items` has 20,000 rows, the derived filter can still miss the frame. The rune was correct. The amount of work was not. Window the rows.

**Limit.** Compile-time updates do not skip layout. They also do not make `{@html userText}` safe. That directive parses HTML into the live DOM. Untrusted HTML is an XSS (cross-site scripting) bug, the same as `innerHTML`.

**Check.**

1. Why is `$effect` the wrong tool for a filtered list?

2. What does "no virtual DOM" not save you from?

#### `7a0b5320-ace4-42bc-abb4-9fe970be88e2`

# Professional means judgment, not a longer API list

A professional frontend engineer is not the person who has memorized more Svelte props. They can look at a slow or broken page and name the stage, then choose the smallest change that fixes that stage. The left side of this board is that skill. This column is the same skill with Svelte and SvelteKit in your hands.

**What "not worse than a professional" actually requires.**

| You can | You do not need |
| --- | --- |
| Say whether a bug is parse, style, layout, paint, or JS | Every CSS property |
| Keep HTML working when JS fails, when that is the product | A design-system catalog |
| Put state where its invalidation belongs | A global store for every checkbox |
| Read a performance trace before you optimize | A perfect Lighthouse score on a laptop |
| Know when Svelte is the wrong layer | To abandon Svelte |

**Svelte does not replace the pipeline.** The compiler turns a component into DOM updates. Those updates still enter style, layout, paint, and composite. If you animate `height`, you pay layout. If you animate `transform` on a promoted layer, you may not. The framework did not change the browser. It only chose the writes.

**SvelteKit does not replace HTTP.** A `load` function is a function that runs before render and returns data. A form `action` is a POST handler. The browser still parses the HTML, still blocks first paint on CSS, and still hydrates by attaching to DOM the server already produced. If you treat Kit as "React with stores", you will rebuild the blank-page architecture this board already rejected.

**The habit that separates you.** Before you add a component, a rune, or a client fetch, name the browser fact you are wrapping. If you cannot name it, you are decorating. Decoration is how apps get large without getting better.

**Case.** A filter box feels slow. A professional does not start by swapping UI libraries. They record one keystroke. If the long task is in a derived filter over 20,000 rows, they window the list or move the filter. If the trace is layout, they stop reading geometry in a loop. Svelte knowledge helps them find the derived value. Browser knowledge tells them whether that was the cost.

**Limit.** This column will not make you a visual designer, and it will not give you years of scar tissue from production incidents. It will give you the model those engineers use when they debug. The scar tissue comes from shipping a real page and reading its trace. Do that after the cards, not instead of them.

**Check.**

1. A teammate says "Svelte is slow". What fact is missing from that sentence?

2. Why is a longer list of runes not the same as being able to ship a page?

#### `8b166e80-8026-4755-8231-b641095dc70c`

# Do not framework what the browser already does

A framework is justified when it maintains a tree you cannot safely patch by hand, or when the server and client must share a description. It is not justified when the platform already has the behavior.

**Use the platform.**

| Need | Platform first | Framework only if |
| --- | --- | --- |
| Show or hide extra text | `<details>` | You must animate height or sync another panel |
| Form submit and validation | `<form>` and constraint validation | Validation depends on server state mid-keystroke |
| Dialog focus trap | `<dialog>` | You are supporting a case the element does not cover |
| Sticky header | `position: sticky` | The header's geometry is not a sticky case |
| Style a button | CSS | The button's state is shared across a tree |

**Links and forms are navigation, not click handlers.** A `<a href>` works without JS, is visible to the browser's preload scanner, and has the right accessibility role. Replacing it with a `div` and a router call drops all three. Use the router to enhance the link, not to replace it. The same rule holds for `<form action>`.

**Server render when the first paint is the product.** A document, a catalog, an article: the HTML should contain the text. A logged-in tool with no useful HTML can be a client app. Hydration is a cost. Pay it when the server HTML is real. Do not SSR an empty shell and then hydrate a full app. You paid twice and the user got the worse path.

**CSS is the styling language.** CSS-in-JS that injects style tags at runtime puts style work on the interaction path. Static CSS, extracted at build time, stays on the loading path where the browser already knows how to block or cache it. Use runtime CSS only for values that truly depend on runtime measurement.

**Case.** A team rewrote a content page as a client-rendered SPA (single-page app) so they could share a Button component. First paint now waits on a 300 KB script. The button was not worth the pipeline. Share the CSS. Keep the page as HTML.

**Limit.** "Use the platform" is not "never use React". A large interactive surface with shared state is why those libraries exist. The judgment is per feature: what does this feature need from the browser, and what extra JS does the framework add before style and layout even start?

**Check.**

1. Why is an empty SSR shell plus a client app worse than either choice alone?

2. What three things do you drop when a navigation is a `div` with an `onClick`?

#### `68685dd3-6ca0-4da9-8753-1f38d7d61e96`

# Component boundaries are invalidation boundaries

A component is a function from inputs to a DOM description. The useful question is not "is this reusable". It is "when this changes, what must be recreated".

**Cut on the data that changes together.** A header that depends on the current user and a table that depends on the current query should not be one component with one state object. A keystroke in a filter should not rebuild the header's description. Colocate the filter state in the table's parent, not in the page root.

**Cut on lifetime.** A modal that mounts and unmounts should own its listeners and its form draft. If the draft lives in a global store, closing the modal does not tell you whether the draft should die. Leaked listeners are usually a lifetime bug: the DOM node was removed and the JS subscription was not.

**Cut on the browser feature, not on the visual box.** A combobox is an input, a listbox, focus movement, and an ARIA (Accessible Rich Internet Applications) contract. Splitting it into "Input" and "Dropdown" that do not share the focus machine makes a worse API, not a cleaner one. Split presentational leaves. Do not split a behavior across files so each file looks small.

**What not to componentize.** A `div` that is used once, a "Button" that only sets `className`, and a hook that wraps one `useState` do not create a boundary. They create indirection. Make a component when there is state, a browser contract, or a reuse that is already real.

```text
page state
  header(user)          <- does not rerender on query keystrokes
  table(query)
    row(item)           <- identity is the item id, not the index
```

**Case.** A design system exports `IconButton` with 40 props and no focus behavior. Every product then rebuilds keyboard handling. The missing boundary was the behavior. The extra boundary was the icon slot.

**Limit.** Framework boundaries are not layout containment. A memoized component can still sit inside a layout that reflows the whole page. You drew a JS boundary. You did not draw a browser boundary unless you also contained layout or isolated a layer.

**Check.**

1. Why should a filter keystroke not rerender the header?

2. Why is a one-off `div` wrapper not a useful component boundary?

#### `fbc97bc0-6f07-4e0d-88bd-f4b9ad57eb39`

# Hydration attaches to HTML the server already made

Hydration is not a second render that "makes the page interactive". The server already produced HTML. The browser already parsed it into a DOM and may already have painted it. `hydrateRoot` walks that existing DOM and attaches listeners and component state to the nodes it finds. The point is to reuse the nodes, not to throw them away.

**Why it mismatches.** The client walk must see the same tree the server emitted. A mismatch is a different node at the same step: different text, an extra element, or a different attribute. React will recover by regenerating the client subtree in many cases. Regeneration throws away the server DOM and loses the whole reason you streamed HTML. The flash you see is that recovery: the painted server tree is replaced, or a subtree is patched after first paint.

**What actually causes it.**

| Cause | Why the trees differ |
| --- | --- |
| `Date.now()`, `Math.random()`, locale format | Server and client compute different text |
| `typeof window` branches | Server took the "no window" branch |
| Invalid HTML nesting | Browser repair changed the DOM before hydrate |
| Browser-only extensions | Extra nodes injected before your script |
| `suppressHydrationWarning` used as a habit | You hid the symptom and kept the repair cost |

Invalid nesting is the one backend people miss. The server sent `<p><div></div></p>`. The HTML parser closed the `p` before the `div`. The DOM React finds is not the DOM React's server renderer described. Hydration then fails even though your JSX "looks the same".

**Suspense and streaming change the timing, not the contract.** The server can send a shell first and fill holes later. Each hole still has to match when it hydrates. A slow component delays interaction for that hole. It should not change the HTML of the shell.

```text
server HTML -> browser parse -> first paint (dead DOM, no listeners)
client JS   -> hydrateRoot walks the same DOM -> listeners attached
mismatch    -> discard or patch -> flash, lost input, extra layout
```

**Case.** A price is formatted with `toLocaleString()` without a fixed locale. The server runs `en-US` and emits `$1,000`. The browser is `zh-TW` and expects `US$1,000`. Hydration mismatches the text node. Fix the locale on both sides, or render the locale-sensitive part only on the client inside a hole you reserved.

**Limit.** Hydration cannot attach to HTML your server did not produce in the same shape. If you need different content on the client, do not hydrate that subtree. Leave a hole and fill it after mount. Pretending the trees match is how the flash becomes permanent.

**Check.**

1. Why can the page paint before hydration, and why are clicks dead in that gap?

2. Why does `<p><div>` on the server break hydration even if the client JSX is identical?

#### `fdf3507f-159a-4eed-9aa0-118dcad97c96`

# Reconcile is a DOM patch, not a render

A virtual DOM is a plain JS tree that describes the DOM you want. Reconcile is the diff between that description and the previous one. The output is a list of DOM operations: create, update, delete, move. The browser then runs the real pipeline on those operations. The virtual tree is never painted.

**Why it exists.** Setting `innerHTML` throws away the subtree and parses a string. You lose input focus, selection, and any DOM state you did not copy. A reconciler tries to keep the same DOM nodes when the description still matches. The match key is identity. In React, `key` is that identity. A missing or index key makes the reconciler reuse the wrong node. State inside the node then appears on the wrong row. That bug is a bad identity, not a CSS bug.

**The cost model.** A rerender builds a new virtual tree for a subtree and diffs it. That work is JS on the main thread, before style and layout. A cheap diff of a huge tree can still miss the frame. Memoization skips the diff when inputs are unchanged. It does not skip layout if you still mutate the DOM below.

**Signals and fine-grained updates are the same contract.** A signal (a small reactive cell) updates the DOM nodes that read it, instead of diffing a subtree. You write less virtual tree and you can dirty a smaller DOM set. You can also forget a dependency and show a stale node. The browser does not know about the signal. It only sees the DOM write.

```text
state change
  -> new description (virtual tree or signal)
  -> DOM operations
  -> style / layout / paint / composite
the last line is the browser. the first lines are the library.
```

**Case.** A list rerenders because the parent changed a counter. Every row's virtual node is new. With stable keys and memoized rows, the diff touches nothing and the DOM is unchanged. Layout does not run. Without that, you still might only set the same text on the same nodes, but you paid the JS. Measure before you add memo everywhere.

**Limit.** Reconcile cannot make an animated `height` skip layout. It only chooses which DOM writes happen. If the writes change geometry, the pipeline cost is unchanged.

**Check.**

1. Why does an index `key` put the wrong input value on a row after a sort?

2. Where does browser layout sit relative to the virtual DOM diff?

#### `8659de30-a603-47e9-94f9-d4ec3e033d8f`

# UI state is a cache of the DOM you want

A screen is a function of state only after you decide which state exists. Most frontend mess is keeping two copies and forgetting which one is real.

**The DOM is already a state store.** The value of an uncontrolled input lives in the DOM. The current scroll offset lives in the scroll tree. The focused element lives in the document. If you also store those in a JS variable, you now have a sync problem. Control an input only when other UI must update on every keystroke, or when you must validate before paint.

**Derive what you can recompute.** A filtered list is not state if you still have the full list and the query. Storing both means one of them will be stale. State is the part you cannot get back: server data you have fetched, the user's selection, text they typed that no one else knows.

**Update scope is an invalidation decision.** A store that notifies every component on every change recreates the "CSS variable on body" problem in JS. Colocate state with the subtree that renders it. Lift state only when two siblings must stay in lockstep. A global store for a checkbox is a wide invalidation you chose.

```text
server data ----\
user input -------> minimal state -> derive the rest -> DOM patch
scroll, focus ---/   (do not copy these unless you must)
```

**Case.** A search box stores `query` in React state and also reads `input.value` in the submit handler. They differ after an IME composition or a browser autofill that did not fire the event you listen to. Pick one source. If the DOM is the source, read it at submit time. If state is the source, make the input controlled and accept the rerender.

**Limit.** "Single source of truth" does not mean one global object. It means one owner per fact. The DOM owns focus unless you have a reason to steal it.

**Check.**

1. Why is a filtered list usually not state?

2. When does copying `scrollY` into a JS variable create a bug?

#### `1611aa5f-bef5-48ee-ab5c-ca5197961423`

# The usual causes are few

Most "frontend performance" tickets are one of these mechanisms. Name the mechanism before you pick a tool.

**Layout thrashing.** Code writes style, reads `offsetWidth` or `getBoundingClientRect`, writes style again. Each read flushes the pending layout. The fix is to batch reads, then batch writes, or to do both once inside `requestAnimationFrame`.

**Too much DOM in layout.** Ten thousand row elements each have style and a fragment. Scrolling a long document is mostly cheap if layers are stable. Measuring or invalidating all of those rows is not. Virtualize only when the trace shows layout or memory dominated by off-screen rows. A window of DOM nodes, recycled as you scroll, is the mechanism. A library is optional.

**Main-thread work that did not need the DOM.** Filtering a large array, parsing a large JSON, or highlighting code can run in a Worker. If the result is a giant HTML string assigned to `innerHTML`, you moved the parse back to the main thread. The worker did not save you.

**Network on the critical path.** A late CSS file, a font that changes metrics, or a script that is both large and parser-blocking delays first paint. Cache headers, fewer requests, and `defer` are the levers. A CDN does not fix a render-blocking sheet.

**Accidental invalidation.** CSS variables on a high ancestor, a state update that rerenders the whole app, an animation of `top` and `left` instead of `transform`. The visual change is small. The dirty set is large.

```text
symptom: jank while typing
  trace: long task in JS        -> split or move the work
  trace: layout x N             -> thrashing or too many boxes
  trace: paint of the whole page -> invalidation too wide
symptom: late first paint
  waterfall: CSS or script      -> discovery, not images
```

**Case.** Animating `height` from 0 to auto forces layout every frame because the used height is content-dependent. Animating `transform: scaleY` does not. If the design truly needs the surrounding boxes to reflow, you must pay layout. Do not pretend a transform is the same design.

**Limit.** These causes stack. A page can have a blocking script and thrashing. Fix the one the trace says is on the user's clock. Do not apply the whole list as a ritual.

**Check.**

1. Why does reading `offsetWidth` inside a write loop cost more than reading it once after the writes?

2. When is virtualizing the wrong first fix?

#### `c8015c1c-3b12-40c9-83a0-ec0c250e0b0c`

# Measure the stage before you change code

A slow page is a stage that missed its deadline. Guessing "React is slow" or "CSS is slow" skips the only fact that matters: which stage, on which interaction.

**Use the waterfall, not the score.** In Chrome performance tools, a recording shows main-thread tasks, style, layout, paint, and composite. A long yellow task is JS. Purple is style and layout. Green is paint. If the user said "typing is slow" and the recording shows a 200 ms function inside an `input` listener, the CSS file is not the first lever.

**Know the two clocks.** Load metrics and interaction metrics answer different questions.

| Clock | Question | What a bad number means |
| --- | --- | --- |
| First paint / LCP | When did the main content appear? | Discovery, render-blocking CSS, or a late element |
| INP | How slow was a real interaction? | A long main-thread task after input |
| CLS | Did boxes move after paint? | Unsized images, late fonts, or injected banners |

LCP (Largest Contentful Paint) is the time until the largest text or image in the viewport is painted. INP (Interaction to Next Paint) is the delay from a real input to the next paint. CLS (Cumulative Layout Shift) sums unexpected box movement. Lab scores are a hint. Field data from real devices wins when they disagree.

**Force a trace of the interaction you care about.** Load the page, start recording, type one character or open one menu, stop. Look at the long task's stack. Then look at whether layout was recalculated more than once in that frame. Two layouts in one frame usually mean a read of geometry between writes.

**Case.** A table "feels slow" on filter. The trace shows 8 ms of JS and 140 ms of layout because each of 2,000 rows is measured in a loop. The fix is to stop reading layout in the loop, or to virtualize the rows. Minifying the bundle does nothing to this trace.

**Limit.** Metrics do not name the bug. They name the clock. A good LCP with a bad INP means the page appears fast and then ignores the user. Fixing LCP harder will not touch it.

**Check.**

1. Typing is slow, LCP is fine. Which clock is the relevant one, and why?

2. What does a second layout in the same frame usually imply about your JS?

#### `6f619562-7d01-4c90-bc26-9146f1028957`

# Events are hit tests plus a path

A click is not delivered to "the button" by magic. The compositor hit-tests the point against the layer tree, maps it to a DOM node, then builds a path from that target up to the window. Listeners run in two phases: capture, from window down to the target, then bubble, from the target back up.

**The event you handle is often not the node you think.** `event.target` is the deepest node that was hit. `event.currentTarget` is the node whose listener is running. Delegation means one listener on a parent handles events from children by reading `target`. It works because of bubble. It fails for events that do not bubble, such as `focus`, unless you use the capture phase.

**Preventing default is a behavior switch, not a stop sign.** `preventDefault` cancels the browser's action: following a link, submitting a form, scrolling on a wheel. `stopPropagation` stops the path. They are independent. A handler can stop propagation and still leave the default action in place.

**Some events are passive on purpose.** Touch and wheel listeners are passive by default in modern browsers, so they cannot `preventDefault` unless you register `{passive: false}`. The reason is the frame budget. If the browser must wait for your listener before it knows whether to scroll, scroll is stuck behind JS. A non-passive wheel listener is a request to put scrolling on the main thread.

```text
pointer at (x, y)
  -> hit test layers
  -> target node
  -> capture path down
  -> bubble path up
  -> default action, unless prevented
```

**Case.** A modal overlay covers the page. Clicks hit the overlay, not the cards under it. That is hit testing, not a focus bug. `pointer-events: none` on the overlay lets the hit fall through. Closing the modal on overlay click needs the opposite: the overlay must be the target.

**Limit.** Synthetic `dispatchEvent` does not move the pointer and does not always run the default action. Tests that only dispatch a click can miss hit-testing bugs, such as an invisible box covering the button.

**Check.**

1. What is the difference between `target` and `currentTarget` in a delegated listener?

2. Why are wheel listeners passive by default?

#### `0496ffd6-771d-44d1-9558-fc9618729b44`

# One frame is a budget, not a metaphor

A 60 Hz screen wants a new frame every 16.7 ms. A 120 Hz screen wants one every 8.3 ms. The budget is the time until the next vsync, the moment the display expects pixels. Miss it, and the user sees the previous frame again. That repeat is jank.

**The main thread's share.** Input dispatch, your event handler, style, layout, and paint share the main thread. The compositor can still scroll and run compositor-only animations if you did not block it. `touch-action` and scroll-linked main-thread handlers are how people accidentally pull scrolling back onto the main thread.

**rAF is the hook before the next paint.** `requestAnimationFrame` runs on the main thread before style and layout for that frame. It is the right place to read and write geometry once. It is not a worker and not a guarantee. If your callback takes 30 ms, you have already missed the frame. `setTimeout(fn, 16)` is not the same hook. It is not aligned to vsync and it runs as a task, so it can land in the middle of a later frame.

**Long tasks are the unit of "JS is slow".** A long task is a main-thread task over 50 ms. During it, input sits in a queue. The click did not "fail". The handler has not run. Splitting work with `setTimeout` or `scheduler.yield` returns to the event loop so input and rendering can run. Moving pure computation to a Worker removes it from the main thread entirely. Workers cannot touch the DOM.

```text
vsync ---- 16.7 ms ---- vsync
  input + JS tasks
  rAF callbacks
  style, layout, paint
  composite / draw     <- must finish before the next vsync
```

**Case.** A scroll listener reads `scrollY` and writes `style.top` on a header. That forces main-thread style work on every scroll event. `position: sticky` or a transform on the compositor does the same visual job without the listener. The listener was the bug, not the header.

**Limit.** 16 ms is the display budget, not the amount of JS you are allowed. Style and paint need some of it. A 15 ms handler already missed.

**Check.**

1. Why is `setTimeout(fn, 16)` not a frame scheduler?

2. What can the compositor still do while a long task runs, and what can it not do?

#### `0bf254d6-1414-4f53-a11b-8f0e93ee22bf`

# First paint is a race with discovery

First paint cannot happen until the browser has a DOM fragment, a CSSOM that covers it, and a layout of what is on screen. Resources the parser has not discovered yet cannot be part of that paint. The critical rendering path is this dependency chain, not a Lighthouse slogan.

**Render-blocking CSS.** A `<link rel="stylesheet">` in the head blocks first paint. The reason is correctness: painting with only some of the rules, then repainting when the rest arrive, would flash unstyled content and shift layout. The browser would rather wait. An unused stylesheet still blocks if it is a normal stylesheet link. Media queries can mark a sheet as not needed for this viewport.

**Render-blocking script is worse than slow CSS.** A classic script in `<head>` stops the parser, so the browser has not even discovered the stylesheet and images below it. You pay download waterfall and a delayed DOM. `defer` fixes discovery. It does not invent content the script was supposed to render.

**Images and fonts are usually not render-blocking.** The browser can paint without them, then paint again when they arrive. That second paint is a layout shift if the box size changes. Reserve the box (`width` and `height` on images, a matching fallback for fonts) and the second paint stays in the same boxes.

```text
HTML arrives
  parser discovers CSS  -> CSSOM must be ready before first paint
  parser discovers IMG  -> paint can happen with an empty box
  classic SCRIPT        -> parser stops, discovery stops
first paint = DOM so far + CSSOM + layout of the viewport
```

**Case.** A 50 KB HTML file links a 200 KB CSS file and a 1 MB hero image. First paint waits on the CSS, not on the image. Optimizing the image does not move first paint. Inlining the critical rules, or splitting the unused sheet, does.

**Limit.** "Above the fold" is the viewport at first layout, which you do not fully know. A phone and a desktop fold are different trees of important resources. Measure on the device you care about. Do not inline the entire design system to win a lab score.

**Check.**

1. Why does a stylesheet block first paint when an image does not?

2. What does `defer` change about discovery, and what does it not change about an empty root div?

#### `bc190e91-9d14-49db-a94e-bb32ea034018`

# Invalidation decides how much work a change does

The browser does not rebuild the page from zero on every mutation. It marks dirty subtrees and dirty tiles, then does the cheapest stage that can absorb the change. Invalidation is that marking. A change is slow when the dirty set is large, or when you asked for a stage you did not need.

**What each kind of change invalidates.**

| You change | Must redo | Can skip |
| --- | --- | --- |
| `color`, `background` on a leaf | paint, raster of those tiles | layout, if geometry is unchanged |
| `width`, `height`, `margin`, `font-size` | layout from the affected fragment, then paint | nothing below layout |
| `transform`, `opacity` on a promoted layer | composite | style of descendants, layout, paint of the old tiles |
| DOM insert or text change | style and layout of the affected subtree, often more | tiles that do not overlap the damage |
| class on `body` | style on a huge set, then whatever those computed values touch | only what containment or unchanged used values can prove |

**Layout is not always the whole document.** Modern layout can reuse fragments outside the dirty subtree. It still has to walk up when the child's size is an input to the parent, and walk down when the parent's size is an input to the child. Percent heights, auto heights, and flex items that depend on content are the usual reasons a "small" edit dirties a large ancestor.

**Containment is a promise you make to the engine.** `contain: layout` says descendants do not affect this element's outside size. `contain: paint` says descendants do not paint outside the box. `content-visibility: auto` lets the browser skip layout and paint for off-screen subtrees. These are contracts. If you lie, the page is wrong. If you tell the truth, invalidation can stop at the boundary.

**Case.** A list of 1,000 rows. Updating one row's text dirties that row. Updating a CSS variable on the list root dirties every row that uses the variable. The DOM change was "smaller" in your head. The style invalidation was larger.

**Limit.** `will-change: transform` promotes a layer so later transforms can skip paint. It also costs memory for tiles. Promoting every card is how people run out of GPU memory and get slower, not faster. Promote the thing that actually animates.

**Check.**

1. Why is changing a CSS variable on `body` often worse than changing one text node?

2. What promise does `contain: layout` make, and what bug do you get if the promise is false?

#### `152b721b-232e-4f3f-aeb2-966b9d0625a6`

# Style, layout, paint, composite

Chrome's RenderingNG names the stages after the DOM exists. Other engines use different class names. The split is the thing to learn.

**Style** applies CSS to the DOM and produces computed styles. **Layout** solves sizes and positions and produces a fragment tree. A fragment is the laid-out box for a piece of an element. Most elements have one. A column break or a line box can make more. **Pre-paint** builds property trees for transform, clip, effect, and scroll, and marks dirty display lists and texture tiles. **Paint** records a display list: drawing commands, not pixels. **Commit** copies those structures to the compositor thread. **Layerize** splits the display list into composited layers. **Raster** turns the display list into GPU texture tiles. **Draw** puts the tiles on the screen, with the current scroll and transform.

```text
DOM + CSS
  -> style (computed styles)
  -> layout (fragment tree: sizes and positions)
  -> pre-paint (property trees, invalidation)
  -> paint (display list: draw commands)
  -> commit to compositor thread
  -> layerize -> raster tiles -> draw quads -> pixels
```

**Why the split exists.** Layout is a CPU constraint solve on the main thread. Scrolling and many transforms can update property trees on the compositor thread without asking layout to run again. If those were one step, a scroll would recompute the whole page.

**Threads, not magic.** Green stages in Chrome's diagram run on the renderer main thread. Yellow stages run on the compositor thread. Orange stages run in the viz process, which draws. A long task on the main thread does not stop a scroll that the compositor can do alone. It does stop style, layout, paint, and input handlers that live on the main thread.

**Case.** You change `transform: translateX`. If the element is already on its own layer, the compositor updates a property tree and redraws existing tiles. You change `width`. Layout must run, paint must record new commands, and raster must rebuild tiles. Same "one line of CSS", different stages.

**Limit.** "Reflow" is the old name for layout. "Repaint" is paint plus the raster that follows. People use the words as if they were one switch. They are not. Composite can also run alone. A profiler that says "Recalculate Style" is not saying "Layout".

**Check.**

1. Which stage produces positions, and which stage produces draw commands?

2. Why can a scroll stay smooth while a click handler is stuck?

#### `60ddf3d4-c3f4-4704-a811-af71e7d7e531`

# Text, stacking, and what paint needs

Layout gives boxes. Paint still needs three facts layout does not finish: how text is shaped, which box is on top, and whether a box is visible.

**Text shaping is its own layout.** The engine turns characters into glyphs using the font, then packs glyphs into line boxes. A web font that arrives late can change glyph widths. If you did not reserve the size with `size-adjust` or a fallback that matches, line breaks change and layout runs again. That is layout shift caused by font metrics, not by an image.

**Stacking contexts are paint order, not DOM order.** Inside one stacking context, the engine paints backgrounds, then floats, then in-flow content, then positioned descendants, using `z-index` only among positioned boxes that share a context. `opacity` less than 1, `transform`, `filter`, and `z-index` on a flex item all create a new stacking context. A `z-index: 9999` inside a context cannot climb out of it. It only competes with siblings in that context.

**Hit testing uses the same geometry.** The topmost painted box at a point usually receives the event, unless `pointer-events: none` skips it. A transparent overlay with the default `pointer-events` steals clicks. That is not a JS bug.

```text
stacking context A
  card (z-index: 1)
    tooltip (z-index: 9999)   <- trapped in A's child context
modal (z-index: 2)            <- sibling context, paints above the tooltip
```

**Case.** A dropdown inside a card with `transform: translateY(0)` and `overflow: hidden` is clipped and trapped. Moving the dropdown to `document.body` changes both the containing block and the stacking context. The visual bug and the overflow bug are the same mechanism.

**Limit.** You do not need every paint phase name. You need to know that `z-index` is not global, and that font and image arrival can invalidate layout after first paint.

**Check.**

1. Why can a tooltip with `z-index: 9999` still paint under a modal with `z-index: 2`?

2. What changes when a web font's glyphs are wider than the fallback font?

#### `b2a15346-ff0e-4ae0-a715-43cdf4d95d2b`

# Layout modes are constraint solvers

Layout is a constraint pass. The parent offers a size. The child returns the size it needs, or the size it was told to take. Different `display` values are different solvers. Mixing them without noticing is the main source of "CSS is random".

**Normal flow.** Block boxes stack vertically and stretch to the containing block's width. Inline boxes pack into line boxes, then wrap. Text is an inline layout problem. `white-space`, `line-height`, and font metrics decide the line, not `height` on the paragraph.

**Flex.** The container is a flex formatting context. Main size is distributed with `flex-grow`, `flex-shrink`, and `flex-basis`. Cross size is align. Flex items do not margin-collapse. The default `min-width: auto` stops a flex item from shrinking below its content, which is why a long word overflows a flex row until you set `min-width: 0`.

**Grid.** The container defines tracks. Items occupy cells. Tracks can be `fr`, fixed, or `min-content` / `max-content`. Grid is for two-dimensional alignment. Flex is for one-dimensional distribution. Using grid for a single row of buttons works, but you are invoking a heavier constraint model than the problem needs.

**Out of flow.** `position: absolute` or `fixed` removes the box from flow. Later siblings do not see it. The containing block is the nearest positioned ancestor, or the viewport for `fixed` unless a transform, filter, or `will-change` on an ancestor creates a new containing block. That last clause is why `transform: translateZ(0)` "breaks" a fixed header. It did not break. You changed the containing block.

```text
containing block offers width
  block child: width = offer, height = content
  flex child:  width = flex algorithm
  absolute:    not in the offer at all
```

**Case.** A modal uses `position: fixed; inset: 0` inside a card that has `transform: scale(1)`. The modal covers the card, not the viewport. The transform made the card the containing block.

**Limit.** These are engines, not flavors. If you cannot name the formatting context, you cannot predict the used width. DevTools' Layout pane is the source of truth, not the tutorial that worked on a different parent.

**Check.**

1. Why does a flex item refuse to shrink until `min-width` is 0?

2. Why can `transform` on a parent change where `position: fixed` anchors?

#### `5f0e9ff5-3405-4a78-be62-e84d3f3c9680`

# Every element is a box

After style, every element that participates in layout has a box. The box is four nested rectangles: content, padding, border, and margin. Margin is outside the border. It collapses in some block cases and never paints a background.

**`box-sizing`**** changes which width you meant.** The default `content-box` makes `width` the content width. Padding and border add outside it. `border-box` makes `width` include padding and border. This is why a `width: 100%` input with padding overflows its parent under the default. The used width is not "the CSS width" until you know the box model.

**Display changes which boxes exist.** `display` is two ideas packed into one property: the outer type (block, inline, or none) and the inner formatting context (flow, flex, grid, table). `inline-block` is an inline outer box with a block inner box. `display: none` generates no box. `visibility: hidden` generates a box and paints nothing.

**Replaced elements are a special box.** An `<img>` or `<video>` has an intrinsic size from the file. The layout engine uses that size if you do not set one. An image without width and height shifts layout when the file arrives. That jump is a layout change, not a paint change.

```text
margin
  border
    padding
      content   <- width/height refer to this if box-sizing is content-box
```

**Case.** Two block paragraphs in normal flow. The first has `margin-bottom: 20px`, the second `margin-top: 30px`. The gap is 30px, not 50px. Vertical margins collapse. They do not collapse across a flex or grid item, or across padding and border on the parent.

**Limit.** Margin collapse, float, and `inline-block` gaps are the old formatting context. You still need them because user-agent styles and third-party HTML use them. New UI should pick flex or grid on purpose, not fall into block flow by accident.

**Check.**

1. Why does `width: 100%` plus `padding: 8px` overflow when `box-sizing` is `content-box`?

2. What is the gap between two blocks with margin 20px and 30px, and why is it not 50px?

#### `cd1c4d99-a08c-4145-a709-f92fde5b58e9`

# CSSOM and the cascade

The CSSOM (CSS Object Model) is the browser's object form of style rules, built by parsing stylesheets. Like the DOM, it is not pixels. A rule is a selector plus declarations. A declaration is a property and a value, such as `color: red`.

**Used value is the end of a chain.** For one property on one element, the engine walks:

1. Collect every declaration that matches.

2. Cascade: origin and importance, then specificity, then source order.

3. Defaulting: if nothing matched, inherit or use the initial value.

4. Specified value, then computed value (relative units resolved where possible), then used value (needs layout for some properties, such as a percent width).

**Cascade is not specificity.** Specificity only matters inside one origin and importance. Author `!important` beats a more specific author rule without `!important`. User-agent rules lose to author rules for normal properties. Inline style is an author declaration with high specificity, not a separate planet.

A practical order, normal author styles: inline style, then ID, then class / attribute / pseudo-class, then type. Source order breaks remaining ties. The later rule wins only if origin, importance, and specificity did not already decide.

**Selectors are filters, not styles.** `.card > h2` does not "style the card". It matches elements. The engine asks, for each element, which selectors match it. A slow selector is usually a matching problem on a large DOM, not a "CSS is slow" fog. Modern engines match from the rightmost compound, so the rightmost part should be the cheap filter.

```text
stylesheets -> CSSOM rules
DOM element + rules -> cascade -> computed style
computed style is still not a box
```

**Case.** `div { color: blue !important }` beats `div#app { color: red }` even though the ID is more specific. People who "raise specificity" to win a fight are fighting the wrong step.

**Limit.** Computed style is per element, and many properties inherit. Changing `font-size` on `body` changes the computed value of every `em` child. That is why a token change at the root is a wide style invalidation, not a local paint.

**Check.**

1. Two author rules match. One has `!important` and a type selector. The other has an ID and no `!important`. Which wins, and why?

2. Why is a percent width not a used value until layout?

#### `0dd91d74-fd02-4751-8927-bfdf1b0f0634`

# The DOM is an object tree, not pixels

The DOM (Document Object Model) is the live tree of nodes JavaScript can read and change. A node is an object: element, text, comment, or document. It has parent, child, and sibling pointers. It does not have a width until layout runs.

**Incremental by design.** The parser adds nodes as tokens arrive. Script can insert, move, or delete nodes at any time after that. There is no second "render HTML string" step inside the browser. `innerHTML` is a convenience that parses a string and patches this same tree.

**Reading layout from script forces work.** `element.offsetWidth` is not a field the parser stored. If styles or the DOM changed, the browser may have to compute style and layout before it can return the number. A loop that writes `style.width` and then reads `offsetWidth` can force that work on every iteration. People call this layout thrashing. The mechanism is: DOM mutation and layout are separate, and a geometry read is a join point.

**The DOM is also the accessibility tree's source.** The browser builds a parallel accessibility tree from DOM roles, names, and states. A `div` with a click handler is not a button in that tree. Screen readers do not read your CSS. They read the accessibility tree. This is why "it looks like a button" is not the same object as a `<button>`.

```text
HTML tokens -> DOM tree --------> style + layout -> pixels
                 |
                 +-> accessibility tree -> screen reader
                 |
                 +-> JS references (querySelector, listeners)
```

**Case.** `display: none` removes an element from layout and from the accessibility tree. `visibility: hidden` keeps the box and removes it from hit testing, but the element still occupies space. `opacity: 0` usually keeps both the box and the accessibility node. Three ways to "hide", three different trees.

**Limit.** Virtual DOM, signals, and templates are libraries talking about this tree. They are not a second browser. If you leak listeners or hold detached nodes from JS, the DOM nodes stay in memory even when the user cannot see them.

**Check.**

1. Why can an element exist in the DOM and still have no pixel size?

2. What second tree does a screen reader use, and why is a clickable `div` a problem there?

#### `28e86df0-c98d-4a90-a9e0-98c4fadb6a32`

# Scripts stop the parser

A classic `<script src="app.js">` without `defer` or `async` is parser-blocking. The HTML parser must stop, fetch the script if needed, run it to completion, then continue. The spec does this because the script might call `document.write` or mutate the DOM below the script tag. The parser cannot know until the script finishes.

**Three loading modes.**

| Attribute | Fetch while parsing? | Runs when? | Order |
| --- | --- | --- | --- |
| none | No. Parser waits. | Immediately, before more HTML | Document order |
| `async` | Yes | As soon as it downloads, even mid-parse | Race. No order. |
| `defer` | Yes | After the document is parsed, before `DOMContentLoaded` | Document order |

`type="module"` defaults to deferred. Modules also wait for their imports. A module with `async` can run before parse finishes.

**What "blocking" costs.** While a classic script runs, the parser is not discovering later `<img>`, `<link>`, or `<script>` tags. Discovery is delayed, not just execution. A script in `<head>` without `defer` is the usual reason the browser sits on a white page with an almost empty DOM.

**Inline scripts are not free.** An inline script with no `src` still runs at that point in the parse and can read DOM above it. It cannot see nodes below it, because those tokens do not exist yet.

```text
parser ----[script src, no defer]----> pause
              fetch + run
parser resumes and can finally see the rest of the tags
```

**Case.** Two `defer` scripts run in source order after parse. Two `async` scripts run in download order. If `b.js` calls a function from `a.js`, `async` is a bug even when it "usually" works on a fast laptop.

**Limit.** `defer` does not make the script non-blocking for the first paint of content that the script must create. It only stops the script from blocking parse. If the page is an empty `<div id="root">` until JS runs, defer still leaves a blank page. That blank page is a render problem, covered in the pipeline column.

**Check.**

1. Why can `async` break a page that works with `defer`?

2. A script is at the end of `<body>` with no attribute. What has the parser already done before it runs?

#### `ff53f9e8-3291-4f79-8e3d-def862111fcc`

# Tree construction repairs the document

Tree construction consumes tokens and maintains a stack of open elements. The stack is the current path from the root to the element being filled. A start tag pushes. An end tag pops. Character tokens become text nodes under the current element.

**The document is not only your tags.** Before your first tag, the builder creates a `Document`, then an `html` element, then `head`. If you omit `body`, the parser inserts one when it sees body content. That is why `document.documentElement` and `document.body` exist even when the file looks incomplete.

**Adoption agency and implied end tags.** Some end tags are optional. A `</p>` is often implied when the next block starts. `<li>` closes the previous `<li>`. Table tags are worse: a `<td>` seen outside a table does not become a child of whatever you were in. The parser switches insertion mode, fosters misplaced content, and builds a table structure the source did not literally contain.

**`document.write`**** is the trap.** While the parser is running, script can inject more bytes into the same stream. Those bytes are tokenized as if they had been in the file at that point. After the parser has finished, `document.write` wipes the document and starts a new parse. Same method, two meanings. That is why it is hostile to streaming and to frameworks.

```text
stack of open elements
  html
    body
      p          <- current node
token </div>     <- may not match the stack
tree builder     <- implies </p>, maybe ignores the </div>, maybe closes up to body
```

**Case.** `<b><i>text</b> more</i>` is overlapping markup. HTML does not keep overlapping elements. The builder closes `i`, closes `b`, then reopens `i` so "more" is still italic. The DOM is a tree. The source was not.

**Limit.** DevTools shows the repaired DOM, not your source. When a selector "does not match", compare the Elements panel with the file before you blame CSS.

**Check.**

1. Why does the Elements panel show a `<tbody>` you never wrote?

2. What does the stack of open elements represent at the moment a token arrives?

#### `69263a80-7591-437e-bad7-d5991acc7c59`

# From bytes to tokens

The parser does not read "HTML". It reads a byte stream, picks an encoding, then runs a tokenizer. A token is one small fact: start tag, end tag, text, comment, or doctype.

**Why encoding comes first.** Bytes are not characters. The parser looks for a byte order mark, then a `Content-Type` charset, then a `<meta charset>` near the start of the file. If it guesses wrong and later finds a different charset, it may throw away the tokens and start again. That is why charset belongs in the HTTP header or in the first 1024 bytes, not at the bottom of `<head>`.

**The tokenizer is a state machine.** It starts in the data state. `<` moves it to tag-open. A letter starts a tag name. `>` emits a start-tag token and returns to data. Text between tags is character tokens. The HTML spec lists dozens of states because real pages are messy: unquoted attributes, comments, `<script>` bodies that must not be parsed as tags.

**One rule that surprises backend people.** The tokenizer does not build the tree. It only emits tokens. A second machine, tree construction, consumes those tokens. The two run together, but they are different jobs. You can have valid tokens and a tree the author did not write, because the tree builder repairs bad nesting.

```text
bytes
  -> decode (encoding)
  -> tokenizer states
  -> tokens: StartTag, EndTag, Character, Comment, Doctype
  -> tree construction (next card)
```

**Case.** This input is illegal as XML and normal as HTML:

```html
<p>Hello
<br>
<div>World
```

The tokenizer still emits a start tag for `p`, text, a start tag for `br`, a start tag for `div`, and text. It does not fail. Recovery is part of the language.

**Limit.** Do not memorize every tokenizer state. Know that parsing is streaming, stateful, and required to recover. A "strict HTML parser" in a linter is not the browser.

**Check.**

1. Why can a charset declared at the end of a 2 MB file fail to apply to the bytes already tokenized?

2. What is the difference between a token and a DOM node?
