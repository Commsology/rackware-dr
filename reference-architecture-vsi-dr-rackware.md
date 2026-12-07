---

copyright:
  years: 2025, [{CURRENT_YEAR}]
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: Disaster Recovery, DR, RackWare, RMM, VSI, VPC, virtual servers, replication, cross-region, RPO, RTO

subcollection: virtualization-solutions

authors:
- name: Neil Taylor

production: false

---

{{site.data.keyword.attribute-definition-list}}

# Cross-region VPC DR for virtual servers with RackWare RMM
{: #virt-sol-vpc-vsi-dr-rackware-architecture}

Design cross-region disaster recovery between two IBM Cloud VPC regions with RackWare RMM, including RMM placement, routing, prefix advertisement and sizing.
{: shortdesc}

This document covers the cross-region VPC-to-VPC RackWare disaster recovery scenario where production workloads run as {{site.data.keyword.vsi_is_full}} in one {{site.data.keyword.cloud_notm}} region, and protected recovery instances are provisioned or staged in a second {{site.data.keyword.cloud_notm}} region within the same account. The cross-cutting framework is in the [RackWare DR architecture overview](reference-architecture-rackware-dr.md).

## Architecture overview
{: #virt-sol-vpc-vsi-dr-rackware-diagram}

The following diagram shows the high-level cross-region VPC-to-VPC disaster recovery architecture using RackWare RMM.

![Cross-region VPC-to-VPC disaster recovery with RackWare RMM](../images/vpc-vsi-dr-rackware/rackware-dr-high-level.drawio.svg "Cross-region VPC-to-VPC disaster recovery with RackWare RMM")
{: caption="Figure 1. Cross-region VPC-to-VPC disaster recovery with RackWare RMM" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/vpc-vsi-dr-rackware/rackware-dr-high-level.drawio.svg).

Bold items are RackWare components that the design creates in the DR region. Grey items already exist in the source environment.

1. The RackWare RMM Server in the DR region.
2. The ZFS Capture Storage that holds the Image.
3. The RMM copies each source over SSH (TCP 22, and TCP 445 for Windows). This is Stage 1.
4. The targets, in the state the target state sets.
5. An Assign applies the Image to a target. This is Stage 2.

The RMM is deployed as a virtual server instance in the DR-region VPC. It maintains the Configuration Management Data Base (CMDB) of protected workloads and, depending on the architectural decisions described in the [architecture overview](reference-architecture-rackware-dr.md), may also hold captured Images on attached ZFS storage.

The RMM connects to source servers in the production region over an encrypted SSH tunnel and replicates at the file system level.

Network connectivity between the production and DR VPCs is provided by {{site.data.keyword.cloud_notm}} Transit Gateway. Site-to-site VPN between VPC VPN gateways is a supported alternative where IPsec encryption is mandated or the VPCs sit in account boundaries that Transit Gateway cannot span.

Source and Target subnets must be isolated under Keep Origin or Per-interface-mix network identity. Isolation prevents CIDR overlaps that would occur with the same IP live on both sides.

## Terms used in this page
{: #virt-sol-vpc-vsi-dr-rackware-terms}

- **RMM (RackWare Management Module):** the server that runs RackWare. It holds the configuration, the sync engine and the CLI.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS Capture Storage. Each Stage 1 sync adds a version of it.
- **Stage 1 and Stage 2 (Assign):** Stage 1 copies changed data from the source into the Image. Stage 2 writes the Image onto a target. They run on separate schedules.
- **Store-and-Forward:** the default DR data flow. Stage 1 fills the Image on the RMM, and Stage 2 later applies the Image to the target. **Direct Assign** syncs the source to the target once, with no Image.
- **Hot, Warm and Pilot Light:** the three states a target can be in while nothing is wrong. Hot runs and is kept current. Warm is built and switched off. Pilot Light does not exist until failover. The RackWare names are Pre-provisioned-running, Pre-provisioned-stopped and Dynamically Provisioned.
- **Network identity:** the address the target takes when it boots from the Image. The modes are Inherit Target (a new address in the DR subnet), Keep Origin (the source address), Per-interface mix and Configure specific.
- **Transit Gateway:** the IBM Cloud service that connects VPCs in the same or different regions. It advertises the address prefixes of each connected VPC to the others.

## When to use this architecture
{: #virt-sol-vpc-vsi-dr-rackware-applicability}

### Use this architecture when
{: #virt-sol-vpc-vsi-dr-rackware-applicability-fit}

* RPO of 15 minutes or longer is acceptable, validated against the data change rate of the protected workload. See [RackWare sizing in the architecture overview](reference-architecture-rackware-dr.md) for measured cycle times before committing to an RPO target. Measured in the proof of concept (RMM 7.7.4.19, Linux OpenShift source): a sync cost 21 s plus 24 s per GB changed on a 23 GB machine, and a 5-minute schedule held for 13 cycles. On a 253 GB machine the fixed part was larger: 3 min 38 s for a 1% change.
* RTO of hours is acceptable for a Dynamically Provisioned target; minutes-to-hour is acceptable for a Pre-provisioned target. See [Target state](#virt-sol-vpc-vsi-dr-rackware-deployment-options).
* Source server OS are listed in the RMM Prerequisites documentation.
* The source environment permits SSH access from the RMM (or a Bridge Server proxying on its behalf), and TNG agent installation where TNG is selected.
* DR-region equivalents of production-region services (DNS, Active Directory, KMS, monitoring, and the orchestration plane itself) can be stood up before the architecture is relied on for a real outage. See [DR-region supporting services in the architecture overview](reference-architecture-rackware-dr.md).

### Do not use this architecture if
{: #virt-sol-vpc-vsi-dr-rackware-applicability-disqualifiers}

* The workload requires sub-minute RPO through continuous block-level replication. RackWare's architecture is periodic file-level sync. Consider a continuous-replication DR option.
* The workload requires point-in-time rewind through a continuous journal (typical of CDP-style tooling). RackWare keeps Image versions, one for each Stage 1 sync, as many as a retention policy allows, not a continuous journal (see Terminology in the [architecture overview](reference-architecture-rackware-dr.md)).
* The workload is a clustered database with shared-storage architecture (Oracle RAC with ASM, for example). Application-consistent replication for clustered databases is not directly supported and requires application-native replication (Data Guard or equivalent) alongside RackWare for the non-clustered portion.
* The DR pattern you need is Cold, including its on-demand variant. See the [DR patterns](#virt-sol-vpc-vsi-dr-rackware-patterns) table for what this architecture does support.

## DR patterns
{: #virt-sol-vpc-vsi-dr-rackware-patterns}

Disaster-recovery designs are commonly described using four patterns that detail how much exists in the DR region in steady state, from Hot (a full-size copy running) to Cold (only backups). The pattern does not set the RPO; how the data is copied does (continuous replication, a schedule, or a backup). This architecture supports Hot, Pilot Light, and the switched-off form of Warm, where the operator's runbook starts the target before the failover. Cold, including its on-demand variant, is out of scope.

## Which patterns this architecture supports
{: #virt-sol-vpc-vsi-dr-rackware-pattern-support}

| Pattern | What exists in DR region in steady state | Supported by this architecture |
| -------------- | -------------- | -------------- |
| **Hot** | A full-size copy of the VM runs in the DR site all the time, and its data is kept current. Fastest recovery, highest cost. Here: all target {{site.data.keyword.vsi_is_short}} running continuously; replication active. Failover is a final Assign of any staged delta plus a network-identity switch, with RTO measured in seconds to minutes. | Yes. **Data flow**: Store-and-Forward (RackWare's recommended choice for DR; data is staged on the RMM and applied at failover). Direct Assign is technically compatible, but RackWare positions it for migration rather than ongoing DR; see Data flows in the architecture overview. **Target state**: Pre-provisioned, running. |
| **Warm** | A smaller copy of the VM runs in the DR site, or a full copy exists there but is switched off. At failover, you scale it up or power it on. The focus is on minimizing compute cost. Switched-off form, here: all target {{site.data.keyword.vsi_is_short}} provisioned but powered off; replication active. Failover boots the target {{site.data.keyword.vsi_is_short}} and switches network identity, with RTO measured in minutes. **RackWare does not boot it.** Tested with RMM 7.7.4.19 autoprovisioning into VPC, RackWare had no power control for a VPC {{site.data.keyword.vsi_is_short}}, even one it had just created with the linked cloud user (RackWare RMM 7.7.4.19). The operator's runbook, or other automation, must start the target before the failover begins; otherwise it must be kept running, at the same compute cost as Hot. The switched-off form rests only on RackWare having no power control. A full failover onto a VPC server that the operator started by hand was not tested. | Switched-off form: yes, if the operator's runbook starts the target before failover. **Data flow**: Store-and-Forward (required; a powered-off target cannot receive Direct Assign traffic). **Target state**: Pre-provisioned, stopped, and started by the operator before failover. Smaller running form: not tested on RMM 7.7.4.19. |
| **Pilot Light** | The VM's data is replicated and kept current, but no VM exists in the DR site. The VMs are built at failover. Here: no target {{site.data.keyword.vsi_is_short}} exists until failover. Failover provisions target {{site.data.keyword.vsi_is_short}}, applies the staged copy, boots, and switches network identity. RTO grows with disk size, and is measured in hours for a typical server. In the proof of concept (RMM 7.7.4.19, one machine at a time, including creating the server), small machines took 10 min 11 s (10 GB) and 23 min 44 s (13.7 GB). At typical size (OpenShift sources, whole-disk recovery onto a server RackWare created, including creating it): a 256 GB Linux machine took 60 min 10 s on a `bx2-8x32` and 89 min 36 s on a `bx2-2x8`, and a 134 GB Windows machine took 50 min 14 s on a `bx2-8x32`. The copy rate fell with size, to 84 to 88 MB/s on the `bx2-8x32`. | Yes. **Data flow**: Store-and-Forward (required; Dynamically Provisioned needs a staged Image to provision from). **Target state**: Dynamically Provisioned. The RMM Server and ZFS Capture Storage run continuously and hold the staged Image; only target-{{site.data.keyword.vsi_is_short}} compute is provisioned at failover. Tested with RMM 7.7.4.19 autoprovisioning into VPC, from an OpenShift source over a same-region link: 10 min 11 s for a 10 GB Linux machine, and 23 min 44 s for a Windows Server 2022 machine using 13.7 GB, each including creating the server. It needs a lower-case target name; see [the proof-of-concept notes](#virt-sol-vpc-vsi-dr-rackware-vpc-target-notes). |
| **Cold** | Only backups exist. You build the VMs and restore the backups at failover. Slowest recovery, lowest cost. Here: data only, in object storage. No DR-region compute, no orchestration, no replicated Image. VPC and subnets pre-existing. Failover provisions target {{site.data.keyword.vsi_is_short}} and restores data from object storage. RTO measured in hours to days. | No. RackWare RMM does not store replicas in object storage; the replicated Image is held on the RMM Server's ZFS volumes. For object-storage-backed DR, use {{site.data.keyword.cloud_notm}} VPC Backup Service or {{site.data.keyword.cos_full_notm}}; see [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design). |
| **Cold (on-demand variant)** | Nothing in DR region in steady state. Data and the infrastructure blueprint (VPC, subnets, security groups, routing) are reconstructed at failover. RTO measured in hours to days. | No. The DR-region VPC and subnet infrastructure must exist in steady state for this architecture. See [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) for blueprint-based alternatives. |
{: caption="DR patterns and whether this architecture supports them" caption-side="bottom"}

A DR pattern is defined by the Data flow and Target state decisions together. The other architectural decisions (Network identity, DR-region supporting services) and the remaining configuration inputs (sync engine, network topology) are orthogonal to the pattern and can be chosen independently within any of the supported patterns. See the [deployment options in the architecture overview](reference-architecture-rackware-dr.md).

## Source environment requirements
{: #virt-sol-vpc-vsi-dr-rackware-source-requirements}

Before onboarding source workloads to this architecture, confirm the following preconditions in the production region:

* Production-region {{site.data.keyword.cloud_notm}} VPC {{site.data.keyword.vsi_is_short}} are running a supported guest OS as listed in RackWare's [RMM Prerequisites and Operational Requirements](https://rackware.freshdesk.com/){: external}.
* The RMM's SSH key is installed in `authorized_keys` for the replication user on each Linux source, or the RackWare MSI is installed on each Windows source.
* Each Linux source runs LVM with free extents of at least 15% of used space in every volume group, and each Windows source has VSS shadow storage of 15% of used space (RackWare RMM 7.7 Planning, Deployment and Prerequisites guide, sections 7.2.1, 7.2.2 and 7.3.1). See the compatibility constraints in the [architecture overview](reference-architecture-rackware-dr.md). On RMM 7.7.4.19 a Linux source without LVM is synced from its live filesystem, silently.
* Production-region security group rules and Network ACLs permit inbound TCP 22 (SSH) from the RMM, or from the Bridge Server proxying on the RMM's behalf. Windows sources additionally require inbound TCP 445.
* Cross-region connectivity between the production-region VPC and the DR-region VPC is provisioned through {{site.data.keyword.cloud_notm}} Transit Gateway (or, where IPsec is mandated, a VPC VPN gateway pair). The replication CIDRs (Replication-prod, Replication-dr) are advertised across that connection; see [Inter-region routing and prefix advertisement](#virt-sol-vpc-vsi-dr-rackware-routing).
* The production-region workload tolerates 50-90% CPU consumption during sync windows. Schedule sync intervals against that envelope, not against the older "agentless, low-priority" framing. The 50-90% figure is the vendor's and was not tested. In the proof of concept a Linux OpenShift source used about one core during a sync.

## {{site.data.keyword.cloud_notm}} services in this architecture
{: #virt-sol-vpc-vsi-dr-rackware-components-ibm-cloud}

The following table maps the disaster recovery solution onto the same component framework that is used by the Virtual Servers for VPC reference architecture. Only services that are directly engaged by this disaster recovery design are listed.

| Component | Architecture components | How the component is used |
| -------------- | -------------- | -------------- |
| [**Workload Migration**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-migration-design-design-overview) | RackWare RMM | Same RMM software supports both migration and disaster recovery workflows. Initial DR onboarding is functionally a one-time replication. |
| [**Security**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-security-design-overview) | {{site.data.keyword.cloud_notm}} IAM | Scoped API key for the RMM Cloud User; least-privilege policy for auto-provision operations on target {{site.data.keyword.vsi_is_short}}. Tested with RMM 7.7.4.19: a service ID with VPC Infrastructure Services Viewer, Operator and Editor on one resource group was enough; RackWare does not use the key to start or stop servers (see [the proof-of-concept notes](#virt-sol-vpc-vsi-dr-rackware-vpc-target-notes)). |
| | Security groups and Network ACLs | Restrict inbound SSH (TCP 22) from the RMM to the source and target subnets. Windows replication also requires TCP 445. |
| | {{site.data.keyword.cloud_notm}} Key Protect | Customer-managed keys for boot and data volumes on target {{site.data.keyword.vsi_is_short}}. |
| [**Resiliency**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) | RackWare RMM | Cross-region VPC-to-VPC DR. Complements but does not replace volume-level snapshots or backup. |
| | {{site.data.keyword.cloud_notm}} Snapshots | Point-in-time protection of the RMM CMDB volume and the ZFS Capture Storage volume. |
| | Multi-region deployment | Production region and DR region in separate {{site.data.keyword.cloud_notm}} regions. |
| [**Observability**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-observability-design-overview) | {{site.data.keyword.cloud_notm}} Monitoring | Metrics from the RMM Server {{site.data.keyword.vsi_is_short}} and from autoprovisioned target {{site.data.keyword.vsi_is_short}} after failover. |
| | {{site.data.keyword.cloud_notm}} Logs Routing | Aggregation of RMM application logs and target-{{site.data.keyword.vsi_is_short}} logs. |
| | {{site.data.keyword.cloud_notm}} Activity Tracker Event Routing | Audit trail of API-initiated provisioning, lifecycle, and IAM events on target {{site.data.keyword.vsi_is_short}}. |
| [**Storage**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-storage-design-overview) | Block Storage for VPC | Boot and data volumes for the RMM Server, the ZFS Capture Storage volume, and target-region replicated {{site.data.keyword.vsi_is_short}}. |
| [**Compute**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-compute-design-overview) | RMM Server {{site.data.keyword.vsi_is_short}} | Sized per RackWare guidance: 4 vCPU, 32 GB RAM minimum, 70 GB boot volume, plus a separate ZFS volume sized to the protected workloads. |
| | Target {{site.data.keyword.vsi_is_short}} | Provisioned by RMM at failover (Dynamically Provisioned) or pre-provisioned and held in stopped or running state (Pre-provisioned). Profile is selected by RMM's best-fit algorithm against the source metadata unless a profile is named. In the RMM 7.7.4.19 proof of concept (35 GB, OpenShift source) a larger profile alone gained nothing: recovery halved only with a `bx2-8x32` and an `sdp` data disk together; size it for recovery speed, not only for the application (see [the proof-of-concept notes](#virt-sol-vpc-vsi-dr-rackware-vpc-target-notes)). |
| [**Networking**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-network-design) | VPC, subnets | Separate VPC and subnet ranges in production and DR regions. RMM in the DR-region VPC. |
| | Transit Gateway | Connects the production-region VPC and the DR-region VPC for replication traffic. |
| | Direct Link 2.0 | Optional dedicated, low-latency connectivity for high-bandwidth or hybrid-source replication. |
| | VPN gateway | Site-to-site VPN as an alternative to Transit Gateway or Direct Link for replication connectivity. |
| | Floating IP (optional), public gateway | Floating IP (optional) on the RMM Server for browser GUI access; public gateway on private subnets if outbound internet is required for licensing or updates. |
{: caption="{{site.data.keyword.cloud_notm}} services engaged by the cross-region VPC-to-VPC RackWare DR architecture" caption-side="bottom"}

## Deployment options
{: #virt-sol-vpc-vsi-dr-rackware-deployment-options}

The deployment options are defined in the [architecture overview](reference-architecture-rackware-dr.md): Data flows, Network identity, DR-region supporting services, Sync engine, Target state, and Network topology. This section contains the notes specific to this architecture:

* **Data flows**: Store-and-Forward is RackWare's recommendation for DR and is required for the Dynamically Provisioned and Pre-provisioned-stopped target states. Direct Assign is for one-time migration rather than ongoing DR. It worked from ROVS to ROVS in the proof of concept (136 s for 1 GB, 966 s for a whole 36 GB machine through the RMM). Its failure modes: plain mode needs the target to reach the source on TCP 22, and without that it fails and leaves the target in RackWare's boot environment until a sync succeeds; a direct sync that fails part-way can hang with no error; `--passthrough` fails when a sync node is enabled. It keeps no recovery point. Not tested onto a VPC server.
* **Network identity**: all four modes (Inherit Target, Keep Origin, Per-interface mix, Configure specific) are usable. Keep Origin pairs with a Bridge Server and requires that the production CIDR is not advertised across Transit Gateway in steady state; see [Inter-region routing and prefix advertisement](#virt-sol-vpc-vsi-dr-rackware-routing).
* **DR-region supporting services**: both regions are {{site.data.keyword.cloud_notm}}, so IAM, Key Protect, and Monitoring are per-region instances of the same services with no provider boundary to cross. AD replica DCs in the DR-region VPC are reachable from production over Transit Gateway, and the inter-site link is stable enough for AD site replication.
* **Sync engine**: RackWare's guidance is a typical RPO of 30-60 minutes for RWSync (default, agentless) and 10-15 minutes for TNG (agent-based, Beta). This guidance comes from a conversation with RackWare, not from its manuals. In the proof of concept (Windows OpenShift source, 5-minute schedule, 12 syncs each), syncs took about 2 min 55 s without TNG and 93 s with TNG run from a manual loop; a DR policy could not turn TNG on. With stage 2 after each sync, recovery points came only every 10 to 20 minutes. The choice is driven by RPO target rather than by scenario constraints. Before choosing TNG, read [Sync engine](reference-architecture-rackware-dr.md) in the overview: in the RMM 7.7.4.19 proof of concept, Windows recovered reliably only from versions made without TNG, and Linux TNG did not work.
* **Target state**: all three states (Dynamically Provisioned, Pre-provisioned-stopped, Pre-provisioned-running) are supported. A Pre-provisioned-stopped target must be started by the operator before failover, because RackWare cannot start it. Pre-provisioned {{site.data.keyword.vsi_is_short}} must be created with NIC IPs matching the chosen Network identity mode, with reserved IPs in the DR-region subnet so Assign does not have to reconfigure addressing at failover.
* **Network topology**: Direct connection is the default. Bridge Server is required when Keep Origin identity is used, or when the source-region firewall does not permit inbound SSH from the RMM. The Bridge Server is a VPC {{site.data.keyword.vsi_is_short}} in the DR-region VPC; the operator owns the iptables/NAT configuration.

## {{site.data.keyword.vsi_is_short}} targets: what the proof of concept found
{: #virt-sol-vpc-vsi-dr-rackware-vpc-target-notes}

The RackWare RMM 7.7.4.19 proof of concept tested RackWare creating {{site.data.keyword.vsi_is_short}} at failover (Pilot Light), and recovering onto {{site.data.keyword.vsi_is_short}} built in advance, for Linux and Windows, with failback. **The source was a virtual machine on Red Hat OpenShift Virtualization, not a VPC {{site.data.keyword.vsi_is_short}}.** These notes are about the VPC target side only. Times were measured over a same-region link.

* **Set a lower-case target name for Pilot Light.** RackWare's default name for a server it creates is the source name plus `-TGT`, and {{site.data.keyword.cloud_notm}} rejects it because names must be lower case. The failover stops in seconds, creates nothing, and says why only in the job log. Set `rw host modify <source> --target-friendlyname <lower-case name>` for every protected server.
* **Linux distributions without a native VPC image are built on Rocky Linux 9.** RackWare's GUI Operations Guide (v1.05, section 19.4) lists Ubuntu 22 and 24, SLES 15, Debian 11 and 12, and Rocky Linux 8 and 9 as native. For anything else, such as RHEL, name a Rocky Linux 9 minimal image in the autoprovision settings; RackWare overwrites it with the source. A RHEL 9.8 source recovered this way booted as RHEL 9.8, with its own machine ID.
* **Far less IAM access than RackWare's manual asks for was enough.** The GUI Operations Guide (section 19.4.1) asks for VPC Infrastructure Services on all resources with every role, including Administrator. A service ID with VPC Infrastructure Services Viewer, Operator and Editor on one resource group, plus Viewer on that resource group, was enough to create the server, its volumes and its network attachment from a public image. RackWare also creates a VPC SSH key named `rackware-rmm-<id>` holding the RMM's public key, and leaves it in place when the servers are deleted.
* **RackWare has no power control for VPC servers.** A server linked to the same cloud user that had just created it could not be started by RackWare (`there is no power controller to power cycle it`), and `rw host poweroff` worked only by running `poweroff` inside the guest over SSH. **So a switched-off Warm target must be started by the operator's runbook, or by other automation, before the failover begins — or kept running, at the same compute cost as Hot.**
* **Size VPC targets for recovery speed, and give them an `sdp` data disk.** In the proof of concept (35 GB, OpenShift source), a larger server alone gave nothing. Recovery took 16 min 14 s on a `bx2-2x8` and 16 min 34 s on a `bx2-8x32`, both with `general-purpose` disks. An `sdp` data disk on the `bx2-2x8` took 14 min 39 s. A `bx2-8x32` with an `sdp` data disk took 7 min 36 s to 8 min 23 s. Either change alone gained 10% or less; both together halved the time. Target CPU was 6% to 20% busy, so CPU is not the limit; the `bx2-8x32` also has four times the network bandwidth (16 Gbps against 4 Gbps), and why both are needed was not measured. The 45.5 MB/s and 134.8 MB/s rates were measured on different disk types and server sizes. An `sdp` boot disk gained nothing, because the data disk takes most of the writes. RackWare asks IBM for `sdp` for every volume it creates; for a server built in advance, choose `sdp` for the data disk. For Pilot Light, set `--vsi-profile-name` to a larger profile, or RackWare picks one from the source's size.
* **IBM's RHEL images put the instance's SSH key on `vpcuser` and set `PermitRootLogin no`.** A target built in advance from such an image can be registered with RackWare as `vpcuser`, which has full sudo; RackWare's Planning guide (section 7.2.1.1) documents a non-root user with full sudo, and it worked. After failover the target holds a copy of the source, so switch RackWare's record back with `rw host modify <target> --user root` before failback.
* **A recovered Windows server runs the source's Windows edition, not the licensed Windows of IBM's image**, which RackWare overwrites. IBM still bills the server as a Windows image. Decide which license the recovered Windows runs under as part of the DR design.
* **Failback from a VPC server needed no extra step, at 35 GB and at 256 GB.** RackWare left free extents in the volume group it built on the VPC target, and failback worked. A 256 GB Linux machine recovered onto a `bx2-8x32` that RackWare created, with `sdp` volumes, failed over in 60 min 45 s and failed back in 14 min 14 s, with no step by hand. About 2.6 GB had changed on the VPC server, and all of it came back. A target built on OpenShift at 256 GB needed free space added to its volume group before failback.

## Inter-region routing and prefix advertisement
{: #virt-sol-vpc-vsi-dr-rackware-routing}

The Network identity decision and the test-failover requirement together determine which prefixes do and do not traverse {{site.data.keyword.cloud_notm}} Transit Gateway between the production and DR regions. The general VPC default-advertisement behavior, prefix-filtering mechanisms, and steady-state enforcement points are described in [Source-IP retention patterns for disaster recovery in {{site.data.keyword.cloud_notm}} VPC](source-ip-retention-vpc-dr.md). This section maps the RackWare Network identity modes onto what is advertised between regions.

| Network identity mode | What is advertised cross-region |
| -------------- | -------------- |
| Inherit Target identity | No retention: the production application CIDR may be advertised between regions because the DR target boots with its own DR-region IP. |
| Keep Origin identity | Source-IP retention: the production application CIDR must not be advertised between regions in steady state. The same CIDR exists in both regions; advertising it produces routing ambiguity and IP collisions. The CIDR or the target IP address is externally routable on the DR side only at failover. |
| Per-interface mix | Per-interface treatment. An interface that keeps Origin identity follows the retention rule for the address that interface owns; an interface in Inherit Target mode follows the no-retention rule. |
| Configure specific network identity | Treated as Keep Origin from a routing perspective: the operator-specified IP must be reachable on the DR side at failover, with the steady-state advertisement constraints that retention implies. |
{: caption="Network identity mode mapped to cross-region prefix advertisement" caption-side="bottom"}

Replication CIDRs (Replication-prod, Replication-dr) are advertised between regions in all RackWare designs regardless of Network identity mode: the RMM must reach source servers and stage Images. Management or bastion CIDRs are advertised optionally, depending on whether cross-region administrative access is required.

Bubble-test subnets, described in [Failover, failback, and test failover](#virt-sol-vpc-vsi-dr-rackware-failover), use the bubble-test subnet pattern documented in the shared [source-IP retention guide](source-ip-retention-vpc-dr.md): the test subnet re-uses the production CIDR but is declared local to the DR-region VPC and never appears as an advertised address prefix.

## Failover, failback, and test failover
{: #virt-sol-vpc-vsi-dr-rackware-failover}

The failover, failback, and test failover procedures are described in the [architecture overview](reference-architecture-rackware-dr.md). The cross-region VPC-to-VPC specifics are:

* **Failover**: Network identity mode determines what changes at cutover. Under Keep Origin, the production CIDR or the target IP is made externally routable on the DR side via on-premises routing or Direct Link BGP; under Inherit Target, post-Assign scripts update applications, DNS, and any hard-coded endpoints to DR-region IPs.
* **Failback**: the DR-region {{site.data.keyword.vsi_is_short}} becomes the new source; the same Store-and-Forward replication runs in reverse to a {{site.data.keyword.vsi_is_short}} in the recovered production region. Virtual-to-virtual is the standard pattern.
* **Test failover**: a test Assign runs against a target {{site.data.keyword.vsi_is_short}} on a separate test subnet in the DR-region VPC. The test subnet can re-use the production CIDR because it is declared local to the DR-region VPC and is not advertised through Transit Gateway. Access for testers is through a dedicated bastion in the DR VPC. Test Assign does not pause replication for the rest of the Wave, so schedule large tests outside busy replication windows where ZFS Capture Storage I/O contention could matter. The RackWare RMM 7.7.4.19 proof of concept confirmed that other hosts' replication carries on. RackWare's GUI Operations Guide says the tested host's own DR policy must be paused. And a test failover of a Hot target already kept current does nothing (see Test failover in the [architecture overview](reference-architecture-rackware-dr.md)).
* **Large boot disks**: if the RMM creates the target at failover, RackWare asks IBM for the `sdp` volume profile for every volume it creates, and with `sdp` boot volumes of 252 GB and 1,025 GB were created with no extra step, from a Linux source. The 250 GB boot limit is on the `general-purpose` profile. Without `sdp`, a large Linux source worked with Convert to LVM plus Provision Disks, and a large Windows source worked with Right Size plus Provision Disks, but a Windows source with more than about 249 GB used on `C:` cannot be recovered. The limit is on the boot volume only: a Windows source with a 300 GiB data disk was recovered onto a 300 GB `general-purpose` data volume with every file intact. Windows with `sdp` was not tested. See the volume profile entry in [Compatibility constraints](reference-architecture-rackware-dr.md).

## Sizing note for cross-region VPC-to-VPC
{: #virt-sol-vpc-vsi-dr-rackware-sizing-note}

The architecture-level sizing baseline and the RackWare-published indicative table are in the [RackWare sizing section of the architecture overview](reference-architecture-rackware-dr.md).

## Next steps
{: #virt-sol-vpc-vsi-dr-rackware-next-steps}

* **Architecture overview**: [RackWare DR architecture overview](reference-architecture-rackware-dr.md) — cross-cutting framework, supporting services, sizing, verification, compatibility.
* **Hybrid peer architecture**: For on-premises VMware to {{site.data.keyword.cloud_notm}} VPC DR using the same RackWare technology, see the [on-premises VMware to VPC RackWare DR architecture](reference-architecture-vsi-dr-rackware-vmware.md).
* **Plan resiliency**: Review the broader [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) for how RackWare relates to {{site.data.keyword.cloud_notm}} Snapshots, {{site.data.keyword.cloud_notm}} VPC Backup Service, and other DR options.
* **Migration context**: Read the [RackWare migration technical guide](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-migration-design-rmm-guide) for the related migration use case.
* RackWare external references:
  * [RackWare Disaster Recovery solution overview](https://www.rackwareinc.com/rackware-platform/disaster-recovery){: external}
  * [RackWare and {{site.data.keyword.cloud_notm}}](https://www.rackwareinc.com/solutions/cloud-environments/rackware-and-ibm){: external}
  * [RackWare Support and Documentation Portal](https://rackware.freshdesk.com/){: external}
  * [DR platforms are showing their age — and it's not a patch problem](https://www.rackwareinc.com/post/dr-platforms-are-showing-their-age-and-it-s-not-a-patch-problem){: external} — vendor positioning on legacy DR platform limitations.
  * [VMware exit DR without boundaries — replacing Zerto with RackWare](https://www.rackwareinc.com/post/vmware-exit-dr-without-boundaries-replacing-zerto-with-rackware){: external} — vendor positioning on the Zerto-replacement use case for VMware-exit scenarios.
* **Deploy the RMM**: The RMM is available as the [RackWare - Disaster Recovery (DR)](https://cloud.ibm.com/catalog/content/rackware-rmm-cloud-protect-aa282fc7-58ae-4be3-ad36-0ed68c20cc56-global){: external} tile in the {{site.data.keyword.cloud_notm}} Catalog, as a paid Marketplace listing or a Bring Your Own License listing.
