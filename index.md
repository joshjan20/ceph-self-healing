# Watching Ceph Self-Heal: What Happens When a Node Goes Down

## Why I Did This

When I was first learning AWS S3, I remember reading its famous durability number: 99.999999999%, eleven nines. At the time, I just accepted it as a headline spec and moved on. But the number stuck with me, and I kept wondering: how does a storage system actually *achieve* that? What does "durability" mean mechanically, not just as a marketing claim?

In my [first Ceph hands-on project](https://github.com/joshjan20/ceph-handson), I built a 3-node Ceph cluster from scratch and got the RADOS Gateway (S3-compatible API) working end to end, including several real troubleshooting stories along the way. That project answered "how do I stand one of these up?"

This project answers the question that actually started the whole thing: **what happens when a node fails, and how does the cluster protect data through that?** Rather than trusting the durability number on a page, I wanted to watch the mechanism happen on my own cluster, on purpose.

**If you want the full setup (VM creation, cephadm, bootstrapping, joining hosts, adding OSDs, enabling RGW), see the [first repo](https://github.com/joshjan20/ceph-handson). This one picks up from a working, healthy cluster and focuses entirely on the failure and recovery story.**

---

## Starting Point: A Healthy Cluster

Before simulating anything, I confirmed a clean baseline:
```bash
sudo cephadm shell -- ceph -s
```

![Healthy cluster baseline](images/09-ceph-healthy-final-state.png)
*3 OSDs up, RGW active, all placement groups `active+clean`. This is the "before" state everything else gets compared against.*

Each file stored in this cluster (like `test.txt` in my test bucket) has **3 full copies**, one on each node, by default. That replication is the actual mechanism behind durability claims like S3's, not magic, just synchronized copies spread across separate machines.

---

## Step 1: Take a Node Down on Purpose

I put `ceph-node3` into maintenance mode, cleanly simulating it going offline (a crashed service, a rebooting host, a dead disk):

```bash
sudo cephadm shell -- ceph orch host maintenance enter ceph-node3 --force
```

Then immediately checked cluster status:
```bash
sudo cephadm shell -- ceph -s
```

![Cluster degraded after node3 goes down](images/10-node-failure-degraded.png)
*Ceph correctly detects the outage: `1 osds down`, and reports `Degraded data redundancy: 141/699 objects degraded (20.172%)`. Note it says "degraded," not "lost." That distinction matters: with only 3 nodes, Ceph doesn't fabricate a workaround 3rd copy elsewhere, it accurately reports reduced protection while still serving reads and writes from the 2 remaining copies.*

Here's what that looks like structurally:

```
                ┌─────────────┐
                │  ceph-node1 │  UP  (copy A)
                │  + 10GB OSD │
                └──────┬──────┘
                       │
        ┌──────────────┼──────────────┐
        │                             │
┌───────▼──────┐              ┌───────▼──────┐
│  ceph-node2  │              │  ceph-node3  │
│  UP (copy B) │              │  DOWN   ✗    │
│  + 10GB OSD  │              │  (copy C     │
└──────────────┘              │  unreachable)│
                               └──────────────┘

test.txt: 2 of 3 copies available (node1, node2)
Status: DEGRADED, but still fully readable/writable
No data lost. No new copy created elsewhere (only 3 nodes exist).
```

*With only 3 nodes total, Ceph can't place a replacement 3rd copy anywhere else without breaking its "one copy per host" safety rule, so it simply serves reads/writes from the 2 remaining copies and waits for node3 to come back (or for a 4th node to be added, in a larger cluster).*

---

## Step 2: Prove the Data Is Still Accessible

This is the actual point of the whole exercise: does losing a node actually cost you anything, right now, while it's down?

```bash
aws --profile ceph --endpoint-url http://10.156.0.5:80 s3 ls s3://my-test-bucket-2/
aws --profile ceph --endpoint-url http://10.156.0.5:80 s3 cp s3://my-test-bucket-2/test.txt still-works.txt
cat still-works.txt
```

![Data still accessible during the outage](images/11-data-still-accessible.png)
*List, download, and read all succeeded normally, with 1 of 3 nodes completely offline.*

No errors, no missing data, no manual intervention. The client (in this case, my own terminal using the AWS CLI) never even needed to know a node was down.

---

## Step 3: Bring the Node Back and Watch It Self-Heal

```bash
sudo cephadm shell -- ceph orch host maintenance exit ceph-node3
sudo cephadm shell -- ceph -s
```

![Cluster fully recovered](images/12-node-recovered-healthy.png)
*Back to `HEALTH_OK` within seconds, all 3 OSDs up, degraded PGs resolved back to `active+clean`. Ceph automatically resynced whatever changed while node3 was offline, no manual repair step needed.*

```
                ┌─────────────┐
                │  ceph-node1 │  UP  (copy A)
                │  + 10GB OSD │
                └──────┬──────┘
                       │
        ┌──────────────┼──────────────┐
        │                             │
┌───────▼──────┐              ┌───────▼──────┐
│  ceph-node2  │              │  ceph-node3  │
│  UP (copy B) │              │  UP  ✓       │
│  + 10GB OSD  │              │  (copy C     │
└──────────────┘              │  resynced)   │
                               └──────────────┘

test.txt: 3 of 3 copies available again
Status: HEALTH_OK, fully replicated
```

**"Self-healing" here means something specific and mechanical**, not magic: Ceph's monitors noticed the missing copies, tracked which placement groups were under-replicated, and once node3 rejoined, automatically compared what had changed and copied only the differences back, restoring full replication without a human deciding to do it or triggering it manually.

---

## What This Actually Answered

Going back to the question that started this: I don't know AWS's exact internal engineering behind their eleven-nines durability figure, but I now understand the *mechanism* that kind of number is built on:

- **Synchronous replication** across separate failure domains (a write isn't considered done until multiple copies exist)
- **Honest degraded-state reporting** instead of silently hiding reduced protection
- **Automatic detection and resync** on recovery, with no manual repair step

At AWS's scale, this is done with far more sophistication (erasure coding, more replicas, more failure domains, cross-region redundancy) than my 3 tiny test nodes. I'm not claiming to have reproduced their engineering. But the fundamental idea I watched happen here, on purpose, on my own cluster, is the same one underneath a system running exabytes of data.

That's genuinely more useful to me than the number on the page ever was.

---

*Setup steps and full troubleshooting log for the underlying cluster: [ceph-handson](https://github.com/joshjan20/ceph-handson). Questions or corrections on this one? Open an issue on this repo.*
