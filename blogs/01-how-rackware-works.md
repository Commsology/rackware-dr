# How RackWare RMM protects any workload on IBM Cloud

Learn how RackWare RMM replicates any workload to IBM Cloud in two stages, and what that means for recovery point, consistency and what stays behind.

Most disaster recovery products need the same platform at both ends. They protect
VMware with VMware, or they protect one cloud provider's instances inside that same
provider.

That is fine until you start moving. If you are exiting VMware, consolidating a
datacenter, or protecting an estate that still has physical servers in it, a
same-platform DR product turns every migration wave into a workload that loses its
protection.

RackWare Management Module (RMM) is built for that situation. This post is for
architects and infrastructure engineers who know VMware DR well and want to
understand how RackWare differs before evaluating it. It describes RackWare RMM 7.7.
The RPO ranges are RackWare's guidance, given in conversation and not in a RackWare
manual, and the post says so where it quotes them. The measured points come from a proof of concept on RMM 7.7.4.19 with OpenShift Virtualization sources. It did not test a VPC, VMware or other external source.

## Terms used in this post

- **RMM (RackWare Management Module):** the server that runs RackWare. It holds the configuration, the sync engine and the CLI.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS storage.
- **Stage 1:** the capture. The RMM copies changed bytes from the source into the Image on a schedule.
- **Stage 2 (Assign):** the write. The RMM applies the Image to a target.
- **Store-and-Forward:** the default DR data flow, in which Stage 1 fills the Image and Stage 2 later applies it. **Direct Assign** syncs the source to the target once, with no Image.
- **Wave:** a group of source servers that RackWare schedules together.
- **RWSync and TNG:** RackWare's two sync engines. RWSync is the default and needs no agent. TNG installs a change tracker on the source and is a beta feature.
- **LVM snapshot and VSS:** the snapshot methods RackWare uses to read a stable copy of a source, LVM on Linux and the Volume Shadow Copy Service on Windows.
- **RPO:** the recovery point objective, the amount of recent data you can lose.

## One design decision explains the rest

RackWare replicates the file system inside the guest operating system. It does not call vCenter. It does not need ESXi credentials. It does not place a
replication appliance on each hypervisor host. It opens an encrypted SSH connection
to the server and copies the file system.

Everything else follows from that:

- The source platform stops mattering. VMware, Hyper-V, KVM, bare metal and
  instances in another cloud all look identical, because all of them have a guest OS
  with a file system.
- It is agentless by default. On Linux you add an SSH key. On Windows you install a
  small package for SSH and VSS support.
- The target need not match the source. Protect a physical server, recover it as a
  virtual server instance.
- Replication is periodic, not continuous. That is the trade-off, and the section "Your RPO is set by the slower of the two stages" covers it.

## Your existing vocabulary, translated

If you run Zerto or Site Recovery Manager, this is the fastest way in.

| What you call it now | RackWare's name | What is different |
|---|---|---|
| Virtual Protection Group, Protection Group | **Wave** | A scheduling and grouping unit. Not a write-ordered consistency boundary. |
| Continuous block replication | **Periodic file-level sync** | RPO comes from your schedule, not a journal. |
| Journal with point-in-time rewind | **Image versions**, under a retention policy | Not a continuous journal. One version for each Stage 1 sync, as many as the policy keeps. A failover group always recovers the newest. |
| Per-host replication appliance | *No equivalent* | One central RMM server. Nothing on your hosts. |
| Non-disruptive test from a journal | **Validation after Assign** | Testing means applying an image to a target and checking it. |
| Reverse protection | **Failback** | Supported, configured more explicitly. |

### A Wave does not guarantee write ordering

This is the row that catches people, so it is worth stating on its own.

A Wave groups servers so they replicate and fail over together. It does **not**
keep writes ordered across those servers. If you have a multi-tier application that
needs the database consistent with the application tier at the same instant, a Wave
will not give you that. Design for it explicitly.

## How a replication cycle runs

The DR data flow RackWare documents is **Store-and-Forward**, in two stages.

**Stage 1** moves changes from the source to the RMM server. The source takes a
file-system snapshot — LVM on Linux, VSS on Windows — so the live file system keeps
changing while the copy runs. The sync engine finds what changed, and only those
bytes cross the network. They are applied in place to a single coherent **Image** on
the RMM's ZFS storage.

