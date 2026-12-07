---

copyright:
  years: 2025, [{CURRENT_YEAR}]
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: Disaster Recovery, DR, RackWare, RMM, KubeVirt, OpenShift Virtualization, ROVS, ROKS, hybrid, on-premises, VMware, Hyper-V, KVM, AWS, Azure, GCP, replication, RPO, RTO

subcollection: virtualization-solutions

authors:
- name: Neil Taylor

production: false

---

{{site.data.keyword.attribute-definition-list}}

# Hybrid DR to OpenShift Virtualization with RackWare RMM
{: #virt-sol-rovs-dr-rackware-hybrid-architecture}

Design disaster recovery from on-premises or another cloud to Red Hat OpenShift Virtualization on IBM Cloud with RackWare RMM, including links and sizing.
{: shortdesc}

This document covers the hybrid on-premises or other cloud to Red Hat OpenShift Virtualization disaster recovery scenario, where production virtual machines run on-premises (VMware vSphere, Hyper-V, KVM / OpenStack, bare-metal Linux or Windows) or in another public cloud (AWS, Azure, GCP), and protected recovery virtual machines are pre-provisioned on a Red Hat OpenShift Virtualization Service (ROVS) cluster in {{site.data.keyword.cloud_notm}}. The cross-cutting framework is in the [RackWare DR architecture overview](reference-architecture-rackware-dr.md).

This document treats Red Hat OpenShift Virtualization Service on {{site.data.keyword.cloud_notm}} (the managed ROVS offering) and Red Hat OpenShift Kubernetes Service on {{site.data.keyword.cloud_notm}} (ROKS) with the OpenShift Virtualization operator installed on a bare-metal worker pool as functionally identical for DR purposes; "ROVS" is used throughout as the umbrella term.

The document is deliberately source-agnostic. RackWare's OS-level SSH replication does not depend on hypervisor or source-cloud APIs, so the architectural decisions and configuration inputs apply regardless of whether the source environment is VMware, Hyper-V, KVM, bare metal, or VMs in another cloud. Source-specific details are out of scope; this architecture covers the shared RackWare-and-ROVS mechanics that apply across all of them. The architecture also supports a phased datacenter exit, where workloads remain on the ROVS landing zone permanently after failover rather than failing back.

## Architecture overview
{: #virt-sol-rovs-dr-rackware-hybrid-diagram}

The following diagram shows the high-level hybrid disaster recovery architecture from an external source environment to ROVS on {{site.data.keyword.cloud_notm}} using RackWare RMM.

![Hybrid disaster recovery from on-premises or other cloud to ROVS with RackWare RMM](../images/rovs-dr-rackware/rovs-dr-hybrid-high-level.drawio.svg "Hybrid disaster recovery from on-premises or other cloud to ROVS with RackWare RMM")
{: caption="Figure 1. Hybrid disaster recovery from an external source environment to ROVS with RackWare RMM" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/rovs-dr-rackware/rovs-dr-hybrid-high-level.drawio.svg).

Bold items are the RackWare components in the DR region. Grey items are the source environment.

1. The RMM Server, either as a virtual server instance in an adjacent VPC (placement A) or as a virtual machine in the DR cluster (placement B).
2. The ZFS Capture Storage that holds the Image.
3. The RMM copies the source virtual machines over SSH at the file-system level (TCP 22, and TCP 445 for Windows). This is Stage 1.
4. The operator creates and starts the target virtual machines. RackWare does not call the OpenShift API for pre-created targets.
5. An Assign applies the Image to a target. This is Stage 2.

The RMM is deployed either as a {{site.data.keyword.vsi_is_full}} in an {{site.data.keyword.cloud_notm}} VPC adjacent to the DR-region cluster, or as a KubeVirt virtual machine inside the DR-region cluster. The RMM maintains the Configuration Management Data Base (CMDB) of protected workloads and, with the default Store-and-Forward data flow, holds captured Images on attached ZFS storage. The RMM connects to source virtual machines over an encrypted SSH tunnel and replicates at the file system level, regardless of where the source runs. Cross-environment connectivity between the RMM and the source environment is one of three options described in [Cross-environment connectivity](#virt-sol-rovs-dr-rackware-hybrid-connectivity): {{site.data.keyword.cloud_notm}} Direct Link 2.0, site-to-site VPN, or public IPs with NAT.

From RMM 7.7, RackWare lists OpenShift as a target it can autoprovision: it creates target KubeVirt VirtualMachine CRs and their PVCs in ROVS at Assign time through the OpenShift API. **On {{site.data.keyword.cloud_notm}} with RMM 7.7.4.19, this Pilot Light path is blocked by defects on the ROVS side, pending fixes**: RackWare always attaches the created VM to the cluster's pod network, and its rescue-image upload fails a certificate check on the cluster (RackWare RMM 7.7.4.19). The proof of concept used OpenShift sources; these are properties of the ROVS target and apply whatever the source. With a workaround, Pilot Light worked end to end in the PoC, in the same region only: the one-line certificate change, the RMM inside the DR cluster, and a manual move of the recovered machine onto the intended network. Failover took 9 min 46 s to 10 min 14 s on three runs, and failback, tested once, took 2 min 20 s. These runs used OpenShift sources; no on-premises source was tested. RackWare leaves the created machine's disks behind when the machine is deleted, so delete them by hand. Operators can pre-create target VirtualMachine CRs and hold them stopped (Warm, switched-off form) or running (Hot); both work today. Target VM lifecycle is operator-driven for pre-provisioned targets: RackWare has no power control for OpenShift virtual machines.

## Terms used in this page
{: #virt-sol-rovs-dr-rackware-hybrid-terms}

- **RMM (RackWare Management Module):** the server that runs RackWare. It holds the configuration, the sync engine and the CLI.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS Capture Storage. Each Stage 1 sync adds a version of it.
- **Stage 1 and Stage 2 (Assign):** Stage 1 copies changed data from the source into the Image. Stage 2 writes the Image onto a target. They run on separate schedules.
- **Store-and-Forward:** the default DR data flow. Stage 1 fills the Image on the RMM, and Stage 2 later applies the Image to the target. **Direct Assign** syncs the source to the target once, with no Image.
- **Hot, Warm and Pilot Light:** the three states a target can be in while nothing is wrong. Hot runs and is kept current. Warm is built and switched off. Pilot Light does not exist until failover. The RackWare names are Pre-provisioned-running, Pre-provisioned-stopped and Dynamically Provisioned.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud. It runs virtual machines as KubeVirt `VirtualMachine` objects on a Red Hat OpenShift cluster.
- **Localnet:** an OpenShift network type that attaches a virtual machine to a VLAN on the VPC, so the machine has a VPC address.
- **Wave:** a group of source servers that RackWare schedules together. It is a scheduling unit, not a consistency boundary.

## When to use this architecture
{: #virt-sol-rovs-dr-rackware-hybrid-applicability}

### Use this architecture when
{: #virt-sol-rovs-dr-rackware-hybrid-applicability-fit}

* Virtual machine workloads — a guest OS with a file system — running in an external production environment (on-premises VMware, Hyper-V, KVM / OpenStack, bare-metal Linux or Windows, or VMs in another public cloud), with disaster recovery into ROVS on {{site.data.keyword.cloud_notm}}.
* Operators consolidating multiple source environments into a single {{site.data.keyword.cloud_notm}} DR landing zone (many-to-one cardinality), or recovering a single source environment (one-to-one).
* RPOs measured in hours, not seconds. Replication is periodic file-level sync, not block-level continuous data protection.
* Operators who own the failover runbook and are willing to drive target VM lifecycle (start, stop, validation) outside of RackWare.

### Do not use this architecture if
{: #virt-sol-rovs-dr-rackware-hybrid-applicability-disqualifiers}

* The RPO target is shorter than RackWare's scheduled sync interval.
* WAN bandwidth between the source environment and {{site.data.keyword.cloud_notm}} is below RackWare's documented minimum (100 Mbit/s stable), or is unstable in a way that would frequently interrupt long sync cycles. Replication crosses Direct Link, VPN, or public-NAT, not the {{site.data.keyword.cloud_notm}} backbone — see [Cross-environment connectivity](#virt-sol-rovs-dr-rackware-hybrid-connectivity).
* The DR pattern you need is Cold, including its on-demand variant. See the [DR patterns](#virt-sol-rovs-dr-rackware-hybrid-patterns) table for what this architecture does support.

## DR patterns
{: #virt-sol-rovs-dr-rackware-hybrid-patterns}

Disaster-recovery designs are commonly described using four patterns that detail how much exists in the DR region in steady state, from Hot (a full-size copy running) to Cold (only backups). The pattern does not set the RPO; how the data is copied does (continuous replication, a schedule, or a backup). This architecture supports the Hot pattern and the switched-off form of the Warm pattern today; a switched-off Warm target works only if the operator's runbook starts it before the failover. RackWare lists the Pilot Light pattern for OpenShift, but on {{site.data.keyword.cloud_notm}} with RMM 7.7.4.19 it is blocked by defects, as the table explains. The two coldest patterns are not supported, for the reasons given in the table.

## Which patterns this architecture supports
{: #virt-sol-rovs-dr-rackware-hybrid-pattern-support}

| Pattern | What exists in DR region in steady state | Supported by this architecture |
| -------------- | -------------- | -------------- |
| **Hot** | A full-size copy of the VM runs in the DR site all the time, and its data is kept current. Fastest recovery, highest cost. Here: all target VMs running continuously on the DR cluster; replication active. Failover is a network-identity switch performed by the operator's runbook plus an Assign by RackWare that applies any data staged on ZFS Capture Storage onto the already-running target. RTO measured in seconds to minutes. | Yes. **Data flow**: Store-and-Forward (default) or Direct Assign. **Target state**: Pre-provisioned, running. |
| **Warm** | A smaller copy of the VM runs in the DR site, or a full copy exists there but is switched off. At failover, you scale it up or power it on. The focus is on minimizing compute cost. Switched-off form, here: all target VMs pre-provisioned (VirtualMachine CR exists, PVCs exist with base OS staged) but powered off; replication staged on RMM. Failover sequence: operator starts the target VM, RackWare connects via SSH and applies the staged Image, network identity switchover completes. RTO is the sum of operator-start latency, VM boot time, and final-apply data write. **The operator start is not optional.** RackWare cannot start an OpenShift virtual machine, even with an OpenShift cloud user linked to it; a failover onto a stopped target returns `No syncs were started` and leaves the failover group stuck (RackWare RMM 7.7.4.19). If the runbook cannot start it, the target must be kept running, and Warm then costs the same compute as Hot. | Switched-off form: yes, if the operator's runbook starts the target before failover. **Data flow**: Store-and-Forward (required — a powered-off VM cannot receive Direct Assign traffic). **Target state**: Pre-provisioned, stopped, and started by the operator before failover. Smaller running form: not tested on RMM 7.7.4.19. |
| **Pilot Light** | The VM's data is replicated and kept current, but no VM exists in the DR site. The VMs are built at failover. Here: the replicated Image is held on the RMM, and RackWare creates the target VMs at failover. | **Listed by RackWare from RMM 7.7; blocked on {{site.data.keyword.cloud_notm}} on RMM 7.7.4.19, pending fixes.** **Data flow**: Store-and-Forward (required — the target does not exist in steady state). **Target state**: Dynamically Provisioned. At Assign, RackWare creates the target VirtualMachine CR and its PVCs in the DR cluster through the OpenShift API, applies the staged Image, and starts the VM. In the RMM 7.7.4.19 proof of concept it did so, but put the VM on the pod network whatever network was named, and the rescue-image upload failed a certificate check. With the RMM outside the DR cluster, RackWare could not reach the new VM and gave up after 25 minutes. Do not rely on this pattern until both defects are fixed. With a workaround, Pilot Light worked end to end in the PoC, in the same region only: the one-line certificate change, the RMM inside the DR cluster, and a manual move of the recovered machine onto the intended network. Failover took 9 min 46 s to 10 min 14 s on three runs, and failback, tested once, took 2 min 20 s. These runs used OpenShift sources; no on-premises source was tested. RackWare leaves the created machine's disks behind when the machine is deleted, so delete them by hand. |
| **Cold** | Only backups exist. You build the VMs and restore the backups at failover. Slowest recovery, lowest cost. Here: data only, in object storage. No DR-region compute, no orchestration, no replicated Image. Cluster and OVN-K network pre-existing. Failover provisions target VMs and restores data from object storage. RTO measured in hours to days. | No. RackWare RMM does not store replicas in object storage; the replicated Image is held on the RMM Server's ZFS volumes. For object-storage-backed DR, use {{site.data.keyword.cos_full_notm}} alongside a different DR option; see [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design). |
| **Cold (on-demand variant)** | Nothing in DR region in steady state. The cluster, OVN-K secondary network, and data are reconstructed at failover. RTO measured in hours to days. | No. The DR-region cluster and OVN-K secondary network must exist in steady state for this architecture. See [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design) for blueprint-based alternatives. |
{: caption="DR patterns and whether this architecture supports them" caption-side="bottom"}

## Source environment requirements
{: #virt-sol-rovs-dr-rackware-hybrid-source-requirements}

Before onboarding source workloads to this architecture, confirm the following preconditions in the source environment:

* Source workloads are virtual machines (or bare-metal servers) with reachable guest OS file systems, running a supported guest OS as listed in RackWare's [RMM Prerequisites and Operational Requirements](https://rackware.freshdesk.com/){: external}. Sources can be on-premises VMware vSphere, Hyper-V, KVM / OpenStack, bare-metal Linux or Windows, or VMs in AWS, Azure, or GCP.
* The RMM's SSH key is installed in `authorized_keys` for the replication user on each Linux source, or the RackWare MSI is installed on each Windows source.
* Each Linux source runs LVM with free extents of at least 15% of used space in every volume group, and each Windows source has VSS shadow storage of 15% of used space (RackWare RMM 7.7 Planning, Deployment and Prerequisites guide, sections 7.2.1, 7.2.2 and 7.3.1). See the compatibility constraints in the [architecture overview](reference-architecture-rackware-dr.md).
* The source-side firewall, security groups, or equivalent permit inbound SSH (TCP 22; also TCP 445 for Windows) from the RMM, or from a Bridge VM proxying on the RMM's behalf.
* Cross-environment connectivity is provisioned between the source environment and {{site.data.keyword.cloud_notm}} — one of the three options listed in [Cross-environment connectivity](#virt-sol-rovs-dr-rackware-hybrid-connectivity) — sized for the expected replication rate.
* Where Keep Origin or Per-interface-mix network identity is chosen, the source environment's network prefixes are not advertised into {{site.data.keyword.cloud_notm}} during steady state. The DR-side copies of those prefixes become reachable only at failover.

## {{site.data.keyword.cloud_notm}} services in this architecture
{: #virt-sol-rovs-dr-rackware-hybrid-components-ibm-cloud}

The following table maps the disaster recovery solution onto the same component framework that is used by the Red Hat OpenShift on {{site.data.keyword.cloud_notm}} Virtualization reference architecture. Only services that are directly engaged by this disaster recovery design are listed.

| Component | Architecture components | How the component is used |
| -------------- | -------------- | -------------- |
| [**Workload Migration**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-migration-design-design-overview) | RackWare RMM | Same RMM software supports both migration and disaster recovery workflows. The same Wave and policy configuration that protects a VM during DR can be promoted to a one-time migration when a phased datacenter exit completes. |
| [**Security**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-security-design-overview) | {{site.data.keyword.cloud_notm}} IAM | Scoped API key for the RMM, plus an OpenShift service account or kubeconfig with permission to create, patch, start, and stop VirtualMachine and DataVolume resources in the target namespace where Dynamically Provisioned (Pilot Light) targets are used. IAM and cluster RBAC scope narrows for Warm/Hot patterns, where VirtualMachine CR lifecycle is operator-driven. |
| | OpenShift NetworkPolicy | Restrict inbound SSH (TCP 22; TCP 445 for Windows) to the RMM or to a Bridge VM. |
| | {{site.data.keyword.cloud_notm}} Key Protect | Customer-managed keys for boot and data PVCs on target virtual machines. |
| [**Resiliency**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design) | RackWare RMM | Hybrid external-to-ROVS DR. Complements but does not replace PVC snapshots. |
| | Block Storage for VPC snapshots | Point-in-time protection of the RMM CMDB volume and the ZFS Capture Storage volume. When the RMM runs as a KubeVirt VM (RMM placement B), protect its PVCs with VolumeSnapshots rather than VPC Block Storage snapshots. |
| | Multi-region cluster deployment | DR cluster sited in an {{site.data.keyword.cloud_notm}} region appropriate to the source environment's recovery requirements. |
| [**Observability**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-observability-design-overview) | {{site.data.keyword.cloud_notm}} Monitoring | Metrics from the RMM and from target VMs after failover. |
| | {{site.data.keyword.cloud_notm}} Logs Routing | Aggregation of RMM application logs and target-VM logs. |
| [**Storage**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-rove-architecture) | Block Storage for VPC | Boot and data volumes for the RMM (or PVCs when the RMM is a KubeVirt VM), the ZFS Capture Storage, and target VM PVCs. |
| [**Compute**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-compute-design-overview) | RMM Server | Sized per RackWare guidance: 4 vCPU, 32 GB RAM minimum, 70 GB root, ZFS volume sized to the protected workloads. |
| | Target VMs | KubeVirt VirtualMachine CRs with PVCs. Autoprovisioned by RMM at Assign time (Pilot Light, blocked on RMM 7.7.4.19), operator-pre-created and held stopped and started by the operator before failover (Warm, switched-off form), or operator-pre-created and held running (Hot). |
| [**Networking**](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-network-design) | Red Hat OpenShift on {{site.data.keyword.cloud_notm}} cluster | DR cluster with OpenShift Virtualization installed (managed ROVS or ROKS bare-metal with the OpenShift Virtualization operator). |
| | OVN-Kubernetes secondary network | UserDefinedNetwork or localnet attachment carrying guest-VM IP space. Bound to NetworkAttachmentDefinitions on each VM's NICs. |
| | Cross-environment connectivity | {{site.data.keyword.cloud_notm}} Direct Link 2.0 (recommended for production), site-to-site VPN, or public IPs with NAT — see [Cross-environment connectivity](#virt-sol-rovs-dr-rackware-hybrid-connectivity). |
| | Transit Gateway | Connects the adjacent VPC (RMM placement A) and the DR cluster's UDN underlay, and connects either of those to the Direct Link or VPN gateway carrying source-environment traffic. |
{: caption="{{site.data.keyword.cloud_notm}} services engaged by the hybrid external-to-ROVS RackWare DR architecture" caption-side="bottom"}

## Deployment options
{: #virt-sol-rovs-dr-rackware-hybrid-deployment-options}

The external-to-ROVS hybrid scenario uses the same deployment options defined in the [architecture overview](reference-architecture-rackware-dr.md): Data flows, Network identity, DR-region supporting services, Sync engine, Target state, and Network topology. The decision detail for each option is in the overview; the notes below are what differs in this scenario.

* **Data flows**: Store-and-Forward is the only practical choice. Direct Assign is not viable across the hybrid WAN for the same reasons as on-premises-to-VPC.
* **Network identity**: Inherit Target is the standard mode. Keep Origin requires routing the source-environment CIDR into the DR-region ROVS cluster's OVN-Kubernetes secondary network (UDN or localnet) underlay, which is feasible where the DR-side gateway and UDN configuration are set up to accept the production CIDR.
* **DR-region supporting services**: a provider boundary exists between on-premises and {{site.data.keyword.cloud_notm}} ROVS. AD, DNS, and KMS for the recovered workloads must be available in the DR-region ROVS cluster ahead of failover; the on-premises supporting services cannot be assumed reachable post-disaster.
* **Sync engine**: RackWare's guidance is a typical RPO of 30-60 minutes for RWSync (agentless) and 10-15 minutes for TNG (agent-based, Beta) where the WAN supports it. WAN bandwidth between on-premises source and the ROVS-region RMM is the dominant constraint. The RMM 7.7.4.19 proof of concept found that Windows should be recovered from a version made without TNG, and that Linux TNG did not work; see [Sync engine](reference-architecture-rackware-dr.md) in the overview.
* **Target state**: on RMM 7.7.4.19, Pre-provisioned-running (Hot) and Pre-provisioned-stopped (Warm, switched-off form) are the patterns that work on {{site.data.keyword.cloud_notm}} ROVS; the smaller running form of Warm was not tested. A switched-off Warm target must be started by the operator before failover; RackWare cannot start it. Dynamically Provisioned (Pilot Light), where RMM creates the target VirtualMachine CR and PVCs in the DR cluster at Assign time through the OpenShift API, is listed by RackWare from RMM 7.7 and is blocked on {{site.data.keyword.cloud_notm}} on RMM 7.7.4.19 (see [DR patterns](#virt-sol-rovs-dr-rackware-hybrid-patterns)). Dynamically Provisioned requires an OpenShift Autoprovision Config on the RMM naming the project (namespace), storage class, CPU cores, memory, disk type, and NetworkAttachmentDefinition to attach. The RMM populates those choices from an inventory scan of the DR cluster, and needs OpenShift credentials authorised to create VirtualMachine and DataVolume resources in the target namespace.
* **Network topology**: Bridge VM is commonly required when the source-environment firewall does not permit inbound SSH from the RMM, or when source-IP retention requires aliasing source addresses into a routable space the RMM can reach.

### RMM placement
{: #virt-sol-rovs-dr-rackware-hybrid-rmm-placement}

The same A versus B RMM placement choice as the in-cloud ROVS-to-ROVS architecture applies here. Placement A runs the RMM as a {{site.data.keyword.vsi_is_short}} in an {{site.data.keyword.cloud_notm}} VPC adjacent to the DR-region cluster; placement B runs the RMM as a KubeVirt VirtualMachine CR inside the DR-region cluster, on its own network, separate from the target VMs' network. Production routes and security groups must admit the RMM's subnet.

On RMM 7.7.4.19 the choice depends on the target state. Warm and Hot targets work with either placement. Placement A was tested with the RMM as a KubeVirt virtual machine on the other cluster; a real RMM on a VPC server was never tested. All of this used OpenShift sources, not on-premises ones. Pilot Light needs placement B, with a pod-network interface on the RMM, because RackWare puts the VM it creates on the DR cluster's pod network, which only something inside the cluster can reach (RackWare RMM 7.7.4.19). The [ROVS-to-ROVS RMM placement](reference-architecture-rovs-dr-rackware.md) section has the detail, and the [networking for recovered virtual machines](reference-architecture-rovs-dr-rackware.md) section covers the DR-cluster network choices, which are the same here.

## Cross-environment connectivity
{: #virt-sol-rovs-dr-rackware-hybrid-connectivity}

The network path that carries the encrypted SSH replication from the RMM (or a Bridge VM proxying on its behalf) into the source environment. Three options, source-agnostic — the same connectivity decision applies whether the source is on-premises VMware, Hyper-V, KVM, bare metal, or VMs in another public cloud.

| Option | Description | When to choose |
| -------------- | -------------- | -------------- |
| {{site.data.keyword.cloud_notm}} Direct Link 2.0 | Used for production. Private, low-latency, high-bandwidth connectivity. For on-premises sources, terminates on a customer router via physical cross-connect. For VMs in another public cloud, terminates via the {{site.data.keyword.cloud_notm}} Direct Link partner programme — AWS Direct Connect, Azure ExpressRoute, and GCP Cloud Interconnect each have partner offerings that interconnect with Direct Link. | Production-scale workloads, sustained replication, sensitivity to RPO. |
| Site-to-site VPN | An {{site.data.keyword.cloud_notm}} VPN gateway terminating on the source-side VPN gateway (an on-premises firewall, AWS VPN, Azure VPN gateway, GCP Cloud VPN, or equivalent). | Smaller scale, proof-of-concept, or where private connectivity is not yet provisioned. |
| Public IPs and NAT | The RMM reaches source VMs over the public internet using the source environment's NAT and DR-side Floating IPs. Encrypted by the SSH transport but exposes the source-side endpoints. | Non-production only. Documented for completeness; not used for production workloads. |
{: caption="Cross-environment connectivity options between the source environment and {{site.data.keyword.cloud_notm}}" caption-side="bottom"}

WAN sizing recommendations from the in-cloud architecture carry over: a practical floor of 100 Mbit/s for sustained replication. Stability matters more than peak throughput. Replication degrades gracefully under bandwidth constraint; severe variability causes Wave-cycle overruns.

## Failover, failback, and test failover
{: #virt-sol-rovs-dr-rackware-hybrid-failover}

The failover, failback, and test failover procedures are described in the [architecture overview](reference-architecture-rackware-dr.md). The hybrid external-to-ROVS specifics are:

* **Failover**: run from a RackWare failover group (see the overview). For Dynamically Provisioned targets, Assign creates the VirtualMachine CR and its PVCs in the DR-region cluster through the OpenShift API, applies the staged Image, and starts the VM; this path is blocked on RMM 7.7.4.19 (see [DR patterns](#virt-sol-rovs-dr-rackware-hybrid-patterns)). For Warm targets, the operator starts the pre-provisioned CR and Assign applies the staged Image. For Hot targets, RackWare reboots the running VM into its own boot environment, writes the data, and reboots it into the recovered system (RackWare RMM 7.7.4.19). Applications, DNS, and endpoints update to DR-region IPs (Inherit Target) or stay on the production CIDR (Keep Origin). Source-side clients reach the DR-region VMs over the Direct Link or IPsec tunnel.
* **Failback**: hybrid failback is virtual-to-virtual to a rebuilt VM in the recovered source environment (vSphere, Hyper-V, KVM/OpenStack, AWS, Azure, GCP) or virtual-to-physical if the rebuilt environment uses bare-metal hosts. Target VMs in the source environment must be pre-provisioned by the operator before failback begins — autoprovisioning in this direction is only into ROVS, not into external hypervisors or other clouds. The reverse Stage 1 / Stage 2 runs over the same Direct Link or IPsec tunnel. **Before failing back a Linux VM recovered onto a ROVS target built in advance, extend its volume groups.** In the RMM 7.7.4.19 proof of concept, RackWare built the volume group on such a target with zero free extents, and failback then refused to run, reporting `SYNC_ERROR_INSUFFICIENT_ORIGIN_FREE_EXTENTS` only in the job log. Failback to an external source was not tested.
* **Test failover**: RackWare's `--test-mode` Assign wrote into the existing target. It created no machine and no isolated network, and on a Hot target already kept current it did nothing. The isolation that worked was built by the operator: snapshot the target's disks, boot a copy behind a NetworkPolicy, check it, delete it. The PoC ran this with OpenShift sources on the DR cluster; no on-premises source was tested. No CIDR-collision risk with production-region {{site.data.keyword.cloud_notm}} workloads because the source side is outside {{site.data.keyword.cloud_notm}}.

## Sizing note for external to ROVS
{: #virt-sol-rovs-dr-rackware-hybrid-sizing-note}

The architecture-level sizing baseline is in the [RackWare sizing section of the architecture overview](reference-architecture-rackware-dr.md). Hybrid-specific operational considerations apply on top of the cross-cutting sizing in the architecture overview:

* **WAN bandwidth dominates the practical RPO.** Replication traffic from the source environment to the RMM crosses Direct Link, VPN, or public-NAT — not the {{site.data.keyword.cloud_notm}} backbone. End-to-end latency and packet loss between source and RMM affect Wave-cycle time more than they do for the in-cloud ROVS architecture. Validate against the chosen cross-environment connectivity option.
* **Initial sync of large datasets can take significantly longer than steady-state sync.** RackWare's replication process guide describes a physical-disk-transport option for very large initial syncs: capture to local ZFS at the source-environment end (requires an operator-deployed RMM at the source), ship the disks to {{site.data.keyword.cloud_notm}}, and then continue with delta syncs over the chosen cross-environment connectivity. This option requires deliberate planning and is outside the scope of the standard architecture described on this page. Measured in the PoC (RMM 7.7.4.19, OpenShift sources, same-region link): a first full copy of a Linux server of 256 GB took 108 to 112 min (34 to 36 MB/s), and of a Windows server of 134 GB took 86 min. It ran as one stream, so more CPU did not help. Nothing was measured from an on-premises source or over a WAN, Direct Link or VPN.
* **DR cluster sizing for many-to-one.** When multiple source environments share one DR cluster, the DR cluster must accommodate either the worst-case concurrent recovery — all sources failing together — or a staggered recovery plan documented in operator runbooks with explicit sequencing. The choice is a cost-versus-RTO trade-off; document the chosen approach in the operator runbook.

## Prerequisites
{: #virt-sol-rovs-dr-rackware-hybrid-prereqs}

### DR-side prerequisites
{: #virt-sol-rovs-dr-rackware-hybrid-prereqs-dr}

* The DR-region ROVS cluster is provisioned, with OpenShift Virtualization installed (either as part of the managed ROVS offering or via the OpenShift Virtualization operator on a ROKS bare-metal worker pool).
* OVN-Kubernetes secondary network (UserDefinedNetwork or localnet) is configured on the DR cluster, with CIDRs planned to match the chosen Network identity mode.
* The OpenShift API server in the DR region is reachable from the RMM (for Dynamically Provisioned targets, where RMM creates and patches VirtualMachine CRs at Assign) and from the operator's tooling (for Warm/Hot targets, where the runbook starts pre-provisioned CRs).
* **Rescue CD ISO staged on the RMM.** Autoprovisioning Linux virtual machines into OpenShift Virtualization needs a 765 MB SystemRescue ISO in `/opt/iso/` on the RMM Server. The RMM installer offers to download it, and the default answer is no. If it is missing, Pilot Light failover fails at the moment you need it. Check for it before relying on Dynamically Provisioned targets. The ISO is not used for Warm and Hot targets built in advance, and on {{site.data.keyword.cloud_notm}} its upload into the cluster fails a certificate check (RackWare RMM 7.7.4.19).
* For Warm and Hot patterns: target VirtualMachine CRs are pre-created in the DR cluster, with PVCs sized to source disks and a compatible base OS image staged on the boot PVC. Data PVCs can be blank; RackWare creates the partitions, volume groups and filesystems itself. A Warm target must be started by the runbook before failover. For the Pilot Light (Dynamically Provisioned) pattern, which is blocked on RMM 7.7.4.19: a base OS DataVolume source (containerDisk, registry, or PVC-backed) and storage class are available on the DR cluster, and the RMM holds OpenShift credentials authorised to create VirtualMachine and DataVolume resources in the target namespace.
* For RMM placement A (Warm and Hot only on RMM 7.7.4.19): an {{site.data.keyword.cloud_notm}} VPC with a {{site.data.keyword.vsi_is_short}} sized to the RMM specification; routing between that VPC and the DR-cluster UDN.
* For RMM placement B (required for Pilot Light on RMM 7.7.4.19): a KubeVirt VirtualMachine CR for the RMM in the DR cluster, with PVCs for the root disk and ZFS Capture Storage, on its own network, separate from the targets' network (VLAN 210), with VPC routing between them, and an interface on the pod network. Production routes and security groups must admit the RMM's subnet.
* The operator's failover and failback runbooks are documented, with explicit responsibility for target VM start and stop, network identity switchover, and validation.
* The OpenShift control plane in the DR region is healthy and reachable at failover time.

### Source-side prerequisites
{: #virt-sol-rovs-dr-rackware-hybrid-prereqs-source}

* The source environment runs the workloads to be protected as virtual machines with reachable guest OS file systems (Linux or Windows, the OS variants RackWare supports). KubeVirt VMs, vSphere VMs, Hyper-V VMs, OpenStack instances, AWS, Azure, GCP VMs, and bare-metal servers all qualify.
* The source environment's firewall, security groups, or equivalent permits inbound SSH (TCP 22, plus TCP 445 for Windows) from the RMM, or from a Bridge VM proxying on its behalf.
* The source environment has cross-environment connectivity to {{site.data.keyword.cloud_notm}} sufficient for the chosen replication rate — one of the three options listed in [Cross-environment connectivity](#virt-sol-rovs-dr-rackware-hybrid-connectivity).
* Where Keep Origin or Per-interface-mix network identity is chosen, the source environment's network prefixes are not advertised into {{site.data.keyword.cloud_notm}} during steady state. The DR-side copies of those prefixes become reachable only at failover.

## Next steps
{: #virt-sol-rovs-dr-rackware-hybrid-next-steps}

* **Architecture overview**: [RackWare DR architecture overview](reference-architecture-rackware-dr.md) — cross-cutting framework, supporting services, sizing, verification, compatibility.
* **Cross-region ROVS-to-ROVS peer architecture**: [Cross-region ROVS-to-ROVS RackWare DR architecture](reference-architecture-rovs-dr-rackware.md).
* **VPC-to-VPC peer architecture**: [Cross-region VPC-to-VPC RackWare DR architecture](reference-architecture-vsi-dr-rackware.md).
* **On-premises to VPC peer architecture**: [On-premises to VPC RackWare DR architecture](reference-architecture-vsi-dr-rackware-vmware.md).
* **Source-IP retention for VPC DR**: [Source-IP retention patterns for disaster recovery in VPC](source-ip-retention-vpc-dr.md).
* Source-IP retention for ROVS DR (forthcoming).
* **Plan resiliency**: Review the broader [resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-openshift-resiliency-design) for how RackWare relates to {{site.data.keyword.cloud_notm}} Snapshots, PVC-level snapshots, and other DR options.
* RackWare external references:
  * [RackWare Disaster Recovery solution overview](https://www.rackwareinc.com/rackware-platform/disaster-recovery){: external}
  * [RackWare and {{site.data.keyword.cloud_notm}}](https://www.rackwareinc.com/solutions/cloud-environments/rackware-and-ibm){: external}
  * [RackWare Support and Documentation Portal](https://rackware.freshdesk.com/){: external}
  * [DR platforms are showing their age — and it's not a patch problem](https://www.rackwareinc.com/post/dr-platforms-are-showing-their-age-and-it-s-not-a-patch-problem){: external} — vendor positioning on legacy DR platform limitations.
  * [VMware exit DR without boundaries — replacing Zerto with RackWare](https://www.rackwareinc.com/post/vmware-exit-dr-without-boundaries-replacing-zerto-with-rackware){: external} — vendor positioning on the Zerto-replacement use case for VMware-exit scenarios.
* **Deploy the RMM**: The RMM is available as the [RackWare - Disaster Recovery (DR)](https://cloud.ibm.com/catalog/content/rackware-rmm-cloud-protect-aa282fc7-58ae-4be3-ad36-0ed68c20cc56-global){: external} tile in the {{site.data.keyword.cloud_notm}} Catalog, as a paid Marketplace listing or a Bring Your Own License listing.
