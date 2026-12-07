---

copyright:
  years: 2025, [{CURRENT_YEAR}]
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: Disaster Recovery, DR, RackWare, RMM, VSI, VPC, VMware, ESXi, vSphere, Hyper-V, KVM, bare metal, on-premises, hybrid, VMware exit, replication, RPO, RTO

subcollection: virtualization-solutions

authors:
- name: Neil Taylor

production: false

---

{{site.data.keyword.attribute-definition-list}}

# On-premises to IBM Cloud VPC DR with RackWare RMM
{: #virt-sol-vpc-vsi-dr-rackware-vmware-architecture}

Design disaster recovery from VMware, Hyper-V, KVM or another cloud to Virtual Servers for VPC on IBM Cloud with RackWare RMM, including routing and sizing.
{: shortdesc}

This document covers the on-premises scenarios to VPC RackWare disaster recovery scenario where production workloads run on VMware, or another external hypervisor such as Hyper-V, KVM or bare metal or another public cloud, and your target is {{site.data.keyword.vsi_is_short}} or bare metal in an {{site.data.keyword.cloud_notm}} VPC region. The cross-cutting framework is in the [RackWare DR architecture overview](reference-architecture-rackware-dr.md).

## Architecture overview
{: #virt-sol-vpc-vsi-dr-rackware-vmware-diagram}

The following diagram shows the high-level on-premise to VPC disaster recovery architecture using RackWare RMM.

![On-premises to IBM Cloud VPC disaster recovery with RackWare RMM](../images/vpc-vsi-dr-rackware/rackware-dr-on-prem-high-level.drawio.svg "On-premises to IBM Cloud VPC disaster recovery with RackWare RMM")
{: caption="Figure 1. On-premises to {{site.data.keyword.cloud_notm}} VPC disaster recovery with RackWare RMM" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/vpc-vsi-dr-rackware/rackware-dr-on-prem-high-level.drawio.svg).

Bold items are RackWare components that the design creates in the DR region. Grey items already exist in the source environment.

1. The RackWare RMM Server in the DR region.
2. The ZFS Capture Storage that holds the Image.
3. The RMM copies each source over SSH (TCP 22, and TCP 445 for Windows). This is Stage 1.
4. The targets, in the state the target state sets.
5. An Assign applies the Image to a target. This is Stage 2.

The RMM is deployed as a {{site.data.keyword.vsi_is_full}} in an {{site.data.keyword.cloud_notm}} VPC. It maintains the Configuration Management Data Base (CMDB) of protected workloads and, depending on the architectural decisions described in the [architecture overview](reference-architecture-rackware-dr.md), may also hold captured Images on attached ZFS storage. The RMM connects to source VMs in the on-premises VMware environment over an encrypted SSH tunnel and replicates at the file system level. RackWare does not require vCenter access, ESXi credentials, or any VMware-specific integration; replication operates at the guest-OS level inside each source VM.

Connectivity between the on-premises datacenter and the {{site.data.keyword.cloud_notm}} VPC is via {{site.data.keyword.cloud_notm}} Direct Link 2.0, the recommended option for production-volume DR because of its bandwidth, latency, and stability characteristics. Site-to-site VPN is a viable alternative for smaller environments or for proof-of-concept deployments. Public IPs with NAT is supported for non-production scenarios. RackWare's documented best practice is at least 100 Mbit/s of stable WAN capacity available to the RMM, with stability mattering more than peak bandwidth.

Under Keep Origin or Per-interface-mix network identity, on-premises and DR-region subnets must be isolated; isolation prevents the CIDR overlaps that would occur with the same IP live on both sides, and prevents the target {{site.data.keyword.vsi_is_short}} from registering against the on-premises Active Directory domain after failover. Source IP retention from the on-premises datacenter into the {{site.data.keyword.cloud_notm}} VPC DR target is a common requirement and is the typical reason to choose Bridge Server topology in this architecture.

## Terms used in this page
{: #virt-sol-vpc-vsi-dr-rackware-vmware-terms}

- **RMM (RackWare Management Module):** the server that runs RackWare. It holds the configuration, the sync engine and the CLI.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS Capture Storage. Each Stage 1 sync adds a version of it.
- **Stage 1 and Stage 2 (Assign):** Stage 1 copies changed data from the source into the Image. Stage 2 writes the Image onto a target. They run on separate schedules.
- **Store-and-Forward:** the default DR data flow. Stage 1 fills the Image on the RMM, and Stage 2 later applies the Image to the target. **Direct Assign** syncs the source to the target once, with no Image.
- **Hot, Warm and Pilot Light:** the three states a target can be in while nothing is wrong. Hot runs and is kept current. Warm is built and switched off. Pilot Light does not exist until failover. The RackWare names are Pre-provisioned-running, Pre-provisioned-stopped and Dynamically Provisioned.
- **Network identity:** the address the target takes when it boots from the Image. The modes are Inherit Target (a new address in the DR subnet), Keep Origin (the source address), Per-interface mix and Configure specific.
- **LVM snapshot and VSS:** the snapshot methods RackWare uses to read a stable copy of a source: LVM on Linux and the Volume Shadow Copy Service on Windows.

## When to use this architecture
{: #virt-sol-vpc-vsi-dr-rackware-vmware-applicability}

### Use this architecture when
{: #virt-sol-vpc-vsi-dr-rackware-vmware-applicability-fit}

* RPO of hours is acceptable, validated against the data change rate of the protected workload and the WAN bandwidth between the on-premises datacenter and the {{site.data.keyword.cloud_notm}} VPC. WAN constraints are typically the dominant factor in hybrid deployments and must be validated for the specific deployment before committing to an RPO target. See [Sizing note for on-premise-to-VPC](#virt-sol-vpc-vsi-dr-rackware-vmware-sizing-note). Measured in the proof of concept (RMM 7.7.4.19, Linux OpenShift source, same-region link, not a WAN): a sync cost 21 s plus 24 s per GB changed on a 23 GB machine, and a 5-minute schedule held for 13 cycles. On a 253 GB machine the fixed part was larger: 3 min 38 s for a 1% change.
* RTO of hours is acceptable for a Dynamically Provisioned target; minutes-to-hour is acceptable for a Pre-provisioned target. See [Deployment options](#virt-sol-vpc-vsi-dr-rackware-vmware-deployment-options).
* Source VMs run a supported guest operating system, can accept the RMM's SSH key (Linux) or the RackWare MSI (Windows), and have package manager, snapshot support, and standard OS facilities working. See [Source environment requirements](#virt-sol-vpc-vsi-dr-rackware-vmware-source-requirements).
* The on-premises source firewall permits inbound SSH from the RMM (or from a Bridge Server proxying on its behalf), and TNG agent installation where TNG is selected.
* DR-region equivalents of the on-premises services that the workload depends on (DNS, Active Directory, KMS, monitoring, and the orchestration plane itself) can be stood up in the {{site.data.keyword.cloud_notm}} VPC before the architecture is relied on for a real outage. See [DR-region supporting services in the architecture overview](reference-architecture-rackware-dr.md).
* WAN connectivity from the on-premises datacenter to the {{site.data.keyword.cloud_notm}} VPC has at least 100 Mbit/s of stable capacity available to the RMM, ideally over {{site.data.keyword.cloud_notm}} Direct Link 2.0.

### Do not use this architecture if
{: #virt-sol-vpc-vsi-dr-rackware-vmware-applicability-disqualifiers}

* The workload requires sub-minute RPO through continuous block-level replication. RackWare's architecture is periodic file-level sync, and WAN constraints in the hybrid case make sub-minute RPO impractical regardless. Consider a continuous-replication DR option.
* The workload requires point-in-time rewind through a continuous journal (typical of CDP-style tooling). RackWare keeps Image versions, one for each Stage 1 sync, as many as a retention policy allows, not a continuous journal (see Terminology in the [architecture overview](reference-architecture-rackware-dr.md)).
* The workload is a clustered database with shared-storage architecture (Oracle RAC with ASM, for example). Application-consistent replication for clustered databases is not directly supported and requires application-native replication (Data Guard or equivalent) alongside RackWare for the non-clustered portion.
* WAN bandwidth between the on-premises datacenter and the {{site.data.keyword.cloud_notm}} VPC is under RackWare's documented minimum, or is unstable in a way that would frequently interrupt long sync cycles.
* The DR pattern you need is Cold, including its on-demand variant. See the [DR patterns](#virt-sol-vpc-vsi-dr-rackware-vmware-patterns) table for what this architecture does support.

## DR patterns
{: #virt-sol-vpc-vsi-dr-rackware-vmware-patterns}

Disaster-recovery designs are commonly described using four patterns that detail how much exists in the DR region in steady state, from Hot (a full-size copy running) to Cold (only backups). The pattern does not set the RPO; how the data is copied does (continuous replication, a schedule, or a backup). This architecture supports Hot, Pilot Light, and the switched-off form of Warm, where the operator's runbook starts the target before the failover. Cold, including its on-demand variant, is out of scope.

## Which patterns this architecture supports
{: #virt-sol-vpc-vsi-dr-rackware-vmware-pattern-support}

| Pattern | What exists in the {{site.data.keyword.cloud_notm}} VPC in steady state | Supported by this architecture |
| -------------- | -------------- | -------------- |
| **Hot** | A full-size copy of the VM runs in the DR site all the time, and its data is kept current. Fastest recovery, highest cost. Here: all target {{site.data.keyword.vsi_is_short}} running continuously; replication active over the WAN. Failover is a final Assign of any staged delta plus a network-identity switch, with RTO measured in seconds to minutes. Measured in the proof of concept (RMM 7.7.4.19, target kept current, OpenShift source and target): about 2 min 20 s from 3 GB to 34 GB, so RTO hardly grew with size over that range; at 256 GB a Hot failover took 6 min 30 s. WAN bandwidth bounds the achievable RPO. | Yes. **Data flow**: Store-and-Forward (RackWare's recommended choice for hybrid DR; data is staged on the RMM and applied at failover). Direct Assign is technically compatible, but RackWare positions it for migration rather than ongoing DR; see Data flows in the architecture overview. **Target state**: Pre-provisioned, running. |
| **Warm** | A smaller copy of the VM runs in the DR site, or a full copy exists there but is switched off. At failover, you scale it up or power it on. The focus is on minimizing compute cost. Switched-off form, here: all target {{site.data.keyword.vsi_is_short}} provisioned but powered off; replication active over the WAN. Failover boots the target {{site.data.keyword.vsi_is_short}} and switches network identity, with RTO measured in minutes. **RackWare does not boot it.** Tested with RMM 7.7.4.19 autoprovisioning into VPC, RackWare had no power control for a VPC {{site.data.keyword.vsi_is_short}}, even one it had just created with the linked cloud user (RackWare RMM 7.7.4.19). The operator's runbook, or other automation, must start the target before the failover begins; otherwise it must be kept running, at the same compute cost as Hot. The switched-off form rests only on RackWare having no power control. A full failover onto a VPC server that the operator started by hand was not tested. | Switched-off form: yes, if the operator's runbook starts the target before failover. **Data flow**: Store-and-Forward (required; a powered-off target cannot receive Direct Assign traffic). **Target state**: Pre-provisioned, stopped, and started by the operator before failover. Smaller running form: not tested on RMM 7.7.4.19. |
| **Pilot Light** | The VM's data is replicated and kept current, but no VM exists in the DR site. The VMs are built at failover. Here: no target {{site.data.keyword.vsi_is_short}} exists until failover. Failover provisions target {{site.data.keyword.vsi_is_short}}, applies the staged copy, boots, and switches network identity. RTO grows with disk size, and is measured in hours for a typical server. In the proof of concept (RMM 7.7.4.19, one machine at a time, including creating the server), small machines took 10 min 11 s (10 GB) and 23 min 44 s (13.7 GB). At typical size (OpenShift sources, whole-disk recovery onto a server RackWare created, including creating it): a 256 GB Linux machine took 60 min 10 s on a `bx2-8x32` and 89 min 36 s on a `bx2-2x8`, and a 134 GB Windows machine took 50 min 14 s on a `bx2-8x32`. The copy rate fell with size, to 84 to 88 MB/s on the `bx2-8x32`. At 35 GB the rates were 45.5 MB/s on a `bx2-2x8` with a `general-purpose` data disk and 134.8 MB/s on a `bx2-8x32` with an `sdp` data disk, so they differ in both server size and disk type. | Yes. **Data flow**: Store-and-Forward (required; Dynamically Provisioned needs a staged Image to provision from). **Target state**: Dynamically Provisioned. The RMM Server and ZFS Capture Storage run continuously and hold the staged Image; only target-{{site.data.keyword.vsi_is_short}} compute is provisioned at failover. It needs a lower-case target name on RMM 7.7.4.19; see [the proof-of-concept notes](#virt-sol-vpc-vsi-dr-rackware-vmware-vpc-target-notes). |
| **Cold** | Only backups exist. You build the VMs and restore the backups at failover. Slowest recovery, lowest cost. Here: data only, in object storage. No DR-region compute, no orchestration, no replicated Image. VPC and subnets pre-existing. Failover provisions target {{site.data.keyword.vsi_is_short}} and restores data from object storage. RTO measured in hours to days. | No. RackWare RMM does not store replicas in object storage; the replicated Image is held on the RMM Server's ZFS volumes. For object-storage-backed DR, use {{site.data.keyword.cloud_notm}} VPC Backup Service or {{site.data.keyword.cos_full_notm}}; see [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design). |
| **Cold (on-demand variant)** | Nothing in DR region in steady state. Data and the infrastructure blueprint (VPC, subnets, security groups, routing) are reconstructed at failover. RTO measured in hours to days. | No. The DR-region VPC and subnet infrastructure must exist in steady state for this architecture. See [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) for blueprint-based alternatives. |
{: caption="DR patterns and whether this architecture supports them" caption-side="bottom"}

## Source environment requirements
{: #virt-sol-vpc-vsi-dr-rackware-vmware-source-requirements}

The on-premises source environment must meet the following conditions for the architecture to operate. None of these requirements involve VMware-specific APIs; RackWare replicates at the OS level inside each source VM.

* The source VMs run a supported guest operating system as listed in RackWare's [RMM Prerequisites and Operational Requirements](https://rackware.freshdesk.com/){: external}.
* Each Linux source VM has the RMM's SSH public key installed in `authorized_keys` for root or for a sudo-enabled user.
* Each Windows source VM has the RackWare MSI package installed for SSH and VSS support.
* The on-premises source firewall permits inbound SSH (TCP 22) from the RMM, or — more commonly — from a Bridge Server that proxies on the RMM's behalf. Windows source VMs additionally require TCP 445.
* WAN connectivity from the on-premises datacenter to the {{site.data.keyword.cloud_notm}} VPC has at least 100 Mbit/s of capacity available to the RMM, with stability prioritized over peak bandwidth.
* Source VMs are in good working order. Snapshot support, package manager, and standard OS facilities must function. RackWare uses LVM snapshots on Linux and VSS on Windows to take filesystem-consistent point-in-time copies during sync. Each Linux source runs LVM with free extents of at least 15% of used space in every volume group, and each Windows source has VSS shadow storage of 15% of used space (RackWare RMM 7.7 Planning, Deployment and Prerequisites guide, sections 7.2.1, 7.2.2 and 7.3.1). On RMM 7.7.4.19 a Linux source without LVM is synced from its live filesystem, silently. An application-consistent copy needs a pause script run at the snapshot; see Application-consistent capture in the [architecture overview](reference-architecture-rackware-dr.md). In the proof of concept (RMM 7.7.4.19, OpenShift sources) the pause script ran on scheduled syncs when stored on the source with `rw host config-stage1 --plugin`; a sync profile cannot hold it. A MariaDB database recovered at exactly the paused point (4,475 rows), and the longest pause was 1.13 s. On Windows, a pause that fails does not stop the sync before the snapshot.

RackWare does not require vCenter credentials, ESXi access, or any VMware-administrator-level privilege. The replication is observable from the guest-OS perspective only — additional IO and network traffic from the protected VMs.

## {{site.data.keyword.cloud_notm}} services in this architecture
{: #virt-sol-vpc-vsi-dr-rackware-vmware-components-ibm-cloud}

The following table maps the disaster recovery solution onto the same component framework that is used by the Virtual Servers for VPC reference architecture. Only services that are directly engaged by this hybrid disaster recovery design are listed.

| Component | Architecture components | How the component is used |
| -------------- | -------------- | -------------- |
| [**Workload Replication**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-migration-design-design-overview) | RackWare RMM | RMM software supports DR workflows. |
| [**Security**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-security-design-overview) | {{site.data.keyword.cloud_notm}} IAM | Scoped API key for the RMM Cloud User; least-privilege policy for autoprovision operations on target {{site.data.keyword.vsi_is_short}}. Tested with RMM 7.7.4.19: a service ID with VPC Infrastructure Services Viewer, Operator and Editor on one resource group was enough; RackWare does not use the key to start or stop servers (see [the proof-of-concept notes](#virt-sol-vpc-vsi-dr-rackware-vmware-vpc-target-notes)). |
| | Security groups and Network ACLs | Restrict inbound SSH (TCP 22) from RMM to the source and target subnets. Windows replication also requires TCP 445. |
| | {{site.data.keyword.cloud_notm}} Key Protect | Customer-managed keys for boot and data volumes on target {{site.data.keyword.vsi_is_short}}. |
| [**Resiliency**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) | RackWare RMM | Hybrid on-premises-to-VPC DR. Complements but does not replace volume-level snapshots or backup. |
| | {{site.data.keyword.cloud_notm}} Snapshots | Point-in-time protection of the RMM CMDB volume and the ZFS Capture Storage volume. |
| [**Observability**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-observability-design-overview) | {{site.data.keyword.cloud_notm}} Monitoring | Metrics from the RMM Server {{site.data.keyword.vsi_is_short}} and from autoprovisioned target {{site.data.keyword.vsi_is_short}} after failover. |
| | {{site.data.keyword.cloud_notm}} Logs Routing | Aggregation of RMM application logs and target-{{site.data.keyword.vsi_is_short}} logs. |
| | {{site.data.keyword.cloud_notm}} Activity Tracker Event Routing | Audit trail of API-initiated provisioning, lifecycle, and IAM events on target {{site.data.keyword.vsi_is_short}}. |
| [**Storage**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-storage-design-overview) | Block Storage for VPC | Boot and data volumes for the RMM Server, the ZFS Capture Storage volume, and target-region replicated {{site.data.keyword.vsi_is_short}}. |
| [**Compute**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-compute-design-overview) | RMM Server {{site.data.keyword.vsi_is_short}} | Sized per RackWare guidance: 4 vCPU, 32 GB RAM minimum, 70 GB boot volume, plus a separate ZFS volume sized to the protected workloads. |
| | Target {{site.data.keyword.vsi_is_short}} | Provisioned by RMM at failover (Dynamically Provisioned) or pre-provisioned and held in stopped or running state (Pre-provisioned). Profile is selected by RMM's best-fit algorithm against the source VM metadata gathered through OS-level discovery (not from vCenter), unless a profile is named. In the RMM 7.7.4.19 proof of concept (35 GB, OpenShift source) a larger profile alone gained nothing: recovery halved only with a `bx2-8x32` and an `sdp` data disk together; size it for recovery speed, not only for the application (see [the proof-of-concept notes](#virt-sol-vpc-vsi-dr-rackware-vmware-vpc-target-notes)). |
| [**Networking**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-network-design) | VPC, subnets | A VPC and subnet ranges in the DR region. Subnet ranges must not collide with the on-premises network unless Bridge Server topology is used. |
| | Direct Link 2.0 | Recommended for production-volume hybrid DR. Provides dedicated, low-latency connectivity between the on-premises datacenter and the {{site.data.keyword.cloud_notm}} VPC. |
| | VPN gateway | Site-to-site VPN as a more economical alternative to Direct Link for smaller environments or proof-of-concept deployments. |
| | Floating IP (optional), public gateway | Floating IP (optional) on the RMM Server for browser GUI access; public gateway on private subnets if outbound internet is required for licensing or updates. |
{: caption="{{site.data.keyword.cloud_notm}} services engaged by the on-premises-to-VPC RackWare DR architecture" caption-side="bottom"}

## Deployment options
{: #virt-sol-vpc-vsi-dr-rackware-vmware-deployment-options}

The on-premise to {{site.data.keyword.vsi_is_short}} VPC scenario uses the same deployment options defined in the [architecture overview](reference-architecture-rackware-dr.md): Data flows, Network identity, DR-region supporting services, Sync engine, Target state, and Network topology. The decision detail for each option is in the overview; the notes below are what differs in this scenario.

* **Data flows**: Store-and-Forward is the only practical choice. Direct Assign requires an end-to-end source-to-target sync over the WAN at cutover, which is not viable for a hybrid DR scenario where production and DR are separated by a public-internet or Direct Link path. Direct Assign worked from ROVS to ROVS in the proof of concept (136 s for 1 GB, 966 s for a whole 36 GB machine through the RMM). Its failure modes: plain mode needs the target to reach the source on TCP 22, and without that it fails and leaves the target in RackWare's boot environment until a sync succeeds; a direct sync that fails part-way can hang with no error; `--passthrough` fails when a sync node is enabled. It was not tested from VMware or onto a VPC server.
* **Network identity**: Inherit Target is the standard mode. Keep Origin is impractical because the on-premises CIDR cannot be made routable in {{site.data.keyword.cloud_notm}} VPC without re-routing the source side at failover. Per-interface mix may be used where some interfaces (management) inherit and others (application) keep origin via a Bridge.
* **DR-region supporting services**: a provider boundary exists between on-premises and {{site.data.keyword.cloud_notm}}. AD replica DCs in the DR-region VPC must replicate from on-premises DCs over the Direct Link or IPsec tunnel; DNS in the DR VPC needs DR-region resolvers ahead of failover. KMS keys for OS-level encryption must be reachable from the DR VPC.
* **Sync engine**: RackWare's guidance is a typical RPO of 30-60 minutes for RWSync (default, agentless) and 10-15 minutes for TNG (agent-based, Beta). This guidance comes from a conversation with RackWare, not from its manuals. In the proof of concept (Windows OpenShift source, same-region link, 5-minute schedule, 12 syncs each), syncs took about 2 min 55 s without TNG and 93 s with TNG run from a manual loop; a DR policy could not turn TNG on. With stage 2 after each sync, recovery points came only every 10 to 20 minutes. WAN bandwidth between source and RMM is the dominant constraint and frequently rules out the lower end of TNG's RPO range for large workloads. Before choosing TNG, read [Sync engine](reference-architecture-rackware-dr.md) in the overview: in the RMM 7.7.4.19 proof of concept, Windows recovered reliably only from versions made without TNG, and Linux TNG did not work.
* **Target state**: all three states supported. Dynamically Provisioned is the most common choice to minimise steady-state DR cost. Pre-provisioned-stopped reduces RTO at the cost of keeping stopped {{site.data.keyword.vsi_is_short}} and their volumes; the operator must start them before failover, because RackWare cannot.
* **Network topology**: Bridge Server is commonly required when the on-premises firewall does not permit inbound SSH from the {{site.data.keyword.cloud_notm}} RMM. Direct connection is possible where the firewall and VPN topology allow.

## {{site.data.keyword.vsi_is_short}} targets: what the proof of concept found
{: #virt-sol-vpc-vsi-dr-rackware-vmware-vpc-target-notes}

The RackWare RMM 7.7.4.19 proof of concept tested RackWare creating {{site.data.keyword.vsi_is_short}} at failover (Pilot Light), and recovering onto {{site.data.keyword.vsi_is_short}} built in advance, for Linux and Windows, with failback. **The source was a virtual machine on Red Hat OpenShift Virtualization, not an on-premises or other external virtual machine.** These notes are about the VPC target side only. Times were measured over a same-region link.

* **Set a lower-case target name for Pilot Light.** RackWare's default name for a server it creates is the source name plus `-TGT`, and {{site.data.keyword.cloud_notm}} rejects it because names must be lower case. The failover stops in seconds, creates nothing, and says why only in the job log. Set `rw host modify <source> --target-friendlyname <lower-case name>` for every protected server.
* **Linux distributions without a native VPC image are built on Rocky Linux 9.** RackWare's GUI Operations Guide (v1.05, section 19.4) lists Ubuntu 22 and 24, SLES 15, Debian 11 and 12, and Rocky Linux 8 and 9 as native. For anything else, such as RHEL, name a Rocky Linux 9 minimal image in the autoprovision settings; RackWare overwrites it with the source. A RHEL 9.8 source recovered this way booted as RHEL 9.8, with its own machine ID.
* **Far less IAM access than RackWare's manual asks for was enough.** The GUI Operations Guide (section 19.4.1) asks for VPC Infrastructure Services on all resources with every role, including Administrator. A service ID with VPC Infrastructure Services Viewer, Operator and Editor on one resource group, plus Viewer on that resource group, was enough to create the server, its volumes and its network attachment from a public image. RackWare also creates a VPC SSH key named `rackware-rmm-<id>` holding the RMM's public key, and leaves it in place when the servers are deleted.
* **RackWare has no power control for VPC servers.** A server linked to the same cloud user that had just created it could not be started by RackWare (`there is no power controller to power cycle it`), and `rw host poweroff` worked only by running `poweroff` inside the guest over SSH. **So a switched-off Warm target must be started by the operator's runbook, or by other automation, before the failover begins — or kept running, at the same compute cost as Hot.**
* **Size VPC targets for recovery speed, and give them an `sdp` data disk.** In the proof of concept (35 GB, OpenShift source), a larger server alone gave nothing. Recovery took 16 min 14 s on a `bx2-2x8` and 16 min 34 s on a `bx2-8x32`, both with `general-purpose` disks. An `sdp` data disk on the `bx2-2x8` took 14 min 39 s. A `bx2-8x32` with an `sdp` data disk took 7 min 36 s to 8 min 23 s. Either change alone gained 10% or less; both together halved the time. Target CPU was 6% to 20% busy, so CPU is not the limit; the `bx2-8x32` also has four times the network bandwidth (16 Gbps against 4 Gbps), and why both are needed was not measured. The 45.5 MB/s and 134.8 MB/s rates were measured on different disk types and server sizes. An `sdp` boot disk gained nothing, because the data disk takes most of the writes. RackWare asks IBM for `sdp` for every volume it creates; for a server built in advance, choose `sdp` for the data disk. For Pilot Light, set `--vsi-profile-name` to a larger profile, or RackWare picks one from the source's size.
* **IBM's RHEL images put the instance's SSH key on `vpcuser` and set `PermitRootLogin no`.** A target built in advance from such an image can be registered with RackWare as `vpcuser`, which has full sudo; RackWare's Planning guide (section 7.2.1.1) documents a non-root user with full sudo, and it worked. After failover the target holds a copy of the source, so switch RackWare's record back with `rw host modify <target> --user root` before failback.
* **A recovered Windows server runs the source's Windows edition, not the licensed Windows of IBM's image**, which RackWare overwrites. IBM still bills the server as a Windows image. Decide which license the recovered Windows runs under as part of the DR design.
* **Failback from a VPC server needed no extra step, seen up to 35 GB only.** RackWare left free extents in the volume group it built on the VPC target, and failback worked. It was not tested at larger sizes. At 256 GB, a target built on OpenShift needed free space added to its volume group before failback.

## Hybrid routing and prefix advertisement
{: #virt-sol-vpc-vsi-dr-rackware-vmware-routing}

The Network identity decision and the test-failover requirement together determine which prefixes do and do not traverse the Direct Link or VPN path between the on-premises datacenter and the {{site.data.keyword.cloud_notm}} VPC. The {{site.data.keyword.cloud_notm}} VPC route-advertisement behavior, the prefix-filtering enforcement points, and the policy-based versus route-based (BGP) VPN advertisement model are described in [Source-IP retention patterns for disaster recovery in {{site.data.keyword.cloud_notm}} VPC](source-ip-retention-vpc-dr.md). This section maps that behavior onto the RackWare Network identity modes.

### Prefix advertisement per Network identity mode
{: #virt-sol-vpc-vsi-dr-rackware-vmware-routing-posture}

The required cross-environment advertisement follows from the chosen Network identity mode and the test-failover requirement.

| Prefix | Inherit Target identity | Keep Origin identity | Test subnet |
| -------------- | -------------- | -------------- | -------------- |
| On-premises production CIDR | Routed inbound to the VPC if the Direct connection topology requires RMM to reach on-premises VMs by their native IP. Outbound advertisement of this CIDR from the VPC to on-premises is not required. | Must not be advertised from the DR-region VPC back to on-premises during steady state. The same CIDR exists in both locations; the DR-region copy is only reachable from on-premises after the on-premises copy is gone (source-unreachable failover). | Subnet re-uses the on-premises production CIDR; remains local to the DR-region VPC and must not be advertised to on-premises. |
| DR-region application CIDR | May be advertised to on-premises if cross-environment application reach is required. Often kept local to the VPC. | Not applicable — the DR-region target {{site.data.keyword.vsi_is_short}} use the on-premises production CIDR under this mode. | Not applicable. |
| Bridge Server CIDR | Required outbound from the VPC if Bridge Server topology is in use, so the bridge can relay RMM traffic to on-premises. | Required (same). | Local. |
| Replication CIDR | Required outbound from the VPC if replication subnet topology is in use, so the RMM can relay traffic to VPC. | Required. | Local. |
| Management or bastion CIDR | Optional; advertise if cross-environment administrative access is required. | Optional; same. | Local. |
{: caption="Prefix advertisement by Network identity mode for hybrid on-premises-to-VPC DR" caption-side="bottom"}

## Failover, failback, and test failover
{: #virt-sol-vpc-vsi-dr-rackware-vmware-failover}

The failover, failback, and test failover procedures are described in the [architecture overview](reference-architecture-rackware-dr.md). The hybrid on-premise-to-VPC specifics are:

* **Failover**: applications, DNS, and any endpoint references update to DR-region IPs (Inherit Target mode). On-premises clients reach DR over the same Direct Link or IPsec tunnel used for replication. Confirm split-brain protection if the on-premises VMs are not fenced.
* **Failback**: hybrid failback is virtual-to-virtual back to a rebuilt on-premises, or virtual-to-physical if the rebuilt environment uses physical hosts. The reverse Stage 1 runs from DR-region {{site.data.keyword.vsi_is_short}} to RMM, then Stage 2 from RMM to the recovered on-premises target over the same Direct Link or IPsec tunnel.
* **Test failover**: the test Assign runs against a target {{site.data.keyword.vsi_is_short}} on a separate test subnet in the DR-region VPC. Because the source side is on-premises, there is no risk of CIDR collision with production-region {{site.data.keyword.cloud_notm}} workloads; the test is isolated to the DR VPC.

## Sizing note for on-premise-to-VPC
{: #virt-sol-vpc-vsi-dr-rackware-vmware-sizing-note}

The architecture-level sizing baseline is in the [RackWare sizing section of the architecture overview](reference-architecture-rackware-dr.md). Hybrid Stage 1 cycle times are additionally bounded by source-to-RMM WAN bandwidth, so treat the overview's cross-region cycle times as a lower bound for hybrid, not an upper bound.

Two hybrid-specific operational considerations apply on top of the cross-cutting sizing in the architecture overview:

* **WAN bandwidth dominates the practical RPO.** The RackWare sizing table assumes adequate WAN capacity. For a hybrid deployment the WAN is the most common bottleneck. Plan bandwidth capacity against the aggregate change rate of the protected source VMs.
* **Initial sync of large datasets can take significantly longer than steady-state sync.** Measured in the proof of concept (OpenShift sources, same-region link, so not WAN times): the first full copy took 108 to 112 min for a 256 GB Linux machine (33 to 36 MB/s) and 86 min for a 134 GB Windows machine. It ran as one stream, so doubling CPU and memory did not help. RackWare's replication process guide calls out a physical-disk-transport (seed-disk shipping) option for very large initial syncs: capture to local ZFS at the on-premises end (requires an operator-deployed RMM at the source-environment end), ship the disks to the DR region, and then continue with delta syncs over the WAN. This option requires deliberate planning and is outside the scope of the standard architecture described on this page.

## Next steps
{: #virt-sol-vpc-vsi-dr-rackware-vmware-next-steps}

* **Architecture overview**: [RackWare DR architecture overview](reference-architecture-rackware-dr.md) — cross-cutting framework, supporting services, sizing, verification, compatibility.
* **Cross-region peer architecture**: For VPC-to-VPC DR across {{site.data.keyword.cloud_notm}} regions using the same RackWare technology, see the [cross-region VPC-to-VPC RackWare DR architecture](reference-architecture-vsi-dr-rackware.md).
* **Plan resiliency**: Review the broader [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) for how RackWare relates to {{site.data.keyword.cloud_notm}} Snapshots, {{site.data.keyword.cloud_notm}} VPC Backup Service, and other DR options.
* RackWare external references:
  * [RackWare Disaster Recovery solution overview](https://www.rackwareinc.com/rackware-platform/disaster-recovery){: external}
  * [RackWare and {{site.data.keyword.cloud_notm}}](https://www.rackwareinc.com/solutions/cloud-environments/rackware-and-ibm){: external}
  * [RackWare Support and Documentation Portal](https://rackware.freshdesk.com/){: external}
  * [DR platforms are showing their age — and it's not a patch problem](https://www.rackwareinc.com/post/dr-platforms-are-showing-their-age-and-it-s-not-a-patch-problem){: external} — vendor positioning on legacy DR platform limitations.
  * [VMware exit DR without boundaries — replacing Zerto with RackWare](https://www.rackwareinc.com/post/vmware-exit-dr-without-boundaries-replacing-zerto-with-rackware){: external} — vendor positioning on the Zerto-replacement use case for VMware exit.
* **Deploy the RMM**: The RMM is available as the [RackWare - Disaster Recovery (DR)](https://cloud.ibm.com/catalog/content/rackware-rmm-cloud-protect-aa282fc7-58ae-4be3-ad36-0ed68c20cc56-global){: external} tile in the {{site.data.keyword.cloud_notm}} Catalog, as a paid Marketplace listing or a Bring Your Own License listing.