**Stage 2**, the **Assign**, applies that Image to the target.

![Stage 1 copies changed bytes from the source file system into a single Image held on the RackWare RMM server's ZFS storage. Stage 2, the Assign, applies that Image to the recovery target. The two stages run on separate schedules.](images/01-stage1-stage2.drawio.svg)

[Download the editable diagram (draw.io SVG)](images/01-stage1-stage2.drawio.svg).

Bold items are the Store-and-Forward path, which is the default for DR. The dashed line is Direct Assign.

1. Stage 1: a scheduled capture copies changed bytes from the source to the RMM.
2. The Image on ZFS Capture Storage is one coherent copy of the source file system.
3. Stage 2: an Assign applies the Image to the target.
4. The target receives the Assign. Direct Assign skips the Image and syncs once from source to target.

*Stage 1 captures changes into the Image on the RMM. Stage 2 applies the Image to the target. Each runs on its own schedule.*

### Your RPO is set by the slower of the two stages

The stages run on independent schedules. Tuning Stage 1 alone does not improve your
recovery point if Stage 2 is the constraint. This is the sentence to remember when
sizing a design or reading a proposal.

### Snapshots give file-system consistency, not application consistency

The LVM or VSS snapshot captures the files on disk at a coherent moment. That is
file-system consistency.

A database that is mid-write when the snapshot runs is captured crash-consistent,
and recovers as though from a power cut. If a workload needs better, pause it for
the snapshot with a RackWare plugin, which runs a freeze script just before the
snapshot and a thaw script just after. The plugin is not a DR policy hook. You write
the pause for each workload; nothing is automatic. The
[architecture overview](../reference-architecture-rackware-dr.md#virt-sol-rackware-dr-app-consistent)
says how, and what behaves differently on Windows.

## RPO depends on which sync engine you pick

RackWare's guidance, given in conversation and not in a RackWare manual:

- **RWSync** — the default, fully agentless. Typical RPO **30 to 60 minutes**. It
  re-scans the source snapshot each cycle to find changes.
- **TNG** — an agent keeps a running list of changed paths, so the cycle reads the
  list instead of re-scanning. Typical RPO **10 to 15 minutes**. RackWare classes TNG
  as beta.

A RackWare 7.7.4.19 proof of concept found three limits. A DR policy could not turn
TNG on; it ran only from a manual loop. On Windows, TNG made syncs
faster, but a version made by a TNG sync can hold registry hives that Windows cannot
bring up to date, so recover Windows from a version made without TNG. On Linux, the
TNG tracker ships for el6 and el7 kernels only, and no TNG delta sync worked on
Oracle Linux 7.9. The [architecture overview](../reference-architecture-rackware-dr.md#virt-sol-rackware-dr-sync-engine)
has the detail.

### Where RackWare is the wrong tool

If you need sub-minute RPO, or the ability to rewind to an arbitrary point in time,
this is not the product. Establish that in week one of an evaluation rather than
month two.

## What RackWare will not bring with it

RackWare replicates your workload's operating system state. It does **not**
replicate the services that workload needs at runtime:

- DNS
- Identity, usually Active Directory
- Key management, where disks use externally supplied keys
- License servers
- Monitoring and logging

Each has to exist, be reachable and be correct on the DR side before you need it. A
server that boots perfectly and then cannot authenticate has not been recovered.

### Active Directory is the most common way a DR test causes an incident

A test instance that boots into a routable subnet will register itself against your
production domain, and someone will spend a day cleaning up. Build the isolation
before the first test, not after it.

## Summary

Check three things before you take a RackWare design further:

1. **Can you live with 30 to 60 minutes of data loss**, or 10 to 15 with TNG (which a DR policy could not turn on in 7.7.4.19)? If not, stop here.
2. **Which of your applications need write ordering across servers?** Those need
   design work a Wave will not do for you.
3. **Who is building DNS, Active Directory and key management on the DR side?**
   That work is not in the product, and it is usually found late.

## Next steps

- [Hot, Warm or Pilot Light: what you pay when DR is idle](02-hot-warm-pilot-light.md) covers the choice that sets most of your DR bill: whether the recovery target runs, sits switched off, or does not exist until you need it.
- [RackWare RMM disaster recovery architecture on IBM Cloud](../reference-architecture-rackware-dr.md) is the full design.

---

*RackWare RMM is available in the IBM Cloud catalog.*
