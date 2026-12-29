# Hot, Warm or Pilot Light: what you pay when DR is idle

Compare the Hot, Warm and Pilot Light disaster recovery patterns with RackWare RMM on IBM Cloud by what you pay while idle and how long recovery takes.

Disaster recovery spends almost all of its life doing nothing. The question that
sets your bill is not what happens during a failover. It is what you are paying for
during the years when there is no disaster.

With RackWare RMM on IBM Cloud that question has three answers. This post is for
whoever has to justify the steady-state cost, and it assumes you have read the
[first post in this series](01-how-rackware-works.md) on how RackWare replicates.

## Terms used in this post

- **RMM (RackWare Management Module):** the server that runs RackWare's copying and recovery jobs.
- **Hot, Warm and Pilot Light:** the three states a recovery target can be in while nothing is wrong. Hot runs and is kept current. Warm is built and switched off. Pilot Light does not exist until failover.
- **Assign:** Stage 2 of a RackWare sync, which writes the replicated copy onto a target.
- **ZFS volume:** the block storage attached to the RMM that holds the copy of each protected server.
- **RTO:** the recovery time objective, how long recovery takes.

## Four patterns, before any product

- **Hot.** A full-size copy of the VM runs in the DR site all the time, and its
  data is kept current. Fastest recovery, highest cost.
- **Warm.** A smaller copy of the VM runs in the DR site, or a full copy exists
  there but is switched off. At failover, you scale it up or power it on. The focus
  is on minimizing compute cost.
- **Pilot Light.** The VM's data is replicated and kept current, but no VM exists
  in the DR site. The VMs are built at failover.
- **Cold.** Only backups exist. You build the VMs and restore the backups at
  failover. Slowest recovery, lowest cost.

The pattern does not set the RPO. How the data is copied does: continuous
replication, a schedule, or a backup. With RackWare it is the sync schedule.

## The three target states

![The DR region holds the RackWare RMM Server and its ZFS Capture Storage in every pattern. A Hot target runs and is kept current. A Warm target is built and switched off. A Pilot Light target does not exist until failover.](images/02-hot-warm-pilot-light.drawio.svg)

[Download the editable diagram (draw.io SVG)](images/02-hot-warm-pilot-light.drawio.svg).

Bold items exist before a disaster. Grey items are created only at failover.

1. The RMM Server and its ZFS Capture Storage run in every pattern.
2. Hot and Warm targets exist in steady state. The Hot target runs and the Warm target is switched off.


| | **Pilot Light** | **Warm (switched off)** | **Hot** |
|---|---|---|---|
| RackWare's name | Dynamically Provisioned | Pre-provisioned, stopped | Pre-provisioned, running |
| Target exists? | No | Yes, powered off | Yes, running |
| Who switches it on at failover? | RackWare, after it builds it | Your runbook, before the failover | Nobody; it is running |
| Steady-state compute | None | None | Full |
| Steady-state storage | RMM only | Full | Full |
| Recovery time | Longest | Middle | Shortest |

What separates them is how much has to happen at failover before the workload is in
service.

**If you want the short answer: choose Warm only where your runbook will switch the
target on before the failover.** RackWare will not do it. Where you cannot promise
that step, the choice is Hot or Pilot Light. Reserve Hot for the few systems where
minutes genuinely cost money, and Pilot Light for the tail you could live without
for an afternoon.

**Pilot Light.** No target exists. At failover RackWare provisions it, applies the
staged image and boots it. You pay for the RMM server — 4 vCPU, 32 GB RAM and a ZFS
volume — and nothing else. One RMM of that size protects up to 33 workloads at a
four-hour RPO, or about 20 at an hour.

**Warm.** The target exists but is switched off. RackWare cannot switch it on. On
RMM 7.7.4.19 it has no power control for an OpenShift virtual machine or a VPC
virtual server, and a failover onto a stopped target does not run. So your runbook
starts the target first. Starting our test Linux machine on OpenShift took about a minute. Then
failover skips provisioning: apply the final delta, application starts. RackWare
characterizes this as roughly a server reboot plus the final apply. If nothing can
start the target, you have to keep it running, and it then costs the same compute as
Hot.

Warm has a second form: a smaller copy that runs all the time and is scaled up at
failover. We did not test that form with RackWare.

