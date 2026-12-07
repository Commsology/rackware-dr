# Plan cross-region DR for Virtual Servers for VPC

Plan cross-region disaster recovery for Virtual Servers for VPC with RackWare RMM: where to put the RMM, how to size it and how to handle IP addresses.

If your production workloads already run as Virtual Servers for VPC in one IBM
Cloud region, protecting them in a second region is the most straightforward
RackWare RMM design there is. Both ends are IBM Cloud, so there is no provider
boundary and the services you depend on exist in both places.

Straightforward is not the same as trivial. This post covers the shape of the
design and the three decisions that are expensive to reverse. Sizing figures are
from the RackWare RMM 7.7 Planning, Deployment and Prerequisites guide, version 1.07.

## Terms used in this post

- **RMM (RackWare Management Module):** the server that runs RackWare's copying and recovery jobs.
- **ZFS volume:** the block storage attached to the RMM on which it keeps the Image of each protected server.
- **Network identity mode:** the address the recovered server takes. Inherit Target gives it a new address in the DR region. Keep Origin gives it the source address. Per-interface mix keeps the source address on one interface only.
- **Assign:** Stage 2 of a RackWare sync, which applies the Image to a target. A test Assign does the same against a test target.
- **Wave:** a group of source servers that RackWare schedules together.
- **Transit Gateway:** the IBM Cloud service that connects VPCs in different regions.

## Put the RMM in the DR region

This is the most important single choice, and it is not a preference.

The RMM is your orchestration plane. If it lives in the production region and that
region becomes unreachable, you cannot run the failover it exists to run. Put it
where you will need it and let it reach outward to production during normal
operation.

![Cross-region disaster recovery for Virtual Servers for VPC. Source instances run in the production region. The RackWare RMM server runs in the DR region and connects outward to them over SSH across IBM Cloud Transit Gateway. Recovery instances are created or started in the DR region VPC.](images/03-cross-region-vpc.drawio.svg)

[Download the editable diagram (draw.io SVG)](images/03-cross-region-vpc.drawio.svg).

Bold items are RackWare components that the design creates in the DR region. Grey items already exist in the source environment.

1. The RackWare RMM Server in the DR region.
2. The ZFS Capture Storage that holds the Image.
3. The RMM copies each source over SSH (TCP 22, and TCP 445 for Windows). This is Stage 1.
4. The targets, in the state the target state sets.
5. An Assign applies the Image to a target. This is Stage 2.

*The RMM sits in the DR region and reaches outward to production.*

Connectivity between regions is IBM Cloud Transit Gateway. Where IPsec is mandated,
a pair of VPC VPN gateways works instead. The RMM needs TCP 22 to every source
instance, plus TCP 445 for Windows sources.

## Sizing: storage runs out before CPU

Start from RackWare's published specification: 4 vCPU, 32 GB RAM, a 70 GB boot
volume and a separate ZFS volume for captured images.

How many servers one RMM protects depends on your target RPO, because a shorter RPO
means more cycles in the same hours:

| RPO target | Servers per RMM |
|---|---|
| 1 hour or less | Up to 20 |
| 2 hours | Up to 25 |
| 3 hours | Up to 30 |
| 4 hours | Up to 33 |

**The ZFS volume is sized to total used space across every workload on that RMM**,
not per server. As you approach the top of that table, storage capacity is what you
run out of first — before CPU or memory.

Larger estates scale sideways. There is no ceiling on the solution, only on one RMM.
Work out how many you need from the total workload list and your target RPO.

## Decision 1: what IP does the recovered server have?

**Inherit target identity** is the default. The recovered instance takes a fresh IP
from the DR-region subnet. Simple. At failover you update DNS, applications and
anything with a hard-coded endpoint.

**Keep origin identity** boots the recovered instance with the production IP. It
constrains your routing: the production CIDR must not be advertised between regions
in normal operation, because the same address would then exist in two places.

**Per-interface mix** keeps the production IP on the application NIC and takes a
DR-region IP on management and replication NICs. This is the common warm-standby
pattern and the one people forget exists.

**Start from Inherit Target and make someone justify moving off it.** Keeping the
production address costs you routing complexity for the life of the system, and
most workloads do not need it. [Keeping your IP addresses after failover on IBM Cloud VPC](05-keeping-your-ip.md) covers the ones that do.

If you need either of the last two, [Keeping your IP addresses after failover on IBM Cloud VPC](05-keeping-your-ip.md) is entirely about
making them work on VPC.

## Decision 2: what crosses between regions?

Your answer to decision 1 drives prefix advertisement:

| Network identity mode | What is advertised cross-region |
|---|---|
| Inherit target | The production application CIDR may be advertised. No collision — the target uses its own address. |
| Keep origin | The production CIDR must **not** be advertised in steady state. It becomes routable on the DR side only at failover. |
| Per-interface mix | Per interface. Each follows the rule for the address it owns. |

The replication CIDRs are advertised between regions in every design. The RMM has to
reach the source servers.

## Decision 3: who builds the supporting services?

DNS, Active Directory, key management, licensing and monitoring must be present and
correct in the DR region before you rely on it.

Both ends being IBM Cloud makes this easier than a hybrid design. IAM, Key Protect
and Monitoring are regional instances of the same services. Domain controllers in
the DR VPC replicate from production over Transit Gateway.

Easier still means someone has to build it, and it is not in the product.

## Testing without disturbing production

A test failover runs an Assign against an instance on a separate test subnet in the
DR VPC. That subnet can re-use the production CIDR because it is declared local to
the DR VPC and never advertised across Transit Gateway. Testers reach it through a
dedicated bastion.

### A test Assign does not pause the rest of the Wave

That is what you want. It also means a large test and a busy replication window can
contend for storage I/O on the RMM. Schedule accordingly.

### A test instance will join your production domain if you let it

Build the isolation before the first test. This is the most common way a DR test
turns into an incident — and nobody books a DR rehearsal expecting to spend the
afternoon cleaning up Active Directory.

## The number to validate before you commit

The design assumes production instances tolerate the sync. RackWare states CPU
consumption of **50 to 90% on the source** during sync windows. That figure is the vendor's. A 7.7.4.19 proof of concept
saw a Linux OpenShift source use about one core during a sync.

That is not a lightweight background task, and schedule sync windows with that cost in mind. Measure it on a representative workload before you put an RPO in
front of anyone.

## Summary

Before this design goes further:

1. **Confirm the RMM is in the DR region.** If a proposal puts it in production,
   that is the first thing to fix.
2. **Size the ZFS volume from total used space**, and plan a second RMM before you
   reach 33 servers.
3. **Choose the network identity mode now.** It drives routing, testing and the
   failover runbook, and changing it later is expensive.
4. **Measure source CPU during a sync** on a real workload.

## Next steps

- [Keeping your IP addresses after failover on IBM Cloud VPC](05-keeping-your-ip.md) covers what to do when the application cannot cope with changing its IP address.
- [Cross-region VPC DR for virtual servers with RackWare RMM](../reference-architectures/reference-architecture-vsi-dr-rackware.md) is the full design.
