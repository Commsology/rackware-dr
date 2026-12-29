# DR first, migrate later: IBM Cloud in a VMware exit

Use IBM Cloud VPC as a disaster recovery target for VMware workloads with RackWare RMM now, and migrate each workload later without a gap in protection.

If your DR product needs VMware at both ends, every workload you move off VMware is
a workload that loses its protection. A VMware exit takes quarters, sometimes years.
That is a long time to run critical systems with a gap in the recovery plan.

There is a pattern that closes the gap, and the useful part is that it reverses the
usual order. This post is for architects planning a VMware exit onto IBM Cloud who
need protection throughout, not just at the end.

## Terms used in this post

- **RMM (RackWare Management Module):** the server that runs RackWare's copying and recovery jobs.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS storage.
- **Stage 1 and Stage 2 (Assign):** Stage 1 copies changed data from the source into the Image. Stage 2 writes the Image onto a target.
- **Direct Link:** the IBM Cloud service that connects an on-premises network to IBM Cloud over a private link.
- **RPO:** the recovery point objective, the amount of recent data you can lose.

## Protect first, move second

Instead of migrating and then rebuilding DR, set up DR into IBM Cloud VPC while
everything is still on VMware. From day one you have:

- Recovery into IBM Cloud VPC on demand
- Fallback to VMware, because production has not moved
- No application changes and no cutover

You have committed to nothing. You have added a recovery target.

When you are ready, workloads migrate in waves into the environment you have already
been replicating to and testing against for months. The landing zone is not new. The
networking is proven. The DR runbook exists.

Each wave stays reversible until you decide otherwise.

The proof of concept behind the measured points in this series (RMM 7.7.4.19) did
not test a VMware source or any source outside IBM Cloud, and it did not test
failback to an external source. Test this pattern on your own estate before you rely
on it.

## Why the replication method is what makes this possible

RackWare RMM replicates the file system inside the guest operating system over an
encrypted SSH connection. No vCenter APIs, no ESXi credentials, no appliance on each
host.

Two consequences matter here.

**The target does not have to be VMware.** That is the whole point. Your recovery
target is IBM Cloud VPC with no VMware in it.

**Direction is not fixed.** You can protect on-premises VMware into IBM Cloud and
replicate back the other way. The exit runs on your timetable.

![Disaster recovery from an on-premises VMware environment into IBM Cloud VPC. Source virtual machines run on vSphere on-premises. The RackWare RMM server runs as a virtual server instance in IBM Cloud VPC and connects outward to each source guest over SSH, across Direct Link or a site-to-site VPN.](images/04-on-prem-to-vpc.drawio.svg)

[Download the editable diagram (draw.io SVG)](images/04-on-prem-to-vpc.drawio.svg).

Bold items are RackWare components that the design creates in the DR region. Grey items already exist in the source environment.

1. The RackWare RMM Server in the DR region.
2. The ZFS Capture Storage that holds the Image.
3. The RMM copies each source over SSH (TCP 22, and TCP 445 for Windows). This is Stage 1.
4. The targets, in the state the target state sets.
5. An Assign applies the Image to a target. This is Stage 2.

*Replication reaches into the guest operating system, not the hypervisor.*

## What the design needs

**Connectivity.** IBM Cloud Direct Link 2.0 for production volumes, because of
bandwidth, latency and stability. A site-to-site VPN suits smaller estates or a
proof of concept. RackWare's documented guidance is at least 100 Mbit/s of stable
capacity available to the RMM. Stability matters more than peak throughput — a fast
but erratic link interrupts long sync cycles.

**Firewalls.** The RMM needs inbound SSH to each source machine, plus TCP 445 for
Windows. Most on-premises firewalls will not permit that directly from a cloud
address, so the design usually places a bridge server on the source side to relay on
the RMM's behalf.

**The RMM in IBM Cloud, not on-premises.** Failover that depends on a server in the
datacenter you have just lost is not failover. There is no second option here worth
weighing — put it in the cloud.

### What you do not need, and why approvals get easier

No vCenter credentials. No ESXi access. No VMware-administrator privilege.

From the vSphere team's point of view the only visible effect is more I/O and
network traffic from the protected machines. That tends to shorten the security
review considerably.

## The WAN sets your real RPO, not the sizing table

RackWare's published sizing assumes enough bandwidth. Over a wide-area link,
bandwidth is the thing you do not have.

Plan capacity against the **aggregate change rate** of the protected machines, not
their total size. Total size tells you how long the first sync takes. Change rate
tells you whether you can keep up afterwards.

Two numbers to hold on to. RackWare's documented floor is **100 Mbit/s of stable
capacity** available to the replication server. And the sync is not free on the
source: RackWare states **50 to 90% CPU** on the protected machine during a sync
window. That is the vendor's figure; a Linux OpenShift source in the proof of concept
used about one core. It changes when you are allowed to schedule.

### The first sync may need physical disks

For very large estates RackWare documents a disk transport option: capture locally
at the source end, ship the disks, then continue with deltas over the network.

It needs deliberate planning and is not the standard path. It is better to know it
exists before you discover your initial sync will take three weeks.

The arithmetic is unforgiving. At the documented 100 Mbit/s floor, a 20 TB estate
takes about 19 days to seed — if the link is yours alone and never wobbles. Nobody
finds this out at planning time. They find it out in week two.

## Where the workloads land

IBM Cloud gives you two destinations, and you need not pick one for everything:

- Virtual Servers for VPC, for workloads that are fine as infrastructure
- Red Hat OpenShift Virtualization, where you want virtual machines managed
  alongside container workloads on one platform

The DR-first pattern applies to both, with one limit: on IBM Cloud with RMM
7.7.4.19, RackWare cannot yet create the OpenShift virtual machine at failover, so
build that target in advance.

## What projects underestimate

**The supporting services.** RackWare replicates the workload's operating system. It
does not replicate DNS, Active Directory, key management, license servers or
monitoring. In a hybrid design there is a real boundary between on-premises and
cloud, and every one of those has to be reachable and correct on the cloud side
before you rely on it. Domain controllers in the cloud must replicate from
on-premises over your Direct Link or tunnel.

That is a project in itself, and it is the one most often found late.

## Summary

A reasonable first step: protect a small group of representative workloads into IBM
Cloud VPC and run a real failover test. Measure what you get rather than what a
table says you get.

Three things to settle before you start:

1. **Who owns the supporting services build** — DNS, Active Directory, key
   management — on the cloud side.
2. **What your aggregate change rate is**, because that, not total size, decides
   whether the WAN can keep up.
3. **Whether the first sync fits in the window you have**, or needs the disk
   transport route.

Do that and you end with a DR capability you did not have, a landing zone you have
proven, and a migration that has already had its rehearsal. If the exit then takes
another eighteen months, you are protected for all of them.

## Next steps

- [DR from on-premises VMware to IBM Cloud VPC](../reference-architecture-vsi-dr-rackware-vmware.md) is the full design for this pattern.
- [Keeping your IP addresses after failover on IBM Cloud VPC](05-keeping-your-ip.md) covers the case where recovered servers must keep their addresses.
