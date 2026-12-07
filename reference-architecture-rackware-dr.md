---

copyright:
  years: 2025, [{CURRENT_YEAR}]
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: Disaster Recovery, DR, RackWare, RMM, VSI, VPC, ROVS, OpenShift Virtualization, KubeVirt, replication, RPO, RTO, hybrid, architecture

subcollection: virtualization-solutions

authors:
- name: Neil Taylor

production: false

---

{{site.data.keyword.attribute-definition-list}}

# RackWare RMM disaster recovery architecture on IBM Cloud
{: #virt-sol-rackware-dr-architecture}

Understand how RackWare RMM replicates virtual machines and orchestrates failover on IBM Cloud, across VPC, OpenShift Virtualization, and on-premises sources.
{: shortdesc}

RackWare Management Module (RMM) DR provides agentless, OS-level replication and orchestrated failover for virtual machine workloads. This document describes the architecture that applies across all four source-and-target combinations validated on {{site.data.keyword.cloud_notm}}.

This documentation groups the architectures into two scenarios:

- **In-cloud DR** — source and target are both in {{site.data.keyword.cloud_notm}} (cross-region).
- **Hybrid DR** — source is outside {{site.data.keyword.cloud_notm}} (on-premises VMware / Hyper-V / KVM, bare metal, or another public cloud); target is in {{site.data.keyword.cloud_notm}}.

For In-cloud DR, source in {{site.data.keyword.cloud_notm}}:

* [VPC → VPC (cross-region)](reference-architecture-vsi-dr-rackware.md) — use this architecture if your source is VPC {{site.data.keyword.vsi_is_short}} or bare metal in one {{site.data.keyword.cloud_notm}} VPC region and your target is {{site.data.keyword.vsi_is_short}} or bare metal in a second {{site.data.keyword.cloud_notm}} VPC region within the same account.
* [ROVS → ROVS (cross-region)](reference-architecture-rovs-dr-rackware.md) — use this architecture if your source is KubeVirt VMs on Red Hat OpenShift Virtualization in one {{site.data.keyword.cloud_notm}} region and your target is Red Hat OpenShift Virtualization in a second {{site.data.keyword.cloud_notm}} region.

For Hybrid DR, source outside {{site.data.keyword.cloud_notm}}:

* [On-premises → VPC](reference-architecture-vsi-dr-rackware-vmware.md) — use this architecture if your source is on-premises VMware, or another external hypervisor such as Hyper-V, KVM or bare metal or another public cloud, and your target is {{site.data.keyword.vsi_is_short}} or bare metal in {{site.data.keyword.cloud_notm}} VPC.
* [On-premises or other cloud → ROVS](reference-architecture-rovs-dr-rackware-hybrid.md) — use this architecture if your source is an external environment such as on-premises VMware / Hyper-V / KVM / bare metal, or another public cloud, including Red Hat OpenShift Virtualization and your target is Red Hat OpenShift Virtualization in {{site.data.keyword.cloud_notm}}.

A fifth combination, **ROVS → VPC**, was tested but has no architecture page yet. KubeVirt virtual machines on Red Hat OpenShift Virtualization were recovered onto {{site.data.keyword.vsi_is_short}} in a VPC, and failed back to OpenShift. It worked for Pilot Light (RackWare creates the server at failover) and for a server built in advance, for Linux and for Windows (RackWare RMM 7.7.4.19).

**About the measurements on these pages.** Measurements come from a RackWare RMM 7.7.4.19 proof of concept. It tested ROVS → ROVS and ROVS → VPC. It did not test a VPC, VMware or other external source. It used two ROVS clusters in Frankfurt, treated as two regions by decision, so **every time quoted from it was measured over a same-region link**, with one or a few machines and no application load. A real cross-region link may be slower.
{: note}

![RackWare DR modes — in-cloud (source and target both in IBM Cloud) and hybrid (source outside IBM Cloud, target in IBM Cloud), each for VPC and ROVS targets](../images/rackware-dr-hub/rackware-dr-modes.drawio.svg "RackWare DR modes — in-cloud and hybrid, each for VPC and ROVS targets")
{: caption="Figure 1. RackWare DR modes" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/rackware-dr-hub/rackware-dr-modes.drawio.svg).

Bold items are the RackWare components in the DR region. Grey frames are the source environments.

1. The RMM Server, in the DR region in every mode.
2. Stage 1: the RMM copies each source over SSH.
3. Stage 2: an Assign applies the Image to a VPC virtual server or an OpenShift Virtualization virtual machine.

## The shape all scenarios share
{: #virt-sol-rackware-dr-common-shape}

Figure 2 shows the shape that all four scenarios share. The RMM Server is deployed in the DR-region VPC, not in production, and uses an outbound connection over an encrypted SSH connection to each source server, whether that source is another {{site.data.keyword.cloud_notm}} region (in-cloud DR) or an on-premises or other-cloud environment (hybrid DR). Replication runs in two stages: Stage 1 captures the changed bytes from the source filesystem into a single coherent Image held on the RMM's ZFS Capture Storage, and Stage 2, the Assign, applies that Image to the target. For a ROVS target, where the RMM must run depends on the target state; see the ROVS scenario pages.

Around this core sit the supporting services the recovered workloads depend on at failover (Active Directory, DNS, key management, licensing, and monitoring), which you do not want RackWare to replicate, and the RMM's own resilience model.

![The common RackWare DR architecture shared by all four scenarios, showing the RMM Server in the DR-region VPC, Stage 1 capture from source to ZFS Capture Storage, Stage 2 Assign to the target, and the surrounding supporting services](../images/rackware-dr-hub/rackware-dr-common-architecture.drawio.svg "Common RackWare DR architecture")
{: caption="Figure 2. The architecture shape shared by all four scenarios" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/rackware-dr-hub/rackware-dr-common-architecture.drawio.svg).

Bold items are the RackWare components in the DR region. Grey items are outside RackWare.

1. The RMM Server, with the CMDB, GUI, REST API and CLI.
2. The ZFS Capture Storage that holds the Image and its versions.
3. Stage 2: an Assign applies the Image to the target.
4. The target, a VPC server or an OpenShift Virtualization virtual machine. The supporting services (DNS, key management, Active Directory and licensing, monitoring) sit beside it and are not replicated by RackWare.

The sections that follow describe the components in this figure and the deployment decisions — data flow, network identity, target state, and network topology — that adapt this common shape to a specific scenario.

Each scenario page describes the source environment requirements, the {{site.data.keyword.cloud_notm}} services mapping for that scenario, the options, the scenario-specific failover, failback, and test-failover steps, and the applicability criteria.

## Terminology
{: #virt-sol-rackware-dr-terminology}

This documentation uses RackWare terminology. The terminology table in this section introduces that terminology using concepts and terms you may already be familiar with.

| Concept in your current tool | RackWare equivalent | Notes |
| -------------- | -------------- | -------------- |
| Zerto VPG (Virtual Protection Group) / SRM Protection Group | Wave | Scheduling and grouping unit; not a write-ordered consistency boundary across protected hosts. |
| Block-level CDP, near-zero RPO / continuous block replication | Periodic file-level sync (RWSync or TNG) | RPO is set by sync schedule. On RMM 7.7.4.19 a DR policy runs RWSync only; TNG ran only from a manual loop. |
| Continuous journal with point-in-time rewind (1-30 days) | Image versions, under a retention policy | Not a continuous journal. A retention policy keeps a set number of Image versions on the RMM's ZFS storage, one for each Stage 1 sync. A chosen version can be recovered whole with `rw image sync --version`, and single files can be restored from it. A failover group always recovers the newest version, even when a sync profile names an older one. Observed on RackWare RMM 7.7.4.19. |
| Recovery plan (SRM) / VPG failover (Zerto) | Failover group | The object that runs a failover and a failback. Each member names an origin, its Image and its target. A DR policy schedules replication; it does not run a failover (RackWare RMM 7.7.4.19). |
| Per-hypervisor replication appliance (Zerto VRA, vSphere Replication agent) | No equivalent | RackWare uses one centralized RMM Server; no per-host agents on the source; no hypervisor API dependency. |
| Kasten K10 / Trilio for Kubernetes / OpenShift API for Data Protection (OADP) with Velero | Wave-scheduled file-level sync plus optional Capture Image | RackWare replicates the guest OS file system, not Kubernetes-aware application snapshots. From RMM 7.7 the RMM can create target VirtualMachine CRs and PVCs itself; source-side CRs remain operator-managed. |
| Non-disruptive Failover Test from journal/snapshot | Validation post-Assign | Testing means actually performing an Assign to a target and verifying it; not a journal-driven copy that runs alongside continuous replication. |
| Reverse Protection / automated failback | Failback | RackWare supports failback; configuration is more explicit than auto-configured reverse protection. |
{: caption="Concepts from continuous-replication and KubeVirt-native tools mapped to RackWare RMM" caption-side="bottom"}

## RackWare components
{: #virt-sol-rackware-dr-components}

The following table outlines the RackWare-specific components that make up the disaster recovery solution. The same components apply across all four architectures.

| Component | Description |
| -------------- | -------------- |
| RMM Server | A Linux application packaged as a {{site.data.keyword.vsi_is_short}} image (RHEL, Oracle Linux, Rocky Linux, or AlmaLinux 8.x). Runs the orchestration logic, CMDB, GUI, REST API, and CLI. Available from the {{site.data.keyword.cloud_notm}} Catalog as a paid Marketplace offering or as a Bring Your Own License (BYOL) listing. |
| CMDB | Configuration Management Data Base, maintained on the RMM Server. Tracks protected workloads, discovered metadata, captured Images, and operational state. Persisted on attached block storage. |
| ZFS Capture Storage | Block storage attached to the RMM Server that holds captured Images for Store-and-Forward replication and DR Staged Syncs. Required when DR target state is Dynamically Provisioned (VPC targets) or whenever the Warm pattern is in use. |
| Bridge (Bridge Server or Bridge VM) | An optional standard Linux server (VPC {{site.data.keyword.vsi_is_short}}) or KubeVirt virtual machine (ROVS) with iptables/NAT configuration that proxies connectivity between source and target networks when direct routing is not available, when source IP addresses must be retained, or when source-side firewall policy does not permit inbound SSH from outside. RackWare-documented pattern; not a separate RackWare package; the operator owns and deploys the configuration. The specific form factor is described in each scenario page. |
| Sync Engine | The data movement engine. Two engines are supported: RWSync (default, agentless, slower delta calculation, network-outage tolerant) and TNG (agent-based file tracker, faster delta calculation, designed for aggressive RPO targets). RackWare classes TNG as Beta; see [Sync engine](#virt-sol-rackware-dr-sync-engine). |
| Wave | A logical group of one or more source workloads that are replicated and failed over together. Sized and scheduled based on RMM capacity, RPO requirement, and application boundaries. Not a write-ordered consistency boundary. |
| Cloud User | The configuration object in RMM that holds the {{site.data.keyword.cloud_notm}} API key, target region, and provisioning parameters used by RMM to autoprovision targets. Supported for {{site.data.keyword.cloud_notm}} VPC and, from RMM 7.7, for Red Hat OpenShift Virtualization. On RMM 7.7.4.19 the cloud user is used to create targets, not to start or stop them: RackWare has no power control for an OpenShift virtual machine or a VPC {{site.data.keyword.vsi_is_short}}, even when the target is linked to the cloud user. |
| RackWare Policy | The DR policy attached to a host or Wave that controls scheduled replication. On RMM 7.7.4.19 a DR policy does not run a failover, and the two failover hooks a DR policy accepts (`--run-book-script` and `--event-script`) are stored and never run. |
| Failover group | The object that runs a failover and a failback on RMM 7.7.4.19. Each member names an origin, its Image and its target. `rw drpolicy failover` on a Flex policy answers `Failover not supported for Flex policies.`. |
| Assign | The operation that applies a staged Image to a target; in DR this is the activation step, and a failover is an Assign. |
{: caption="RackWare components used across all four DR architectures" caption-side="bottom"}

## Sync engine
{: #virt-sol-rackware-dr-sync-engine}

Two sync engines are available:

* **RWSync** — The default. Agentless, slower delta calculation because it re-scans the source filesystem snapshot on every replication cycle.
* **TNG** — Agent-based file tracker on the source. The agent maintains a continuously-updated list of changed paths, so replication reads the change list rather than re-scanning the tree, which is materially faster on large filesystems with small per-cycle change rates. RackWare classes TNG as **Beta** (RackWare support article "A Guide to TNG"). It shortens a delta sync, not the first full sync, and it is not used for Stage 2. On RMM 7.7.4.19 a DR policy cannot turn it on.

The choice is per workload and determines how the RMM calculates deltas between replication cycles.

What the RackWare RMM 7.7.4.19 proof of concept found about TNG:

* **Windows: faster, but do not recover from a TNG version.** On a Windows Server 2022 source with 127,000 files, TNG made a sync 2.3 to 3.6 times faster. But an Image version made by a TNG sync can hold registry hives that Windows cannot bring up to date, and recovery from it then fails, at boot or in RackWare's preparation. This was reproduced on demand; some TNG versions recover by chance. A version made by a sync without TNG recovered every time it was tried. **Recover Windows from a version made without TNG.** The first TNG sync after a sync without TNG can also fail once.
* **Linux: did not work.** RackWare ships the Linux TNG tracker for el6 and el7 kernels only. On Oracle Linux 7.9, every full sync worked and no TNG delta sync carried a change. RackWare said that wider Linux support is expected.

## Deployment options
{: #virt-sol-rackware-dr-deployment-options}

The architectures have five deployment options:

1. How data flows between source, RMM, and target.
1. How network identity is presented when the target boots.
1. How the DR region provides the supporting services the workload depends on at runtime.
1. What state the target is kept in between syncs, trading steady-state cost for RTO.
1. Whether the replication path runs directly or through a Bridge.

The sections that follow describe these options.

## Data flows
{: #virt-sol-rackware-dr-data-flow}

RackWare offers two data flow capabilities, which differ in whether the source Image is staged on the RMM before reaching the target:

* **Store-and-Forward** — the RMM holds an Image of the source filesystem on its ZFS Capture Storage and assigns that staged Image to the target on a separate schedule. This is the two-stage model shown in Figure 3, and is RackWare's recommendation for DR.
* **Direct Assign** — also called Host Sync or Flex Sync. The source is replicated to the target in a single end-to-end sync with no Image staged on the RMM (only `--passthrough` relays the data through the RMM; the plain mode sends it straight from source to target). There is no Stage 1 / Stage 2 split. Direct Assign is for one-time migration, where the absence of a staged Image is not a problem; for DR, use Store-and-Forward. The proof of concept ran Direct Assign from ROVS to ROVS on RMM 7.7.4.19, across two clusters and onto a target on a primary user-defined network: 136 to 160 s for 1 GB, and 966 s for a whole 36 GB machine through `--passthrough`. It was not tested onto a VPC server. Its failure modes: in the plain mode the target opens SSH to the source, so the source's security group must admit the target's subnet and the source must route that subnet out of the right card. Without both, the run failed after 338 s and left the target in RackWare's boot environment (`neoramfs`), unable to boot its own system. `--passthrough` relays the data through the RMM and needs neither change, but took 159 s against 136 s for the same 1 GB. Running `rw host sync --target` also repoints the source's own target.

Store-and-Forward decouples source and target operations, is required for the Dynamically Provisioned target state, and supports the Pre-provisioned-stopped target state.

## Stage 1 and Stage 2 replication
{: #virt-sol-rackware-dr-stages}

In a Store-and-Forward sync, replication is periodic file-level sync, not block-level continuous data protection, and it runs in two stages within the RMM-orchestrated Wave schedule. Stage 1 moves changes from the source filesystem to the Image on the RMM; Stage 2 applies that Image to the target.

![Stage 1 captures changed bytes from the source filesystem into the Image on the RMM ZFS Capture Storage; Stage 2 applies that Image to the target](../images/rackware-dr-hub/rackware-dr-stage1-stage2.drawio.svg "Stage 1 and Stage 2 replication")
{: caption="Figure 3. Stage 1 and Stage 2 in a Store-and-Forward sync" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/rackware-dr-hub/rackware-dr-stage1-stage2.drawio.svg).

Bold items are the Store-and-Forward path, which is the default for DR. The dashed line is Direct Assign.

1. Stage 1: a scheduled capture copies changed bytes from the source to the RMM.
2. The Image on ZFS Capture Storage is one coherent copy of the source file system.
3. Stage 2: an Assign applies the Image to the target.
4. The target receives the Assign. Direct Assign skips the Image and syncs once from source to target.

The Image is a single coherent representation of the source filesystem, not a chain of deltas. The initial Stage 1 captures the complete source filesystem and creates the Image. Subsequent Stage 1 cycles work as follows:

1. The source workload takes a filesystem snapshot — LVM on Linux, VSS on Windows — so its live filesystem keeps changing without interfering with the sync. The LVM or VSS snapshot makes the Stage 1 capture filesystem-consistent: the on-disk files are captured as a coherent point in time. **The snapshot is a prerequisite on the source, not a setting on the RMM.** A Linux source must run LVM, with free extents of at least 15% of used space in every volume group, and a Windows source needs VSS shadow storage of 15% of used space (RackWare RMM 7.7 Planning, Deployment and Prerequisites guide, sections 7.2.1, 7.2.2 and 7.3.1). On RMM 7.7.4.19, a Linux source without LVM is not refused: RackWare silently copies the live filesystem instead, which its own GUI Operations Guide says should never be used for DR, and the job log does not record it. The only sign of a snapshot is the job-log line `Taking snapshot of <host>`. Filesystem consistency is not the same as application consistency. A database or other transactional workload that is mid-write when the snapshot is taken is captured crash-consistent and will recover as if from a power loss. Where a workload needs application-consistent capture, pause it for the snapshot with a RackWare plugin, as described in [Application-consistent capture](#virt-sol-rackware-dr-app-consistent). The pause must be defined per workload as part of the DR plan.
1. The sync engine identifies what has changed since the previous cycle: RWSync re-scans the snapshot, while TNG reads from a continuously-maintained change list provided by an agent on the source.
1. Only the changed bytes traverse the network from source to RMM, where the delta is applied in place to the existing Image.

Because the Image is a single coherent state rather than a chain of deltas, Stage 2 brings the target into line with the current Image; it does not replay an ordered log. Stage 1 and Stage 2 run on independent schedules, so the effective RPO is bounded by the slower of the two stages. When Stage 2 runs depends on the target state: for a Dynamically Provisioned target, no target exists between cycles, so Stage 2 is deferred until a failover, DR test, or manual Stage 2 sync, at which point the RMM autoprovisions the target and assigns the Image; for a pre-provisioned or already-provisioned (Existing System) target, Stage 2 applies the Image as a delta sync on a schedule, at failover, or on demand. The target carries the latest state applied to it. Earlier states are held on the RMM as Image versions if a retention policy keeps them; see [Terminology](#virt-sol-rackware-dr-terminology). Measured cycle times are in [Recovery Point Objective](#virt-sol-rackware-dr-rpo).

## Application-consistent capture
{: #virt-sol-rackware-dr-app-consistent}

The RackWare RMM 7.7.4.19 proof of concept established how to pause an application for the Stage 1 snapshot:

* **The mechanism is a plugin that runs at the snapshot**, not a DR policy hook. A "freeze" script runs on the source just before the snapshot and a "thaw" script just after. The `STATE` value must be the full internal name `SYNC_STATE_TAKING_SNAPSHOT`; shorter forms are refused, and the manual gives no list. For example: `--plugin "STATE=SYNC_STATE_TAKING_SNAPSHOT,TRANSITION=PLUGIN_PRE,ENDPOINT=PLUGIN_ORIGIN,REMOTE=y,FSID=<volume>,SCRIPT=<freeze script>,VITAL=y,TIMEOUT=120"`, and a second `--plugin` with `TRANSITION=PLUGIN_POST` for the thaw script.
* **Set `VITAL=y` on the freeze script.** On Linux a failed freeze then cancels the sync before the snapshot, and the Image keeps its previous version. Without `VITAL`, a failed freeze is ignored and the sync carries on.
* **Store the plugin on the source** with `rw host config-stage1 <host> --plugin ...` so that scheduled DR policy syncs run it. A sync profile cannot hold a plugin.
* **The pause is short.** Under 1 second around an LVM snapshot on Linux. A MariaDB database under continuous writes, paused with `FLUSH TABLES WITH READ LOCK` for 1.1 seconds, recovered at exactly the paused row count.
* **Windows caveat.** The plugin works around the VSS snapshot, with a pause of about 9 seconds, and the script must have the executable bit in RackWare's SSH environment. But on Windows a failed `VITAL` freeze does **not** stop the sync before the snapshot: RackWare logs `Cancelling sync`, then takes the snapshot, copies data from the unpaused application, and leaves the Image `INCOMPLETE` until a later sync succeeds. Check the freeze script's result independently on Windows.

The plugin needs a snapshot to pause for, so it needs the LVM or VSS prerequisite in [Compatibility constraints](#virt-sol-rackware-dr-compatibility).

## Network identity
{: #virt-sol-rackware-dr-network-identity}

The network identity decision determines what IP address (or addresses) the target presents when it boots from the replicated Image. There are four conceptual modes:

* **Inherit Target identity** (default) — the target NIC takes a fresh IP from the DR-region subnet; the source's IP is discarded.
* **Keep Origin identity** — the target boots with the source's IP, requiring BYOIP support and isolation so the same IP is not active on both sides at once.
* **Per-interface mix** — the common warm-standby pattern: keep Origin on the application NIC for continuity, inherit Target on management or replication NICs.
* **Configure specific identity** — operator declares the IP per interface.

The network identity decision cascades into the network topology of the replication path, specifically whether a Bridge is required so the same IP can coexist on both sides of the replication link. Although RackWare calls this a Bridge, it is not a Layer 2 bridge; it is simply a device performing NAT. The {{site.data.keyword.cloud_notm}} VPC-platform mechanics of BYOIP and reserved IPs are documented in the [source-IP retention companion guide](source-ip-retention-vpc-dr.md).

![Network identity modes and where the Bridge sits in the replication path](../images/rackware-dr-hub/rackware-dr-network-identity.drawio.svg "Network identity modes")
{: caption="Figure 4. Network identity modes and the Bridge in the replication path" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](../images/rackware-dr-hub/rackware-dr-network-identity.drawio.svg).

Bold items are the RackWare components in the DR path. Grey items are the source.

1. The Bridge is a device that performs NAT. It lets the same IP address exist on both sides of the replication link.
2. The RMM Server.
3. The four identity modes: the address or addresses the target presents when it boots from the Image.

## DR-region supporting services
{: #virt-sol-rackware-dr-supporting-services}

RackWare replicates the workload's OS state; it does **not** replicate the production services the workload depends on at runtime, such as DNS, identity (typically Active Directory), key management, license servers, monitoring and observability. Each of these has to be present, addressable, and consistent on the DR side at failover.

Some of these may also be replicated along with the workload into the DR region, or be always present and available in the region by design.

**Active Directory** is the most common cause of post-failover and post-test incidents in this architecture. Test instances that register with the production AD domain pollute it; failed-over instances that reach a production AD controller after the source side becomes reachable again can produce SID conflicts and replication anomalies. Three architectural patterns are commonly used:

* **DR-region replica domain controllers** (writable or read-only). Production AD is replicated to one or more domain controllers in the DR-region VPC during steady state. At failover, the recovered workloads bind to the DR-region DCs. The choice between writable and read-only depends on whether the DR region runs in isolation for extended periods (writable DCs are required) or as a hot standby (RODCs are sufficient). Cross-region AD replication is sensitive to inter-site link stability.
* **Independent DR-region forest with one-way trust.** The DR region runs its own forest, trusted by production but not the other way. Recovered workloads bind to the DR-region forest at failover. Cleaner failure isolation than replica DCs; more identity-management work to keep accounts aligned.
* **Cloud-based identity.** Production AD is replaced or front-ended by a cloud identity service (Microsoft Entra ID, an OpenLDAP cluster in the DR region with cross-region replication, or a workload-specific identity stack). The DR region inherits identity without per-failover work.

**DNS** — The protected workloads must be able to resolve names from the DR region after failover without depending on production-region resolvers. Two patterns:

* **Cross-region DNS replication.** Production zones are replicated (zone transfer or equivalent) to a DR-region DNS plane. Failover changes the records (manually or by post-Assign script) so that the names resolve to the DR-region IPs, or remain unchanged under Keep Origin identity.
* **Independent DR-region zones.** The DR region maintains its own copies of the relevant zones, populated and maintained separately. Simpler to operate, more error-prone to keep accurate.

**KMS** — If the protected workloads use externally provided keys for OS-level encryption (BitLocker with a network key, dm-crypt with a remote keyserver, application-level encryption with a managed KMS) those keys must be reachable from the DR region after failover. If the workloads rely only on {{site.data.keyword.cloud_notm}} block-storage encryption (Bring Your Own Key or Provider-Managed), the encryption is per-region and target {{site.data.keyword.vsi_is_short}} use DR-region keys by default; no cross-region key pattern is required. Where customer-managed keys back the target volumes, see {{site.data.keyword.cloud_notm}} Key Protect documentation for the cross-region key-availability pattern that fits your workload.

**License servers** — License-server resilience is workload-specific and outside the scope of this architecture. The requirement is that recovered workloads can validate their licenses without the production-region license server. Typical patterns include a DR-region license-server replica, vendor-hosted cloud licensing without a server, and license files registered against both source and DR-region MAC addresses or hostnames. Consult the application vendor's licensing documentation.

**Monitoring and observability** — The DR region needs its own monitoring and logging plane that is collecting metrics and logs from the DR-region recovered workloads after failover. A monitoring plane that lives only in the production region cannot observe the failed-over workloads. Use {{site.data.keyword.cloud_notm}} Monitoring and {{site.data.keyword.cloud_notm}} Logs Routing in the DR region with collectors configured on the target {{site.data.keyword.vsi_is_short}} ahead of failover.

## RMM resilience
{: #virt-sol-rackware-dr-rmm-resilience}

The RMM Server is the orchestration plane. A failover that depends on an RMM in the production region cannot complete if the production region is unreachable. Two architectural facts shape the resilience pattern:

* The RMM is deployed in the DR-region VPC, not the production region. It connects outward over an encrypted SSH tunnel to the production-region source servers for steady-state replication. At failover, the RMM is already where it needs to be.
* Protect the RMM Server with {{site.data.keyword.cloud_notm}} Snapshots or Backup of its boot volume and of the ZFS Capture Storage volume. RackWare does not provide a continuous RMM replica; backup and restore is the recovery model. On RMM 7.7.4.19 in the proof of concept, RackWare's own `rwadm backup` failed twice and wrote no file. What worked was an OpenShift (OADP) backup and restore of the whole RMM machine, both disks, onto the DR cluster:
    * **Time:** the restore took 7 h 57 min to 7 h 58 min for a 1.65 TB images disk holding 405 GB. Both disks are written in full, so size the time by the disk, not by the data. The backup took 11 min 41 s with an empty images disk and 1 h 10 min 54 s with the 405 GB. OADP's default 4-hour item timeout stopped the first backup; set `itemOperationTimeout: 12h` on both backup and restore.
    * **Fixes after the restore:** the guest network routes still named the production cluster and needed editing; the licence showed an NTP error after each boot until RackWare was restarted, which a systemd drop-in that makes RackWare wait for the clock fixed; and the restore carried over the production network definition, whose finalizer held the namespace open on delete.
    * **Licence:** the licence stayed valid on the restored copy (see [Operational considerations](#virt-sol-rackware-dr-operational)).
    * After the restore the sync, failover and failback of a Linux source worked from the DR cluster.

## Target state
{: #virt-sol-rackware-dr-target-state}

Target state trades steady-state compute cost for RTO. It maps onto four DR patterns, which are defined independently of any product:

* **Hot** — a full-size copy of the VM runs in the DR site all the time, and its data is kept current. Fastest recovery, highest cost.
* **Warm** — a smaller copy of the VM runs in the DR site, or a full copy exists there but is switched off. At failover, you scale it up or power it on. The focus is on minimizing compute cost.
* **Pilot Light** — the VM's data is replicated and kept current, but no VM exists in the DR site. The VMs are built at failover.
* **Cold** — only backups exist. You build the VMs and restore the backups at failover. Slowest recovery, lowest cost.

The pattern does not set the RPO; how the data is copied does (continuous replication, a schedule, or a backup). With RackWare, the sync schedule sets it (see [Recovery Point Objective](#virt-sol-rackware-dr-rpo)).

RackWare offers three target states, and they map onto the patterns as follows:

* **Dynamically Provisioned** — Pilot Light pattern. The target does not exist until failover. The RMM auto-provisions it at Assign time from the staged Image. Lowest steady-state cost, longest RTO.
* **Pre-provisioned-stopped** — Warm pattern, switched-off form. The target exists but is powered off between syncs, and is started before the failover. Intermediate steady-state cost, lower RTO. **RackWare does not start it.** On RMM 7.7.4.19 RackWare has no power control for an OpenShift virtual machine or a VPC {{site.data.keyword.vsi_is_short}}, even with a cloud user linked to the target. A failover onto a stopped OpenShift target returned `No syncs were started` and left the failover group stuck; starting the machine and repeating the same command worked. So a Warm target must either be started by the operator's runbook, or by automation outside RackWare, before the failover begins — or be kept running, which costs the same compute as Hot.
* **Pre-provisioned-running** — Hot pattern. The target exists and is running continuously, giving the lowest RTO because no provisioning is required at failover. Highest steady-state cost, lowest RTO.

The smaller-running form of Warm would be a pre-provisioned target that runs at a smaller size and is scaled up at failover. It was not tested on RMM 7.7.4.19. None of the three target states is Cold, because each one keeps a replicated Image current.

All three target states are listed as available on both target platforms from RMM 7.7. The RMM auto-provisions {{site.data.keyword.vsi_is_short}} into {{site.data.keyword.cloud_notm}} VPC, and auto-provisions KubeVirt virtual machines into Red Hat OpenShift Virtualization from an Autoprovision Config that names the project (namespace), storage class, CPU cores, memory, disk type, and the NetworkAttachmentDefinition to attach. The OpenShift Autoprovision Config is populated from an inventory scan of the target cluster. The summary in this section applies across the scenarios; the operator mechanics for each state are on the scenario pages.

| Target state | VPC ({{site.data.keyword.vsi_is_short}} / bare metal) | OpenShift Virtualization |
| -------------- | -------------- | -------------- |
| Dynamically Provisioned (Pilot Light) | Supported — RMM auto-provisions the target at Assign. Tested with RMM 7.7.4.19 from an OpenShift source, Linux and Windows; it needs a lower-case target name | Listed by RackWare from RMM 7.7. **Blocked on {{site.data.keyword.cloud_notm}} on RMM 7.7.4.19, pending fixes**: RackWare creates the virtual machine, but always on the pod network, and its rescue-image upload fails a certificate check. See the ROVS scenario pages |
| Pre-provisioned-stopped (Warm, switched-off form) | Supported — the operator starts the target before the failover; RackWare cannot | Supported — the operator starts the target before the failover; RackWare cannot |
| Pre-provisioned smaller running target (Warm, smaller form) | Not tested on RMM 7.7.4.19 | Not tested on RMM 7.7.4.19 |
| Pre-provisioned-running (Hot) | Supported | Supported — target VM pre-created, running |
{: caption="Target state availability by target platform" caption-side="bottom"}

**A pre-provisioned target needs raw capacity, not a copy of the source's layout.** Given a blank data disk, RackWare creates the partition, volume group, logical volume and filesystem itself (RackWare RMM 7.7.4.19). The target's boot disk needs a running operating system, because RackWare installs its own small boot environment into it to write the data.

## Network topology
{: #virt-sol-rackware-dr-topology}

The network topology decision is whether the RMM connects directly to source workloads or through a Bridge. Almost always this is derived from the Network identity decision:

* Keep Origin identity and Per-interface-mix typically require a Bridge so the same IP can coexist on both sides of replication without colliding.
* Inherit Target identity typically does not need a Bridge.

The RMM lives in the DR-region VPC and initiates an outbound, encrypted SSH connection to each source workload for steady-state replication, so the replication path has to provide reachability from the DR region to the source on TCP 22 (and TCP 445 for Windows). How that path is established differs by scenario. For in-cloud DR, the two {{site.data.keyword.cloud_notm}} regions are connected with Transit Gateway, Direct Link, a site-to-site VPN, or public addresses with NAT. For hybrid DR, the source sits on-premises or in another cloud and the link is typically Direct Link or a site-to-site VPN back to the DR-region VPC. Link bandwidth and latency bound how quickly Stage 1 deltas move and therefore feed directly into the achievable RPO. The connectivity options for each scenario, including whether a Bridge is required, are on the scenario pages.

## Recovery Time Objective (RTO)
{: #virt-sol-rackware-dr-rto}

Target state sets the achievable Recovery Time Objective (RTO). The RPO is set by the sync schedule, but the RTO is set by how much work has to happen at failover before the target is in service. On the RackWare side, failover is done in the Assign phase, so the RTO is the sum of the steps that Assign has to perform for the chosen target state, plus the application's own start-up time:

* **Dynamically Provisioned (Pilot Light)** — the longest RTO. At failover the RMM has to auto-provision the target, run the Stage 2 Assign to apply the staged Image, boot the target, and only then does the application start. RTO is provision time + Stage 2 apply + boot + application ready.
* **Pre-provisioned-stopped (Warm, switched-off form)** — intermediate RTO. The target already exists, so there is no provisioning step. The operator starts the target — RackWare cannot (see [Target state](#virt-sol-rackware-dr-target-state)) — then Assign applies the latest delta, and the application starts. RTO is the operator's start time, plus the Hot figure below.
* **Pre-provisioned-running (Hot)** — the shortest RTO. The target is already running and there is no provisioning step. It is not an in-place apply with no boot: RackWare installs its own boot environment on the target, reboots the target into it, writes the delta, and reboots the target back into its own operating system (RackWare RMM 7.7.4.19). RTO is bounded by those reboots, the delta apply and the application becoming ready.

RTO is therefore a per-workload property of the target state, not a single number for the architecture. Two factors outside the target state also move it: the size of the final Stage 2 delta (a workload with a high change rate carries a larger delta to apply at failover) and the application acceptance criteria, which are workload-specific and are not automated by RackWare (see [Verification and acceptance criteria](#virt-sol-rackware-dr-verification)). The RTO clock does not stop when the RackWare-level checks pass — it stops when the application acceptance criteria are met and DR is declared active.

RackWare publishes no RTO figure in its product documentation. The RackWare RMM 7.7.4.19 proof of concept measured the following, from the start of the failover to the RackWare-level checks passing. Every figure is for one machine, no application load, and a same-region link, with an OpenShift source. Treat them as best cases.

| Failover | Size | Time |
| -------------- | -------------- | -------------- |
| Linux, onto a running OpenShift target already kept in sync (Hot) | 34.4 GB | 2 min 22 s |
| Linux, whole machine onto an empty OpenShift target built in advance | 35 GB | 6 min 05 s |
| Linux, onto a VPC {{site.data.keyword.vsi_is_short}} RackWare creates (Pilot Light), including creating it | 10 GB | 10 min 11 s |
| Linux, whole machine onto a VPC {{site.data.keyword.vsi_is_short}} built in advance, `bx2-2x8` (2 vCPU, 4 Gbps), `general-purpose` data disk | 35 GB | 16 min 14 s to 16 min 15 s |
| The same, `bx2-2x8`, `sdp` data disk | 35 GB | 14 min 39 s |
| The same, `bx2-8x32` (8 vCPU, 16 Gbps), `general-purpose` data disk | 35 GB | 16 min 34 s |
| The same, `bx2-8x32`, `sdp` data disk | 35 GB | 7 min 36 s to 8 min 23 s |
| Windows Server 2022, onto an empty OpenShift target built in advance | 13.7 GB used | 12 min 04 s to 13 min 05 s |
| Windows Server 2022, onto a VPC {{site.data.keyword.vsi_is_short}} RackWare creates, including creating it | 13.7 GB used | 23 min 44 s |
| Linux, onto a running OpenShift target kept in sync (Hot), after a 1% change | 256 GB | 6 min 30 s |
| Linux, whole machine onto an empty OpenShift target built in advance, 2 vCPU | 256 GB | 26 min 06 s (RMM and target on the production cluster); 39 min 17 s (RMM and target on the DR cluster) |
| The same at 4 vCPU and 16 GB | 256 GB | 37 min 13 s |
| Linux, onto a `bx2-8x32` {{site.data.keyword.vsi_is_short}} RackWare creates, including creating it | 256 GB | 59 min 56 s to 60 min 10 s |
| The same, `bx2-2x8` | 256 GB | 89 min 36 s |
| Windows Server 2022, onto an empty OpenShift target built in advance | 134 GB | 37 min 22 s |
| Windows Server 2022, onto a `bx2-8x32` {{site.data.keyword.vsi_is_short}} RackWare creates, including creating it | 134 GB | 50 min 14 s |
{: caption="Failover times measured in the RackWare RMM 7.7.4.19 proof of concept" caption-side="bottom"}

## How size and disk speed change RTO
{: #virt-sol-rackware-dr-rto-size}

When the target is already current, RTO hardly grows with size from 3 GB to 34 GB: 2 min 22 s at 34.4 GB against 2 min 09 s to 2 min 23 s at 2.93 GB. It does grow beyond that: a Hot failover of a 256 GB machine took 6 min 30 s. When the whole machine must be written, the write speed of the target sets the RTO. The same 256 GB machine took 26 min 06 s onto OpenShift with the RMM and target on the production cluster, and 39 min 17 s with both on the DR cluster. The cause of the 13-minute difference was not found.

On VPC at 35 GB, **a larger server alone gives nothing, and so does a faster disk alone. You need both.** A `bx2-8x32` with a `general-purpose` data disk took 16 min 34 s, the same as a `bx2-2x8` (16 min 14 s). A `bx2-2x8` with an `sdp` data disk took 14 min 39 s. A `bx2-8x32` with an `sdp` data disk took 7 min 36 s to 8 min 23 s. Either change alone gained 10% or less. An `sdp` boot disk with a `general-purpose` data disk gained nothing (16 min 7 s on `bx2-8x32`), because most of the data goes to the data disk. The target's CPU was 6% to 20% busy on average in the `general-purpose` runs, so CPU is not the cause. The write rates, 45.5 MB/s and 134.8 MB/s, were measured on different disk types as well as different server sizes. Why both changes are needed was not measured. At 256 GB the write rate onto a `bx2-8x32` fell to 84 to 88 MB/s. Size VPC targets for recovery speed, not only for the application.

## Recovery Point Objective
{: #virt-sol-rackware-dr-rpo}

The achievable Recovery Point Objective (RPO) per workload depends on the sync engine, and most of all on how much data a sync has to move.

RackWare's guidance, given in conversation and not in any RackWare manual or knowledge-base article:

* With the default agentless engine (**RWSync**), typical RPO is in the 30-60 minute range, because each replication cycle re-scans the source filesystem snapshot to identify changes.
* With the agent-based engine (**TNG**), typical RPO is in the 10-15 minute range, because the agent maintains a continuous change list and the replication cycle reads that list instead of re-scanning. **On RMM 7.7.4.19 a DR policy cannot turn TNG on.** Every way the proof of concept tried left it off; TNG ran only from a manual sync loop. This RPO range was not reached through a DR policy.

RPO is the sync interval plus the time a sync takes. The RackWare RMM 7.7.4.19 proof of concept measured the time a Stage 1 sync takes, on OpenShift sources with the RMM in the same cluster and no load:

* **Linux, RWSync, source on LVM:** about **21 seconds plus 24 seconds for every GB changed**, on a 23.4 GB machine with 102,048 files. Five measurements fitted this to within 4 seconds. A 5-minute schedule ran 13 cycles with 2 GB changing each cycle, with no drift. **The fixed part grows with the machine.** On a 253 GB machine with 1.36 million files and a 24 GB database file, a sync after a 1% change (2.3 GB) took 3 min 38 s, where the formula for the 23.4 GB machine gives about 76 seconds; a 5% change (10.1 GB) took 7 min 20 s. A second machine with root and data both on LVM gave the same fixed cost, about 20 seconds. At the measured rate, a 30 to 60 minute sync means roughly 75 to 150 GB changed in a cycle. RackWare's range is a statement about data volume, not a limit of the engine.
* **A small change inside a large file costs a read of the whole file.** With `--inplace`, a 100 MB change inside one 10 GB file took 119 seconds against 21 seconds as whole files; the extra is reading the file at about 105 MB/s. A 200 GB database file therefore implies about 30 minutes a sync, however little changed. Without `--inplace`, updating a large file needs free space inside the protected filesystem equal to the file's size, and the sync fails if it is not there.
* **Windows, RWSync:** a sync with nothing changed took about 3 minutes on a Windows Server 2022 machine with 127,000 files, with RackWare's documented antivirus exclusions in place, and 13 min 36 s without them. 1 GB changed took 208 seconds. On Windows the file count, not the size, sets the floor.
* **Windows, TNG:** the same syncs took about 50 seconds and 90 seconds. But see [Sync engine](#virt-sol-rackware-dr-sync-engine) before recovering from a TNG version.
* **Windows, 5-minute schedule, 12 cycles:** without TNG each Stage 1 took about 2 min 55 s (2 min 21 s to 3 min 0 s) and the period held. With TNG, run from a manual loop, the first cycle failed and the next repaired it; the ten clean cycles after that took about 93 seconds each. With Stage 2 to a target after every Stage 1, Stage 2 took 7 to 12 minutes, recovery points came only every 10 to 20 minutes, and several cycles were skipped. A DR policy could not turn TNG on, so a policy ran without TNG every time.
* **Linux, TNG:** no working delta sync was produced.
* **First full copy, same-region link, one machine:** Linux 256 GB took 107 min 46 s to 111 min 25 s, with the data volume at 34.1 to 35.6 MB/s. Windows 134 GB took 86 min 15 s, with `D:` received at 23 MB/s after compression. Going from 2 vCPU and 4 GB to 4 vCPU and 16 GB changed the Linux copy by 0.5%, because one copy is one stream and uses about one core of the source.

On Linux, TNG can remove only the scan, and the scan was about 14 seconds of each sync. The remaining time is moving the changed data.

## RackWare sizing
{: #virt-sol-rackware-dr-sizing}

The following table is from RackWare's RMM v7.7 Planning, Deployment and Prerequisites guide (v1.07), for a generic RMM with 4 vCPU and 32 GB RAM. The figures are unchanged from the v7.4 edition.

Filesystem size, change rate, and network throughput between source and RMM all influence where a given workload lands within these ranges. The sizing table shows how that achievable RPO trades against the number of workloads a single RMM can protect.

| RPO target | Indicative servers per RMM |
| -------------- | -------------- |
| 1 hour or less | Up to 20 |
| 2 hours | Up to 25 |
| 3 hours | Up to 30 |
| 4 hours | Up to 33 |
{: caption="Indicative servers per RMM Server by RPO target, from RackWare RMM v7.7 Planning, Deployment and Prerequisites" caption-side="bottom"}

The RackWare RMM 7.7.4.19 proof of concept measured how many syncs a 4 vCPU RMM moves data for at once. Throughput is per sync, not a total shared across the RMM: two syncs at once each ran at their solo speed. **Five syncs at once each ran about 10% slower and left the RMM's CPU nearly fully used**. A RackWare sync node pulls from the source directly and uses its own CPU, so each sync node adds capacity; the RMM spent about 2% of its CPU directing one. Plan on about five syncs moving data at once per 4 vCPU RMM or sync node. The Planning guide says "up to 20 simultaneous captures or syncs" for the same RMM size; on these measurements that can mean twenty scheduled, not twenty moving data at once. Whether a third sync machine keeps adding capacity was not measured.

## Operational considerations
{: #virt-sol-rackware-dr-operational}

* The RMM license expires if the RMM Server is powered off for more than 8 days. Plan maintenance windows and DR rehearsals accordingly.
* **How the license counts.** The limit is a number of **source** servers. The first operation on a new source server uses a slot; every later operation on that server — sync, capture, failover, failback — is free. Targets never count (RackWare RMM Installation Guide v1.04, section 2.4). The RMM 7.7.4.19 proof of concept confirmed this and added three observations: deleting a source from the RMM does not return its slot; re-registering the same server at the same name and address is free; and a clone of a server, with its own name and address, counts as a new server. Sync nodes used no slot. So a customer who replaces or rebuilds source servers uses slots faster than their server count suggests. **Whether each RMM needs its own licence is not established.** An OADP restore of the RMM onto a second cluster (same account and region, new address, MAC and VPC) kept the licence valid and used no slot. For a time both the original and the copy showed `Valid` on one licence. A restore into another region or account was not tested.
* **Some routine changes break the next failover silently on RMM 7.7.4.19.** After changing a source's target or its failover sync profile, run an Image sync before relying on a failover: a failover reads those settings from the Image's copy taken at the last Image sync, and otherwise fails in seconds with no message on screen. `rw failover-group add-host --image` ignores the Image named and uses the one the host is tied to; set it with `rw host modify <source> --image <image>` and check with `rw failover-group show`. A one-off `rw image sync <image> --target <host>` or `rw host sync <source> --target <host>` quietly changes the source's own target, so the next failover goes to the one-off machine; reset it with `rw host modify <source> --target <usual target>`.
* **Read the job log, not only the status.** Several RMM 7.7.4.19 failures in the proof of concept appeared only in the job log under `/var/log/rackware/by-jobid/`, with the command or the group status giving no reason.
* ZFS Capture Storage is sized to the total Used Space across all protected workloads on one RMM, not per host. In the proof of concept, with at most 10 sources, ZFS space never stopped a sync; **RMM CPU ran out first** when syncs ran together (see [RackWare sizing](#virt-sol-rackware-dr-sizing)). The vendor table's 33-host upper bound was not tested.
* The RMM Server itself is protected by backing up and restoring the whole machine, not by importing a database. See [RMM resilience](#virt-sol-rackware-dr-rmm-resilience).
* Memory pressure varies with workload size and update rate. Workloads with very many small files or very large single files may require a larger RMM profile than the indicative table suggests.
* The sizing table is per RMM Server. A single generic RMM (4 vCPU / 32 GB RAM) protects up to approximately 33 workloads, depending on the average RPO. Larger estates scale horizontally by deploying additional RMM Servers, each protecting its own set of Waves; there is no single-RMM ceiling on the overall solution, only on one RMM. Plan RMM count from the aggregate workload list and the target RPO, and remember that ZFS Capture Storage must be sized to total Used Space across the workloads on that RMM. In the proof of concept CPU, not ZFS space, was the first limit reached. Whether a separate licence is needed for each RMM is not established; see the licence entry in this list.
* Replication moves data across the region boundary on every cycle, and cross-region or egress data transfer on {{site.data.keyword.cloud_notm}} VPC is chargeable. For a high-change-rate estate this can be a material recurring charge independent of compute. Size it from the aggregate per-cycle delta volume and validate against current {{site.data.keyword.cloud_notm}} VPC data-transfer pricing.

## Verification and acceptance criteria
{: #virt-sol-rackware-dr-verification}

Failover, failback, and test failover all use the same RackWare-level acceptance criteria. Application acceptance criteria are workload-specific and out of scope for the architecture.

### RackWare-level checks

RMM's own verification covers the following at the end of an Assign:

* The target workload boots.
* The target workload has working network connectivity on the configured interfaces with the IPs implied by the Network identity mode.
* The target workload accepts the same SSH credentials as the source.

If any of these checks fails, the Assign is not complete and the target is not considered active.

### Application acceptance criteria

The RackWare-level checks confirm that the target workload booted. They do not confirm that the application is up. Application acceptance criteria — database accepting connections, web tier serving traffic, message queue draining, scheduled jobs running — are workload-specific and must be defined per workload as part of the DR plan. RackWare's verification gate is necessary but not sufficient.

### Declaring DR active

The operator declares DR active only after both RackWare-level and application acceptance criteria have been met. The architecture does not automate this declaration. Name the role responsible for the declaration, and the evidence it requires, in the DR plan.

## Compatibility constraints
{: #virt-sol-rackware-dr-compatibility}

The following constraints are component-level compatibility requirements. They are not fit-check criteria — see the applicability section on each scenario page for those.

* Supported source operating systems are listed in RackWare's RMM Planning, Deployment and Prerequisites guide. As of v7.7: RHEL 5.2 through 10.x, CentOS 5.2 through 8.x, Oracle Linux 5.6 through 10.x, AlmaLinux 8, 9 and 10, Rocky Linux 8, 9 and 10, SLES 11, 12 and 15 (no btrfs), Ubuntu 12 through 24, Debian 8 through 13, Amazon Linux 2 and 2023, and Windows 7 through Windows Server 2022. 32-bit versions are supported where they exist. Refer to the RackWare document for the authoritative current list.
* Source servers may use UEFI or BIOS, except RHEL, CentOS and Oracle Linux 5.x, which are not supported on UEFI.
* btrfs file systems are not supported by the sync engines.
* Linux sources must run LVM or device mapper, with free extents of at least 15% of used space in every volume group. Windows sources need VSS shadow storage of 15% of used space (RMM 7.7 Planning, Deployment and Prerequisites guide, sections 7.2.1, 7.2.2 and 7.3.1). See [Data flows](#virt-sol-rackware-dr-data-flow) for what RMM 7.7.4.19 does when a Linux source has no LVM. `rw host show` reports the free-extent percentage.
* Windows sources need the antivirus process and folder exclusions in section 7.3.3 of the Planning guide. Without them, a Windows sync with nothing changed took 4.5 times longer in the RMM 7.7.4.19 proof of concept, with no warning.
* The RMM Server must not have Secure Boot enabled.
* SELinux must be disabled on the RMM Server unless RackWare is engaged for a custom configuration.
* **Dynamically Provisioned VPC targets: volume profile and boot volumes over 250 GB.** Observed on RMM 7.7.4.19 in the PoC, not stated in RackWare's documentation. When the RMM creates a VPC {{site.data.keyword.vsi_is_short}} at Assign, it requests the `sdp` volume profile for every volume it creates, boot and data, and no RMM setting changes that. A customer without access to `sdp` reported that the request fails; the PoC could not reproduce it, because its account can use `sdp`. With the profile changed to `general-purpose` in a test build, {{site.data.keyword.cloud_notm}} limits a boot volume to 250 GB. Within that limit:
    * **Linux:** a source with a boot disk over 250 GB can be recovered by turning on Convert to LVM and setting Provision Disks, which spreads the root file system over a smaller boot disk and extra data disks. Right Size alone does not reduce the boot disk.
    * **Windows:** a source can be recovered only if the used space on `C:`, plus about 1 GB, fits under 250 GB, by using Right Size on `C:` and Provision Disks to set the boot disk. Windows has no equivalent of Convert to LVM. At 252 GB used, the copy failed at 99%. A data disk is not limited in the same way: a Windows source with a 300 GiB data disk was recovered onto a 300 GB `general-purpose` data volume with every file intact.
    * Pre-provisioned targets (Warm and Hot) were not tested for this.

## Failover, failback, and test failover
{: #virt-sol-rackware-dr-failover}

This section describes the architectural shape of failover, failback, and test failover.

## Failover

Failover is an operator decision, not an automatic response to a source outage. The RMM does not detect that the production region has failed and fail over on its own. The DR policy's schedule governs the scheduled Stage 1 replication frequency — for example a sync every hour, or daily at a set time — not an automated failover.

**Failover is run from a failover group, not from the DR policy.** On RMM 7.7.4.19, `rw drpolicy failover` on a Flex DR policy answers `Failover not supported for Flex policies.` A failover group is a separate object: each member names an origin, its Image and its target, and `rw failover-group failover <group>` fails every member over. Failback is run from the same group (RackWare RMM 7.7.4.19). So the failover group, not the DR policy or the Wave, is the failover blast-radius boundary. The proof of concept used the command line; failover from the GUI was not tested. Before an actual failover, confirm there is no connectivity between the source and target environments other than through the RMM, so the recovered workloads do not collide with still-running source workloads.

A transit gateway prefix filter can isolate the DR site this way. In the proof of concept, a deny filter on the DR VPC's gateway connection hid the DR target subnet from production and from nothing else: the RMM, in the DR VPC, still reached both the source and the target on TCP 22, while the source could not reach the target. A change takes about a minute to apply (36 to 73 s measured), so check with traffic, not with the command's return. A RackWare failover through the filter took 7 min 02 s and the failback 7 min 43 s. **The admin VPN also loses the DR subnet** while the filter denies it, and gets it back about 77 s after a permit. Same-region link, one source and one target (RackWare RMM 7.7.4.19).

Failover is the unscheduled operation that brings DR-region targets into service after the source becomes unreachable. On the RackWare side, failover is an Assign that applies the latest staged Image to the target.

* For Dynamically Provisioned targets, Assign autoprovisions the target and applies the Image to it.
* For Pre-provisioned-stopped targets, the target must be started first, by the operator's runbook or other automation. RackWare cannot start it, and a failover onto a stopped target does not run.
* For Pre-provisioned-running targets, RackWare reboots the target into its own boot environment, writes the Image, and reboots the target into the recovered operating system.

## Start ordering within a Wave

A Wave is a scheduling and grouping unit, not an orchestration sequence. At failover the RMM runs the Stage 2 Assign for each host in the Wave. It does not impose a start order or dependency graph across those hosts, so multi-tier applications that require a specific bring-up order — database before application tier, directory before dependent services — are not ordered by the Wave itself. Two patterns address this. First, segment tiers into separate Waves and fail them over in the required order, accepting that this is a manual sequence the DR plan must define. Second, use Stage 2 scripts to enforce ordering or to run the per-tier readiness and reconfiguration steps. On RMM 7.7.4.19, attach them to each host with `rw host config-stage2 --event-script`, which runs. The two failover hooks on a DR policy are accepted and never run (RackWare RMM 7.7.4.19). Either way, start ordering is part of the DR plan, not an automatic property of the Wave.

## Failback

Failback returns the workload to the recovered source environment, or to a different target if the production environment is being modernized rather than restored. RackWare reverses the role assignment: the former DR target becomes the source for the failback sync, and the recovered source (or the new production target) becomes the target. The same data flow architecture applies in reverse, with the same Stage 1 / Stage 2 considerations and the same RPO characteristics that applied to the forward direction.

The RackWare RMM 7.7.4.19 proof of concept observed failback working from OpenShift targets and from VPC {{site.data.keyword.vsi_is_short}} back to OpenShift, for Linux and Windows, in 2 min 37 s to 7 min 42 s for Linux and 9 min 22 s to 10 min 44 s for Windows. At typical size, failback took 10 min 54 s to 12 min 14 s for a 256 GB Linux machine (the source was out of service about 7.5 minutes in the first), and 11 min 19 s for a 134 GB Windows machine. From a VPC {{site.data.keyword.vsi_is_short}} that RackWare created, the same 256 GB Linux machine failed back in 14 min 14 s, with no step by hand. A Pilot Light failback, from a machine RackWare created, took 2 min 20 s: 39 s for Stage 1 and 1 min 41 s for Stage 2. Two things to plan for:

* **Failback reuses the same Image.** The recovered machine is captured into the source's Image, so the Image then holds the DR-side state, and anything written on the original machine after its last sync is overwritten.
* **The recovered machine must meet the source prerequisites**, because it is the source for the failback sync. For a Linux machine recovered onto an OpenShift target built in advance, RackWare left the volume group with no free extents, and failback refused to run until the volume group was extended; the ROVS scenario pages give the step.

## Test failover

A test failover validates that a recovered workload boots cleanly in the DR region without disrupting production or the ongoing replication schedule:

* **Per-server tests**, which Assign a single Image to a single target and validate that target in isolation.
* **Wave-level bubble tests**, which exercise an entire Wave's worth of workloads in a network bubble — a DR-region subnet that re-uses the source CIDR but is declared local to the DR environment and is not advertised outside the bubble.

What the RackWare RMM 7.7.4.19 proof of concept found about RackWare's own test failover (`rw failover-group failover --test-mode`):

* **Other hosts' replication carries on.** Two DR policies on 5-minute schedules kept exact time through a test failover of a third host.
* **Pause the tested host's own DR policy.** RackWare's GUI Operations Guide says a Stage 1 running during the test makes the test's Stage 2 fail.
* **RackWare's test failover makes no test machine and no isolated network.** `--test-mode` ran a Stage 2 into the existing target and nothing else. It does not isolate the target.
* **On a Hot target already kept current, a test failover does nothing.** It marks the host as test-failed-over at once, without a sync, and does not boot, isolate or check the target (GUI Operations Guide section 12.2.1). A Hot target has to be tested another way, such as booting an isolated copy made from snapshots of its disks. The isolation that worked in the proof of concept was built by the operator on OpenShift, not by RackWare: snapshot both disks, restore them as a copy, and apply a NetworkPolicy. Snapshots were ready in 3 to 4 s, the copy answered SSH from a probe after 29 s, it could reach none of the six destinations tested (the RMM's two addresses, the source, the real target, the internet and IBM DNS), and the real target was unchanged.

## Next steps
{: #virt-sol-rackware-dr-next-steps}

* The four scenario pages:
  * [Virtual Servers for VPC DR with RackWare (cross-region)](reference-architecture-vsi-dr-rackware.md)
  * [Virtual Servers for VPC DR with RackWare (from on-premises VMware)](reference-architecture-vsi-dr-rackware-vmware.md)
  * [Red Hat OpenShift Virtualization DR with RackWare (cross-region)](reference-architecture-rovs-dr-rackware.md)
  * [Red Hat OpenShift Virtualization DR with RackWare (from on-premises or other cloud)](reference-architecture-rovs-dr-rackware-hybrid.md)
* [Source-IP retention on {{site.data.keyword.cloud_notm}} VPC](source-ip-retention-vpc-dr.md) — the {{site.data.keyword.cloud_notm}} VPC-platform mechanics behind the Keep Origin and Per-interface-mix network identity modes.
* [Resiliency design considerations](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design) — broader resiliency context including {{site.data.keyword.cloud_notm}} Snapshots, {{site.data.keyword.cloud_notm}} VPC Backup Service, and other DR options alongside RackWare RMM.
* [RackWare migration technical guide](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-migration-design-rmm-guide) — the migration-focused companion (one-time movement onto VPC; Direct Assign data flow).
* RackWare external references:
  * [RackWare Disaster Recovery solution overview](https://www.rackwareinc.com/rackware-platform/disaster-recovery){: external}
  * [RackWare and {{site.data.keyword.cloud_notm}}](https://www.rackwareinc.com/solutions/cloud-environments/rackware-and-ibm){: external}
  * [RackWare Support and Documentation Portal](https://rackware.freshdesk.com/){: external}
* [Deploy the RMM from the {{site.data.keyword.cloud_notm}} Catalog](https://cloud.ibm.com/catalog/content/rackware-rmm-cloud-protect-aa282fc7-58ae-4be3-ad36-0ed68c20cc56-global){: external}
