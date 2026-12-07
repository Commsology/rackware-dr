# Plan disaster recovery on IBM Cloud with RackWare RMM

Choose a RackWare RMM disaster recovery design for IBM Cloud with six reference pages and a five-part blog series, listed here in reading order.

RackWare Management Module (RMM) copies the file system of a running server to a recovery site and can start the copy there. It works at the guest operating system level, so the source can be an IBM Cloud VPC server, an OpenShift Virtualization virtual machine, a VMware or Hyper-V virtual machine, a bare metal server or a server in another cloud. The target is a virtual server for VPC or an OpenShift Virtualization virtual machine on IBM Cloud.

This section holds the reference architectures and the blog series for those designs. It covers RackWare RMM version 7.7. Measured figures on the pages come from a proof of concept on RMM 7.7.4.19, and each page says what that proof of concept did not test.

![RackWare DR modes: in-cloud and hybrid, for VPC and ROVS targets](images/rackware-dr-modes.drawio.svg)

[Download the editable diagram (draw.io SVG)](images/rackware-dr-modes.drawio.svg).

Bold items are the RackWare components in the DR region. Grey frames are the source environments.

1. The RMM Server, in the DR region in every mode.
2. Stage 1: the RMM copies each source over SSH.
3. Stage 2: an Assign applies the Image to a VPC virtual server or an OpenShift Virtualization virtual machine.

## Terms used in this section

- **RMM (RackWare Management Module):** the server that runs RackWare. It holds the configuration database, the sync engine, the GUI, the REST API and the CLI.
- **Image:** the single copy of a source file system that the RMM holds on its ZFS Capture Storage.
- **Stage 1:** the capture. The RMM copies changed bytes from the source into the Image on a schedule.
- **Stage 2 (Assign):** the write. The RMM applies the Image to a target.
- **Wave:** a group of source servers that RackWare schedules together. It is a scheduling unit, not a consistency boundary.
- **ROVS:** Red Hat OpenShift Virtualization Service on IBM Cloud.
- **Hot, Warm and Pilot Light:** the three states a target can be in while nothing is wrong. Hot runs and is kept current. Warm is built and switched off. Pilot Light does not exist until failover.

## Where to start

Read the hub page first. It defines the shared design. Then read the scenario page that matches your source and target.

## Reference architectures

1. [RackWare RMM disaster recovery architecture on IBM Cloud](reference-architectures/reference-architecture-rackware-dr.md): the design that all four scenarios share, with sizing, failover, failback and test failover.
2. [Cross-region VPC DR for virtual servers](reference-architectures/reference-architecture-vsi-dr-rackware.md): VPC in one region to VPC in a second region.
3. [DR from on-premises VMware to IBM Cloud VPC](reference-architectures/reference-architecture-vsi-dr-rackware-vmware.md): an external source to VPC virtual servers.
4. [Cross-region OpenShift Virtualization DR](reference-architectures/reference-architecture-rovs-dr-rackware.md): ROVS in one region to ROVS in a second region.
5. [Hybrid DR to OpenShift Virtualization](reference-architectures/reference-architecture-rovs-dr-rackware-hybrid.md): an external source to ROVS.
6. [Retain source IP addresses after failover in IBM Cloud VPC](reference-architectures/source-ip-retention-vpc-dr.md): the dual-NIC and Transit Gateway design that keeps the production address.

## Blog series

1. [How RackWare RMM protects any workload on IBM Cloud](blogs/01-how-rackware-works.md)
2. [Hot, Warm or Pilot Light: what you pay when DR is idle](blogs/02-hot-warm-pilot-light.md)
3. [Plan cross-region DR for Virtual Servers for VPC](blogs/03-cross-region-vpc.md)
4. [DR first, migrate later: IBM Cloud in a VMware exit](blogs/04-vmware-exit.md)
5. [Keeping your IP addresses after failover on IBM Cloud VPC](blogs/05-keeping-your-ip.md)

## Where these come from

- RackWare RMM 7.7 Planning, Deployment and Prerequisites guide, Installation Guide and GUI Operations Guide.
- RackWare RMM Replication Process and Best Practices guide, version 2.7.
- IBM Cloud documentation pages linked from each reference page.
- A RackWare RMM 7.7.4.19 proof of concept on OpenShift Virtualization and VPC.
