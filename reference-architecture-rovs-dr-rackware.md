---

copyright:
  years: 2025, [{CURRENT_YEAR}]
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: Disaster Recovery, DR, RackWare, RMM, KubeVirt, OpenShift Virtualization, ROVS, ROKS, virtual machines, replication, cross-region, RPO, RTO

subcollection: virtualization-solutions

authors:
- name: Neil Taylor

production: false

---

{{site.data.keyword.attribute-definition-list}}

# Cross-region DR for OpenShift Virtualization with RackWare
{: #virt-sol-rovs-dr-rackware-architecture}

Design cross-region disaster recovery between two Red Hat OpenShift Virtualization clusters on IBM Cloud with RackWare RMM, including RMM placement and sizing.
{: shortdesc}

This document covers the cross-region ROVS-to-ROVS RackWare disaster recovery scenario where production KubeVirt virtual machines run on Red Hat OpenShift Virtualization in one {{site.data.keyword.cloud_notm}} region, and protected recovery virtual machines are pre-provisioned in a second OpenShift cluster in another region within the same account. The cross-cutting framework is in the [RackWare DR architecture overview](reference-architecture-rackware-dr.md).

This document treats Red Hat OpenShift Virtualization Service on {{site.data.keyword.cloud_notm}} (the managed ROVS offering) and Red Hat OpenShift Kubernetes Services (ROKS) with the OpenShift Virtualization operator installed on a bare-metal worker pool as functionally identical for DR purposes; "ROVS" is used throughout as the umbrella term.

## Architecture overview
{: #virt-sol-rovs-dr-rackware-diagram}

The following diagram shows the high-level cross-region ROVS-to-ROVS disaster recovery architecture using RackWare RMM.

![Cross-region ROVS-to-ROVS disaster recovery with RackWare RMM](../images/rovs-dr-rackware/rovs-dr-high-level.drawio.svg "Cross-region ROVS-to-ROVS disaster recovery with RackWare RMM")
{: caption="Figure 1. Cross-region ROVS-to-ROVS disaster recovery with RackWare RMM" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/rovs-dr-rackware/rovs-dr-high-level.drawio.svg).

Bold items are the RackWare components in the DR region. Grey items are in the production region.

1. The RMM Server, either as a virtual server instance in an adjacent VPC (placement A) or as a virtual machine in the DR cluster (placement B).
2. The ZFS Capture Storage that holds the Image.
3. The RMM copies the source virtual machines over SSH at the file-system level (TCP 22, and TCP 445 for Windows). This is Stage 1.
4. The operator creates and starts the target virtual machines. RackWare does not call the OpenShift API for pre-created targets.
5. An Assign applies the Image to a target. This is Stage 2.

The RMM is deployed either as a {{site.data.keyword.vsi_is_full}} in an {{site.data.keyword.cloud_notm}} VPC adjacent to the DR-region cluster, or as a KubeVirt virtual machine inside the DR-region cluster. The placement choice, covered as the [RMM placement](#virt-sol-rovs-dr-rackware-rmm-placement) configuration input, is unique to this architecture. On RMM 7.7.4.19 the Pilot Light pattern needs the RMM inside the DR-region cluster; Hot and switched-off Warm work with either placement.

The RMM maintains the Configuration Management Data Base (CMDB) of protected workloads and, with the default Store-and-Forward data flow, holds captured Images on attached ZFS storage. The RMM connects to source virtual machines over an encrypted SSH tunnel and replicates at the file system level.

From RMM 7.7, RackWare lists OpenShift as a target it can autoprovision: it creates target KubeVirt VirtualMachine CRs and their PVCs in ROVS at Assign time through the OpenShift API. **On {{site.data.keyword.cloud_notm}} with RMM 7.7.4.19, this Pilot Light path is blocked by defects, pending fixes.** The RackWare RMM 7.7.4.19 proof of concept watched RackWare create, boot and fill the virtual machine, with the data intact. But RackWare always attached it to the cluster's pod network, whatever network it was told to use, and its rescue-image upload failed a certificate check on the cluster. It completed only with a one-line change to a RackWare file on the RMM, the RMM inside the DR cluster, and a manual move of the recovered machine onto the intended network afterwards. With a workaround, Pilot Light worked end to end in the PoC, in the same region only: the one-line certificate change, the RMM inside the DR cluster, and a manual move of the recovered machine onto the intended network. Failover took 9 min 46 s to 10 min 14 s on three runs, and failback, tested once, took 2 min 20 s. RackWare leaves the created machine's disks behind when the machine is deleted, so delete them by hand. Cross-region was not tested. The Hot pattern and the switched-off form of Warm, where the operator pre-creates the target VirtualMachine, work today and avoid both defects. Target VM lifecycle (start, stop) is operator-driven for pre-provisioned targets: RackWare has no power control for OpenShift virtual machines.

## Terms used in this page
{: #virt-sol-rovs-dr-rackware-terms}

- **RMM (RackWare Management Module):** the server that runs RackWare. It holds the configuration, the sync engine and the CLI.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS Capture Storage. Each Stage 1 sync adds a version of it.
- **Stage 1 and Stage 2 (Assign):** Stage 1 copies changed data from the source into the Image. Stage 2 writes the Image onto a target. They run on separate schedules.
- **Store-and-Forward:** the default DR data flow. Stage 1 fills the Image on the RMM, and Stage 2 later applies the Image to the target. **Direct Assign** syncs the source to the target once, with no Image.
- **Hot, Warm and Pilot Light:** the three states a target can be in while nothing is wrong. Hot runs and is kept current. Warm is built and switched off. Pilot Light does not exist until failover. The RackWare names are Pre-provisioned-running, Pre-provisioned-stopped and Dynamically Provisioned.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud. It runs virtual machines as KubeVirt `VirtualMachine` objects on a Red Hat OpenShift cluster.
- **Localnet:** an OpenShift network type that attaches a virtual machine to a VLAN on the VPC, so the machine has a VPC address.
- **Network identity:** the address the target takes when it boots from the Image. The modes are Inherit Target (a new address in the DR subnet), Keep Origin (the source address), Per-interface mix and Configure specific.

## When to use this architecture
{: #virt-sol-rovs-dr-rackware-applicability}

### Use this architecture when
{: #virt-sol-rovs-dr-rackware-applicability-fit}

* KubeVirt virtual machines running on Red Hat OpenShift Virtualization on {{site.data.keyword.cloud_notm}}, where the workload is genuinely VM-shaped (a guest OS with a file system) and not container-native.
* Cross-region disaster recovery within a single {{site.data.keyword.cloud_notm}} account, where the production and DR clusters are in different regions.
* RPOs measured in hours, not seconds. Replication is periodic file-level sync, not block-level continuous data protection.
* Operators who own the failover runbook and are willing to drive target VM lifecycle (start, stop, validation) outside of RackWare.

### Do not use this architecture if
{: #virt-sol-rovs-dr-rackware-applicability-disqualifiers}

* The RPO target is shorter than RackWare's scheduled sync interval.
* The DR pattern you need is Cold, including its on-demand variant. See the [DR patterns](#virt-sol-rovs-dr-rackware-patterns) table for what this architecture does support.

## DR patterns
{: #virt-sol-rovs-dr-rackware-patterns}

Disaster-recovery designs are commonly described using four patterns that detail how much exists in the DR region in steady state, from Hot (a full-size copy running) to Cold (only backups). The pattern does not set the RPO; how the data is copied does (continuous replication, a schedule, or a backup). This architecture supports the Hot pattern and the switched-off form of the Warm pattern today; a switched-off Warm target works only if the operator's runbook starts it before the failover. RackWare lists the Pilot Light pattern for OpenShift, but on {{site.data.keyword.cloud_notm}} with RMM 7.7.4.19 it is blocked by defects, as the table explains. The two coldest patterns are not supported, for the reasons given in the table.

## Which patterns this architecture supports
{: #virt-sol-rovs-dr-rackware-pattern-support}

| Pattern | What exists in DR region in steady state | Supported by this architecture |
| -------------- | -------------- | -------------- |
| **Hot** | A full-size copy of the VM runs in the DR site all the time, and its data is kept current. Fastest recovery, highest cost. Here: all target VMs running continuously on the DR cluster; replication active. Failover is a network-identity switch performed by the operator's runbook plus an Assign by RackWare that applies any data staged on ZFS Capture Storage onto the already-running target. RTO measured in minutes: with RMM 7.7.4.19, 2 min 22 s for a 34.4 GB Linux machine whose target was already current. | Yes. **Data flow**: Store-and-Forward (default) or Direct Assign. **Target state**: Pre-provisioned, running. |
| **Warm** | A smaller copy of the VM runs in the DR site, or a full copy exists there but is switched off. At failover, you scale it up or power it on. The focus is on minimizing compute cost. Switched-off form, here: all target VMs pre-provisioned (VirtualMachine CR exists, PVCs exist with base OS staged) but powered off; replication staged on RMM. Failover sequence: operator starts the target VM, RackWare connects via SSH and applies the staged Image, network identity switchover completes. RTO is the sum of operator-start latency, VM boot time, and final-apply data write. **The operator start is not optional.** RackWare cannot start an OpenShift virtual machine, even with an OpenShift cloud user linked to it; a failover onto a stopped target returns `No syncs were started` and leaves the failover group stuck (RackWare RMM 7.7.4.19). Starting the tested Linux machine took about a minute. If the runbook cannot start it, the target must be kept running, and Warm then costs the same compute as Hot. | Switched-off form: yes, if the operator's runbook starts the target before failover. **Data flow**: Store-and-Forward (required — a powered-off VM cannot receive Direct Assign traffic). **Target state**: Pre-provisioned, stopped, and started by the operator before failover. Smaller running form: not tested on RMM 7.7.4.19. |
| **Pilot Light** | The VM's data is replicated and kept current, but no VM exists in the DR site. The VMs are built at failover. Here: the replicated Image is held on the RMM, and RackWare creates the target VMs at failover. | **Listed by RackWare from RMM 7.7; blocked on {{site.data.keyword.cloud_notm}} on RMM 7.7.4.19, pending fixes.** **Data flow**: Store-and-Forward (required — the target does not exist in steady state). **Target state**: Dynamically Provisioned. At Assign, RackWare creates the target VirtualMachine CR and its PVCs through the OpenShift API, applies the staged Image, and starts the VM. In the RMM 7.7.4.19 proof of concept it did so, but put the VM on the pod network whatever network was named, and the rescue-image upload failed a certificate check. With the RMM outside the DR cluster, RackWare could not reach the new VM and gave up after 25 minutes. Do not rely on this pattern until both defects are fixed. With a workaround, Pilot Light worked end to end in the PoC, in the same region only: the one-line certificate change, the RMM inside the DR cluster, and a manual move of the recovered machine onto the intended network. Failover took 9 min 46 s to 10 min 14 s on three runs, and failback, tested once, took 2 min 20 s. RackWare leaves the created machine's disks behind when the machine is deleted, so delete them by hand. Cross-region was not tested. |
| **Cold** | Only backups exist. You build the VMs and restore the backups at failover. Slowest recovery, lowest cost. Here: data only, in object storage. No DR-region compute, no orchestration, no replicated Image. Cluster and OVN-K network pre-existing. Failover provisions target VMs and restores data from object storage. RTO measured in hours to days. | No. RackWare RMM does not store replicas in object storage; the replicated Image is held on the RMM Server's ZFS volumes. For object-storage-backed DR, use {{site.data.keyword.cos_full_notm}} alongside a different DR option; see [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design). |
| **Cold (on-demand variant)** | Nothing in DR region in steady state. The cluster, OVN-K secondary network, and data are reconstructed at failover. RTO measured in hours to days. | No. The DR-region cluster and OVN-K secondary network must exist in steady state for this architecture. See [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design) for blueprint-based alternatives. |
{: caption="DR patterns and whether this architecture supports them" caption-side="bottom"}

## Source environment requirements
{: #virt-sol-rovs-dr-rackware-source-requirements}

Before onboarding source workloads to this architecture, confirm the following preconditions in the production cluster:

* Source-cluster KubeVirt virtual machines are running a supported guest OS as listed in RackWare's [RMM Prerequisites and Operational Requirements](https://rackware.freshdesk.com/){: external}.
* The RMM's SSH key is installed in `authorized_keys` for the replication user on each Linux source, or the RackWare MSI is installed on each Windows source.
* Each Linux source runs LVM with free extents of at least 15% of used space in every volume group, and each Windows source has VSS shadow storage of 15% of used space. See the compatibility constraints in the [architecture overview](reference-architecture-rackware-dr.md). On RMM 7.7.4.19 a Linux source without LVM is synced from its live filesystem, silently.
* OpenShift NetworkPolicy and the source-cluster firewall permit inbound SSH (TCP 22; also TCP 445 for Windows) from the RMM, or from a Bridge VM proxying on the RMM's behalf. A source whose default route uses the pod network does not answer an RMM in another VPC: the replies leave by the pod card and are lost. Route the RMM's subnet through the source's VPC card.
* Cross-region {{site.data.keyword.cloud_notm}} Transit Gateway connectivity is provisioned between the production-region and DR-region clusters, with at least the replication CIDRs and the OVN-K secondary network underlay reachable end-to-end.
* The OpenShift API server in the DR region is reachable from the RMM (for Dynamically Provisioned targets, where RMM creates and patches VirtualMachine CRs at Assign) and from the operator's tooling (for Warm/Hot targets, where the runbook starts pre-provisioned CRs).
* A container registry available to the DR cluster so DataVolume or containerDisk imports succeed when target VMs boot.
* Cluster secrets and ConfigMaps for the target VMs (cloud-init, SSH keys, network configs) exist on the DR cluster ahead of failover.

## {{site.data.keyword.cloud_notm}} services in this architecture
{: #virt-sol-rovs-dr-rackware-components-ibm-cloud}

The following table maps the disaster recovery solution onto the same component framework that is used by the Red Hat OpenShift on {{site.data.keyword.cloud_notm}} Virtualization reference architecture. Only services that are directly engaged by this disaster recovery design are listed.

| Component | Architecture components | How the component is used |
| -------------- | -------------- | -------------- |
| [**Workload Migration**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-migration-design-design-overview) | RackWare RMM | Same RMM software supports both migration and disaster recovery workflows. Initial DR onboarding is functionally a one-time replication. |
| [**Security**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-security-design-overview) | {{site.data.keyword.cloud_notm}} IAM | Scoped API key for the RMM, plus an OpenShift service account or kubeconfig with permission to create, patch, start, and stop VirtualMachine and DataVolume resources in the target namespace where Dynamically Provisioned (Pilot Light) targets are used. IAM and cluster RBAC scope narrows for Warm/Hot patterns, where VirtualMachine CR lifecycle is operator-driven. |
| | OpenShift NetworkPolicy | Restrict inbound SSH (TCP 22; TCP 445 for Windows) to the RMM or to a Bridge VM to the source and target workloads. |
| | {{site.data.keyword.cloud_notm}} Key Protect | Customer-managed keys for boot and data PVCs on target virtual machines. |
| [**Resiliency**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design) | RackWare RMM | Cross-region cluster-to-cluster DR. Complements but does not replace PVC snapshots. |
| | Block Storage for VPC snapshots | Point-in-time protection of the RMM CMDB volume and the ZFS Capture Storage volume. When the RMM runs as a KubeVirt VM (RMM placement B), protect its PVCs with VolumeSnapshots rather than VPC Block Storage snapshots. |
| | Multi-region cluster deployment | Production and DR clusters in separate {{site.data.keyword.cloud_notm}} regions. |
| [**Observability**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-observability-design-overview) | {{site.data.keyword.cloud_notm}} Monitoring | Metrics from the RMM and from target VMs after failover. |
| | {{site.data.keyword.cloud_notm}} Logs Routing | Aggregation of RMM application logs and target-VM logs. |
| [**Storage**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-rove-architecture) | Block Storage for VPC | Boot and data volumes for the RMM (or PVCs when the RMM is a KubeVirt VM), the ZFS Capture Storage, and target VM PVCs. |
| [**Compute**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-compute-design-overview) | RMM Server | Sized per RackWare guidance: 4 vCPU, 32 GB RAM minimum, 70 GB root, ZFS volume sized to the protected workloads. |
| | Target VMs | KubeVirt VirtualMachine CRs with PVCs. Autoprovisioned by RMM at Assign time (Pilot Light, blocked on RMM 7.7.4.19), operator-pre-created and held stopped and started by the operator before failover (Warm, switched-off form), or operator-pre-created and held running (Hot). |
| [**Networking**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-network-design) | Red Hat OpenShift on {{site.data.keyword.cloud_notm}} clusters | Production and DR clusters with OpenShift Virtualization installed (managed ROVS or ROKS bare-metal with the OpenShift Virtualization operator). |
| | OVN-Kubernetes secondary network | UserDefinedNetwork or localnet attachment carrying guest-VM IP space. Bound to NetworkAttachmentDefinitions on each VM's NICs. |
| | Transit Gateway | Connects the production-region and DR-region clusters (and the adjacent VPC for RMM placement A). |
| | Direct Link 2.0 | Optional dedicated, low-latency connectivity for high-bandwidth or hybrid replication. |
{: caption="{{site.data.keyword.cloud_notm}} services engaged by the cross-region ROVS-to-ROVS RackWare DR architecture" caption-side="bottom"}

## Deployment options
{: #virt-sol-rovs-dr-rackware-deployment-options}

The cross-region ROVS-to-ROVS scenario uses the same deployment options defined in the [architecture overview](reference-architecture-rackware-dr.md): Data flows, Network identity, DR-region supporting services, Sync engine, Target state, and Network topology. The decision detail for each option is in the overview; the notes below are what differs in this scenario.

* **Data flows**: Store-and-Forward is the standard choice. Direct Assign is for migration and is not recommended for ongoing ROVS DR. It worked ROVS to ROVS in the PoC: 136 s (plain) and 159 s (passthrough) for 1 GB across two clusters, and 966 s for a whole 36 GB machine through the RMM onto a primary UDN. It was not tested on a VPC server. Failure modes seen: plain mode needs the target to open SSH to the source, which means a security group rule and a route on the source, and without them it fails after 338 s and leaves the target unable to boot its own system; a sync that fails part-way can hang for hours (10 h seen); passthrough with a sync node enabled fails in 35 s and strands the target; it keeps no recovery point; and `rw host sync --target` repoints the source's configured target.
* **Network identity**: ROVS supports the same four modes as {{site.data.keyword.vsi_is_short}} VPC. Keep Origin is more commonly used in ROVS-to-ROVS because the embedded networking can preserve guest IPs without re-IPing the workload, provided the routing is coordinated.
* **DR-region supporting services**: both regions are {{site.data.keyword.cloud_notm}}, so IAM, Key Protect, and Monitoring are per-region instances. The DR-region ROVS cluster must have its own OpenShift Virtualization installation, OVN-Kubernetes secondary network (UDN or localnet), container registry access, and cluster secrets and ConfigMaps for cloud-init and SSH staged ahead of failover.
* **Sync engine**: RackWare's guidance is a typical RPO of 30-60 minutes for RWSync (default, agentless) and 10-15 minutes for TNG (agent-based, Beta). The RMM 7.7.4.19 proof of concept measured much shorter syncs on OpenShift sources, and found that Windows should be recovered from a version made without TNG and that Linux TNG did not work; see [Recovery Point Objective](reference-architecture-rackware-dr.md) and [Sync engine](reference-architecture-rackware-dr.md) in the overview.
* **Target state**: Hot and the switched-off form of Warm work on RMM 7.7.4.19; the smaller running form of Warm was not tested. A switched-off Warm target must be started by the operator before failover; RackWare cannot start it. Dynamically Provisioned is listed by RackWare from RMM 7.7 and is blocked on {{site.data.keyword.cloud_notm}} on RMM 7.7.4.19 (see [DR patterns](#virt-sol-rovs-dr-rackware-patterns)). It requires an OpenShift Autoprovision Config on the RMM naming the project (namespace), storage class, CPU cores, memory, disk type, and NetworkAttachmentDefinition to attach; on RMM 7.7.4.19 these are set with `rw host config-ap`, and the NetworkAttachmentDefinition is stored but not applied. The RMM populates those choices from an inventory scan of the DR cluster, and needs OpenShift credentials authorised to create VirtualMachine and DataVolume resources in the target namespace. Pre-provisioned-running gives lowest RTO but consumes ROVS cluster capacity in steady state.
* **Network topology**: Direct connection is standard. Bridge VM is used where the source-region cluster's OpenShift NetworkPolicy or perimeter firewall does not permit inbound SSH from the RMM.

## RMM placement
{: #virt-sol-rovs-dr-rackware-rmm-placement}

The RMM placement choice is unique to the ROVS architectures. Placement A runs the RMM as a {{site.data.keyword.vsi_is_short}} in an {{site.data.keyword.cloud_notm}} VPC adjacent to the DR-region cluster, with routing between that VPC and both clusters' UDNs. Placement B runs the RMM as a KubeVirt VirtualMachine CR inside the DR-region cluster, with PVCs for the root disk and ZFS Capture Storage, on its own network, separate from the target VMs' network. In the PoC the RMM sat on VLAN 220 (`192.168.220.0/24`) and the targets on VLAN 210, and VPC routing joined them. Production routes and security groups must admit the RMM's subnet.

**The two placements are not equal. The choice depends on the target state** (RackWare RMM 7.7.4.19):

| Target state | Placement A (outside the DR cluster) | Placement B (inside the DR cluster) |
| -------------- | -------------- | -------------- |
| Hot and Warm, target built in advance | Works. RackWare reaches the target at the address the operator gave it. A failover and failback ran with the RMM on another cluster, reaching the DR cluster only through the VPC. Placement A was tested with the RMM as a KubeVirt virtual machine on the other cluster. A real RMM on a VPC server was never tested; a plain VPC server standing in for it, and tested only the network paths. | Works. The RMM needs no pod-network interface for this path. |
| Pilot Light, target created by RackWare | **Fails.** RackWare puts the new VM on the DR cluster's pod network, which is reachable only from inside that cluster. The RMM gave up after 25 minutes, reporting only a provisioning error. | Required, with a pod-network interface on the RMM, until RackWare fixes this. Worked in the same region with the RMM on the DR cluster: failover 9 min 46 s, then a manual move onto the localnet. |
{: caption="RMM placement by target state, observed on RMM 7.7.4.19" caption-side="bottom"}

**Pilot Light therefore needs an RMM inside every DR cluster.** Whether each RMM needs its own license is not established. An OpenShift backup and restore of the RMM onto the DR cluster (same account and region, new address) kept the license valid and used no slot, and moving the RMM there for good used none either. A different account or region was not tested.

## Networking for recovered virtual machines
{: #virt-sol-rovs-dr-rackware-recovered-networking}

The RackWare RMM 7.7.4.19 proof of concept recovered virtual machines onto three kinds of DR-cluster network. On Linux, RackWare writes the disk and also rewrites the network settings for the target's card, using DHCP, so the target's own network decides the address. Failback puts the source's settings back. A Windows source with a fixed address came up on the DR address by DHCP, but its failback hung for 1 hour until someone set the address at the console, and Windows lost its saved routes. The network is chosen when the target is built:

* **Localnet secondary network, with a VPC virtual network interface per virtual machine.** Works for failover and failback, within one cluster and across two. Each recovered virtual machine needs its own VPC virtual network interface, which is an {{site.data.keyword.cloud_notm}} step per machine.
* **Primary user-defined network (Layer2), reached through a VPC custom route.** Works for failover and failback, within one cluster and across two, and needs no VPC interface per machine: one route for the whole network, pointing at a worker node. The virtual machine uses the `l2bridge` binding and takes its address from OVN-Kubernetes' own DHCP server. It needs a `RouteAdvertisements` object and route advertisement turned on in the cluster network operator, even with no BGP peer; across clusters it also needs a route in the DR VPC's transit-gateway ingress routing table, and an inbound rule on the worker nodes' security group from the RMM's subnet. **Turning on route advertisement restarts networking on every node.** On a cluster that also carried another DR replication link, a first attempt stopped that replication for about 35 minutes; a planned second attempt did not. Open question: IBM's Red Hat OpenShift on {{site.data.keyword.cloud_notm}} CNI page says Layer2 and Layer3 user-defined networks are not supported with workloads that use DHCP, such as OpenShift Virtualization VMs, while the proof of concept ran such VMs on them.
* **Plain Layer2 secondary network.** A recovered virtual machine can be moved onto one, but that network cannot carry traffic out of the cluster, so the machine serves nobody outside it.

## Failover, failback, and test failover
{: #virt-sol-rovs-dr-rackware-failover}

The failover, failback, and test failover procedures are described in the [architecture overview](reference-architecture-rackware-dr.md). The cross-region ROVS-to-ROVS specifics are:

* **Failover**: run from a RackWare failover group (see the overview). For Dynamically Provisioned targets, Assign creates the VirtualMachine CR and its PVCs in the DR-region cluster via the OpenShift API, applies the staged Image, and starts the VM; this path is blocked on RMM 7.7.4.19 (see [DR patterns](#virt-sol-rovs-dr-rackware-patterns)). For Warm targets, the operator starts the pre-provisioned CR and Assign applies the staged Image. For Hot Linux targets, RackWare installs its own boot environment in the running VM's `/boot`, reboots into it, writes the data, and reboots the VM into the recovered system; no rescue image is uploaded (RackWare RMM 7.7.4.19). In all cases the VM keeps the network it was built with; applications, DNS, and endpoints update per Network identity mode.
* **Windows**: Windows Server 2022 failover and failback worked onto OpenShift targets built in advance, within one cluster and across two: 12 min 04 s and 13 min 05 s for a first recovery onto an empty target, including Windows' first boot. With the RMM on the DR cluster, a failover onto a freshly built target took 813 s and failback 679 s, with the source out of service for 6 min 10 s. Recover from a version made without TNG (see the overview). Each recovery used a RackWare filter file excluding `C:\ProgramData\Microsoft\Windows\AppRepository\`; without it, an early Stage 2 failed on a file in that folder and left the target unbootable.
* **Failback**: the reverse Stage 1 / Stage 2 runs to a VM rebuilt in the recovered source-region ROVS cluster. Standard virtual-to-virtual pattern. It worked on RMM 7.7.4.19, across two clusters and from a VM on a primary user-defined network. **Before failing back a Linux VM recovered onto a target built in advance, extend its volume groups.** RackWare built the volume group on the target with zero free extents, and failback then refused to run, with `SYNC_ERROR_INSUFFICIENT_ORIGIN_FREE_EXTENTS` visible only in the job log. Creating a physical volume on the disk's unused space and adding it with `vgextend` cleared it.
* **Test failover**: RackWare's `--test-mode` Assign wrote into the existing target. It created no machine and no isolated network, and **on a Hot target already kept current it did nothing**. Test mode on a Pilot Light target was not run. The isolation that worked was done by the operator, not by RackWare. The platform can test a Hot target instead: snapshot the target's disks, restore them as new disks, boot a copy with one pod-network interface behind a NetworkPolicy that blocks everything but a probe, check it, and delete it. This worked for Linux and Windows targets and left the real target untouched. With the RMM on the DR cluster the copy answered on SSH after 29 s.

## Sizing note for cross-region ROVS-to-ROVS
{: #virt-sol-rovs-dr-rackware-sizing-note}

The architecture-level sizing baseline is in the [RackWare sizing section of the architecture overview](reference-architecture-rackware-dr.md), including the concurrency measured in the RMM 7.7.4.19 proof of concept.

A second ROVS cluster did not slow a recovery in the proof of concept: the same 35 GB whole-machine failover took 6 min 06 s within one cluster and 6 min 05 s onto a second cluster. With the RMM restored onto the DR cluster, the same 35 GB failover took 7 min 03 s. The PoC did not test why it was slower. Both clusters were in one region, so the effect of a longer cross-region link is not measured.

## Prerequisites
{: #virt-sol-rovs-dr-rackware-prereqs}

* Source and DR ROVS clusters provisioned, with OpenShift Virtualization installed (either as part of the managed ROVS offering or via the OpenShift Virtualization operator on a ROKS bare-metal worker pool).
* OVN-Kubernetes secondary network (UserDefinedNetwork or localnet) configured in both clusters, with CIDRs planned to match the chosen Network identity mode.
* For Warm and Hot patterns: target VirtualMachine CRs are pre-created in the DR cluster, with PVCs sized to source disks and a compatible base OS image staged on the boot PVC. Data PVCs can be blank; RackWare creates the partitions, volume groups and filesystems itself (RackWare RMM 7.7.4.19). Give each data disk more space than the source's volume group needs, so the free-extents step before failback has space to use. When a source grows, grow its target: nothing warns until the next Stage 2 fails with `SYNC_ERROR_INSUFFICIENT_TARGET_SPACE`. A Warm target must be started by the runbook before failover. For the Pilot Light (Dynamically Provisioned) pattern, which is blocked on RMM 7.7.4.19: a base OS DataVolume source (containerDisk, registry, or PVC-backed) and storage class are available on the DR cluster, and the RMM holds OpenShift credentials authorised to create VirtualMachine and DataVolume resources in the target namespace.
* The source-cluster firewall and OpenShift NetworkPolicy permit inbound SSH (TCP 22, and TCP 445 for Windows) from the RMM, or from a Bridge VM proxying on its behalf. A source whose default route uses the pod network needs the RMM's subnet routed through its VPC card.
* Cross-region {{site.data.keyword.cloud_notm}} Transit Gateway connectivity for the UDN secondary network underlay between the two clusters.
* **Rescue CD ISO staged on the RMM.** Autoprovisioning Linux virtual machines into OpenShift Virtualization needs a 765 MB SystemRescue ISO in `/opt/iso/` on the RMM Server. The RMM installer offers to download it, and the default answer is no. If it is missing, Pilot Light failover fails at the moment you need it. Check for it before relying on Dynamically Provisioned targets. The ISO is not used for Warm and Hot targets built in advance (RackWare RMM 7.7.4.19). On {{site.data.keyword.cloud_notm}} the upload of this ISO into the cluster fails a certificate check, because the cluster publishes an authority list for the upload proxy that does not include the authority that signs the proxy's certificate.
* For RMM placement A (Warm and Hot only on RMM 7.7.4.19): an {{site.data.keyword.cloud_notm}} VPC with a {{site.data.keyword.vsi_is_short}} sized to the RMM specification; routing between that VPC and both clusters' UDNs.
* For RMM placement B (required for Pilot Light on RMM 7.7.4.19): a KubeVirt VirtualMachine CR for the RMM in the DR cluster, with PVCs for the root disk and ZFS Capture Storage, on its own network, separate from the targets' network (VLAN 210), with VPC routing between them, and an interface on the pod network. Production routes and security groups must admit the RMM's subnet.
* The operator's failover and failback runbooks are documented, with explicit responsibility for target VM start and stop, network identity switchover, and validation.
* The OpenShift control plane in the DR region is healthy and reachable at failover time.

## Next steps
{: #virt-sol-rovs-dr-rackware-next-steps}

* **Architecture overview**: [RackWare DR architecture overview](reference-architecture-rackware-dr.md) — cross-cutting framework, supporting services, sizing, verification, compatibility.
* **VPC-to-VPC peer architecture**: [VPC-to-VPC RackWare DR architecture](reference-architecture-vsi-dr-rackware.md).
* **Hybrid peer architecture**: [Hybrid (external to ROVS) RackWare DR architecture](reference-architecture-rovs-dr-rackware-hybrid.md).
* Source-IP retention patterns for disaster recovery in ROVS (forthcoming).
* **Plan resiliency**: Review the broader [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design) for how RackWare relates to {{site.data.keyword.cloud_notm}} Snapshots, PVC-level snapshots, and other DR options.
* RackWare external references:
  * [RackWare Disaster Recovery solution overview](https://www.rackwareinc.com/rackware-platform/disaster-recovery){: external}
  * [RackWare and {{site.data.keyword.cloud_notm}}](https://www.rackwareinc.com/solutions/cloud-environments/rackware-and-ibm){: external}
  * [RackWare Support and Documentation Portal](https://rackware.freshdesk.com/){: external}
  * [DR platforms are showing their age — and it's not a patch problem](https://www.rackwareinc.com/post/dr-platforms-are-showing-their-age-and-it-s-not-a-patch-problem){: external} — vendor positioning on legacy DR platform limitations.
  * [VMware exit DR without boundaries — replacing Zerto with RackWare](https://www.rackwareinc.com/post/vmware-exit-dr-without-boundaries-replacing-zerto-with-rackware){: external} — vendor positioning on the Zerto-replacement use case for VMware-exit scenarios.
* **Deploy the RMM**: The RMM is available as the [RackWare - Disaster Recovery (DR)](https://cloud.ibm.com/catalog/content/rackware-rmm-cloud-protect-aa282fc7-58ae-4be3-ad36-0ed68c20cc56-global){: external} tile in the {{site.data.keyword.cloud_notm}} Catalog, as a paid Marketplace listing or a Bring Your Own License listing.