**Hot.** The target runs continuously. Failover applies the final delta. No provisioning:
RackWare reboots the target into its own boot environment, writes the delta, and boots it back.

## There is no single RTO for a RackWare design

Be suspicious of any proposal that gives you one number.

### The final delta size moves it

A workload with a high change rate carries more data to apply at the moment of
failover. Two servers in the same Warm pattern can recover at very different speeds
for this reason alone.

### RackWare's checks are necessary, not sufficient

At the end of an Assign, RMM verifies three things: the machine boots, it has
network on the configured interfaces, and it accepts the same SSH credentials as the
source.

None of that tells you the database is accepting connections, the web tier is
serving, or the scheduled jobs are running.

**The RTO clock stops when someone declares DR active, not when RackWare goes
green.** Write down per workload what has to be true before that declaration, and
name the role that makes it. Without that, the RTO is unmeasurable.

## Tier the estate rather than choosing once

- **Hot** for the few systems where minutes matter and the business has agreed to
  pay for idle compute.
- **Warm** for business-critical systems, where your runbook will start the
  target before the failover. Most of the recovery speed and none of the running
  compute, for one step you own.
- **Pilot Light** for anything survivable for a few hours.

Expect a small Hot tier and a long Pilot Light tail. The size of the Warm tier
depends on whether your runbook can switch its targets on. If a proposal puts everything in Hot, ask what the business agreed to and what
the annual cost of that idle capacity is.

## Pilot Light depends on automation that only runs on your worst day

Pilot Light works only if RackWare can build the target when the time comes. On IBM
Cloud VPC it does, provisioning virtual server instances at Assign time. RackWare lists the same for
Red Hat OpenShift Virtualization from RMM 7.7, but on IBM Cloud with RMM 7.7.4.19 it
is blocked by defects, pending fixes. The
[architecture overview](../reference-architecture-rackware-dr.md#virt-sol-rackware-dr-target-state)
has the detail.

Relying on RackWare to build the target creates a risk Hot does not have. The provisioning step runs
for the first time during an actual disaster unless you deliberately rehearse it.

The OpenShift path also shows how a small omission can stop a recovery. Autoprovisioning Linux machines into OpenShift
Virtualization needs a 765 MB rescue ISO sitting in `/opt/iso/` on the RMM server.
The installer offers to fetch it and **defaults to no**. Say no, or inherit a server
from someone who did, and nothing at all goes wrong — until the day you fail over,
when the provisioning step cannot find a file nobody knew it needed.

Rehearse it, and rehearse it again after any change to quotas, images, subnets or
IAM policy.

## What RackWare will not do, whatever you pay

There is a colder pattern than Pilot Light that people ask for: Cold. Only backups exist,
in object storage, everything is built at failover, and almost nothing is spent in
between.

RackWare does not do that. The replicated image lives on the RMM server's ZFS
volumes, not in object storage. Object-storage-backed DR is a different tool
alongside RackWare, not a RackWare setting.

If a vendor tells you otherwise, ask where the bytes are.

One more operational limit worth knowing before you plan a long shutdown: the RMM
license expires if the server is powered off for more than 8 days.

The DR-side network also has to exist in steady state. RackWare recovers workloads
into a place. It does not build the place.

## Summary

Four steps, in order:

1. **Sort workloads by how long the business can genuinely do without them** — not
   by how important they feel.
2. **Map those tiers to the three states.** Expect a small Hot tier and a long Pilot
   Light tail.
3. **Write the application acceptance criteria per workload, and name who declares
   DR active.** Without it you have no RTO, only a hope.
4. **Cost the steady state, not the failover.** That is the number you pay every
   month for years.

Then rehearse the Pilot Light tier specifically, because it is the one with
machinery that has never run. Rehearse the start step for the Warm tier too, because
RackWare will not do it for you.

## Next steps

- [Plan cross-region DR for Virtual Servers for VPC](03-cross-region-vpc.md) shows what this looks like across two IBM Cloud regions, and what the network has to do.
- [RackWare RMM disaster recovery architecture on IBM Cloud](../reference-architecture-rackware-dr.md#virt-sol-rackware-dr-target-state) describes the three target states in full.
