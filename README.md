# Disaster recovery with RackWare on IBM Cloud

This repository holds reference architectures and a blog series on disaster recovery (DR) with RackWare Management Module (RMM) on IBM Cloud. They cover cross-region DR for IBM Cloud VPC virtual servers, DR from on-premises VMware to VPC, cross-region DR for Red Hat OpenShift Virtualization Service on IBM Cloud (ROVS), hybrid DR into ROVS, and keeping the source IP address after failover.

This is documentation, not software. It is not an IBM product and not a RackWare product. IBM and RackWare do not support or endorse it. RackWare is a trademark of RackWare, Inc.

## Status

The pages describe RackWare RMM version 7.7. The measured figures come from a proof of concept on RMM 7.7.4.19, run in September and October 2026. That proof of concept tested ROVS to ROVS and ROVS to VPC. It did not test a VPC, VMware or other external source. Each page says what it did not test. Treat the designs as a starting point and test them in your own environment before you rely on them.

## What is here

- `index.md`: the start page. It lists the pages in reading order and defines the terms.
- `reference-architecture-rackware-dr.md`: the hub. The design that all scenarios share, with sizing, failover, failback and test failover.
- `reference-architecture-vsi-dr-rackware.md`, `reference-architecture-vsi-dr-rackware-vmware.md`, `reference-architecture-rovs-dr-rackware.md`, `reference-architecture-rovs-dr-rackware-hybrid.md`, `source-ip-retention-vpc-dr.md`: one page for each scenario.
- `blogs/`: a five-part blog series.
- `images/` and `blogs/images/`: the diagrams, as draw.io SVG files. You can open them in diagrams.net and edit them.

## Requirements

You need nothing to read the pages. To follow the designs you need a RackWare RMM licence from RackWare and an IBM Cloud account. This repository contains no RackWare software, licence or vendor documents.

## How to use it

Start with `index.md`, then read the hub page, then the page that matches your source and target. The pages are Markdown. They use IBM Cloud documentation tags such as `{{site.data.keyword.cloud_notm}}`, which stand for the words "IBM Cloud". The same pages are published, rendered, on the site below.

## Read it on the site

<https://www.commsology.com/dr/rackware/>

## Licence

Apache License 2.0. See `LICENSE`.

## Contributions

This repository is published from a private source repository, and each publish replaces its files. Pull requests and issues are not accepted here. To contact the author, use the contact details on <https://www.commsology.com>.
