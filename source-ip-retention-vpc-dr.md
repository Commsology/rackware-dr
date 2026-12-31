---

copyright:
  years: 2025, [{CURRENT_YEAR}]
lastupdated: "[{LAST_UPDATED_DATE}]"

keywords: Disaster Recovery, DR, VPC, source IP, IP retention, Transit Gateway, BYOIP, allow_ip_spoofing, reserved IP, bridge server, floating IP, bubble network

subcollection: virtualization-solutions

authors:
- name: Neil Taylor

production: false

---

{{site.data.keyword.attribute-definition-list}}

# Retain source IP addresses after failover in IBM Cloud VPC
{: #virt-sol-vpc-source-ip-retention}

Keep recovered servers at their original IP addresses after failover or in a test on IBM Cloud VPC, using dual NICs, Transit Gateway and routing controls.
{: shortdesc}

This guide describes the patterns and platform mechanisms that allow disaster-recovery (DR) workloads in {{site.data.keyword.cloud_notm}} {{site.data.keyword.vpc_short}} to remain reachable at their original source IP addresses after failover or during a test. While it is DR and replication product-agnostic, it does mention RackWare RMM DR and OpenText Availability as examples of traffic flows.

## Overview
{: #virt-sol-vpc-source-ip-retention-scope}

There are three models when it comes to accessing workloads during disaster-recovery (DR) failover or testing:

* **Name-level cutover** – This model, also known as retain target network configuration with DNS update, uses different IP addresses in production and DR. Replication traffic is free to flow from source to target over the IP network. Upon test or failover, a DNS name change is instigated that repoints the FQDN to the DR IP address rather than the production IP address. This model is simple and effective and is typically the default in DR replication products.
* **Source-IP retention** – In this model the production IP is used in the DR instance when failed-over or tested. This model is more complicated as it means that there are duplicate CIDRs in the network which need to be segregated in normal usage, with the production CIDRs advertised in the routing domain. On DR failover or test a network "cut-over" is instigated where the production CIDRs are not advertised from the production site and the production CIDRs from the DR site are advertised instead. For partial tests, typically /32 routes are used so that individual servers can be reached.
* **"Bubble-networks"** – Typically used for testing. A bubble network is a network that is not reachable from the production networks, so is isolated and accessed via a dual-homed jump-host. Testers connect to the jump-host, and then to the servers under a DR test.

This guide focuses on using the Source-IP retention model in {{site.data.keyword.cloud_notm}} VPC.

The dual-NIC example on this page was not run end to end in the RackWare RMM 7.7.4.19 proof of concept, which used OpenShift Virtualization sources in one region. Statements marked as observed come from that proof of concept.
{: note}

## Terms used in this page
{: #virt-sol-vpc-source-ip-retention-terms}

- **Source-IP retention:** the recovered server comes up at the address its source had, so clients need no change.
- **Dual-NIC design:** each protected server has two network interfaces. One carries the address that is kept, and one carries replication traffic on a separate range.
- **Transit Gateway:** the IBM Cloud service that connects VPCs in the same or different regions and advertises their address prefixes to each other.
- **Address prefix:** a range of addresses that a VPC owns. A Transit Gateway advertises it to the other connections.
- **Virtual network interface (VNI):** an IBM Cloud VPC object that holds a server's reserved address and its MAC address.
- **Direct Link:** the IBM Cloud service that connects an on-premises network to IBM Cloud over a private link.
- **BGP:** the Border Gateway Protocol, with which sites advertise address ranges to each other.
- **Bridge:** RackWare's name for a device that performs NAT so that the same address can exist on both sides of the replication link. It is not a layer 2 bridge.

## When source-IP retention is required
{: #virt-sol-vpc-source-ip-retention-when}

The recurring drivers that force source-IP retention rather than name-level cutover include the following:

* Legacy applications with hard-coded IP references in configuration files, connection strings, or license files that cannot be modified or reissued.
* Kerberos, Active Directory, or other identity systems whose trust paths are pinned to stable addresses, where the cost of re-establishing trust at failover is unacceptable.
* Internal DNS that is not authoritatively re-pointed at failover, leaving stale records in caches and resolvers for longer than the recovery time tolerance. In Name-level cutover, RTO is bounded by the worst-case DNS cache expiry on the clients. Some Java runtimes, some embedded devices, and some legacy applications cache DNS results for the lifetime of the process and ignore TTL. Sometimes these issues rule out Name-level cutover and source-IP retention is needed.
* Firewall, security-group, or partner-system rules that whitelist specific source addresses, where coordinating the change at failover is impractical.
* Compliance or audit requirements that pin workloads to documented addresses.

Workloads that meet none of these criteria use name-level (DNS) cutover; the operational cost of the retention designs in this page is not justified for them.

## VPC constraints that shape the design
{: #virt-sol-vpc-source-ip-retention-constraints}

The following facts about VPC networking need to be understood, as they shape the source-IP retention pattern in VPC:

* A VPC is a routing domain. It contains an implicit router that contains system and custom routing tables. While a user can define certain elements of routing operations via custom routing tables, other elements cannot be configured.
* When a VPC is attached to a Transit Gateway, it advertises its address prefixes — the per-zone parent CIDR blocks — by default, not the individual subnet CIDRs. To advertise specific routes, for example a more-specific prefix, use a custom routing table with routes flagged to advertise and the table's `advertise_routes_to` set to the Transit Gateway.
* An IP address is bound to the platform, not just set in the guest OS. A {{site.data.keyword.vsi_is_short}}'s IP addresses are bound to a Virtual Network Interface (VNI) and must be allocated from the attached subnet's CIDR. Reserved IP addresses are used to allocate IP addresses from a subnet.
* A VNI has a primary IP address and can have one or more secondary IP addresses. Secondary IP addresses allow multiple IP addresses from the same subnet to be associated with the same MAC address. These secondary IP addresses can then be consumed by the interface in the {{site.data.keyword.vsi_is_short}} OS. They are typically added as additional or alias IPs on, say, `eth0`. They do not appear as separate OS interfaces, and they are not applied automatically, therefore you must configure each secondary IP manually inside the guest OS.
* Virtual IP (VIP), which is defined as an IP and MAC address pairing that the guest moves between servers itself (GARP/L2), is not permissible in VPC. Moving a secondary IP between servers for failover is supported, via VPC API operations, but the MAC does not float with a reassigned IP the way it does on traditional networks.
* By default, {{site.data.keyword.cloud_notm}} VPC runs an IP-spoofing check on each VNI which drops outbound packets whose source IP is not one of the addresses assigned to that VNI (its primary IP plus any secondary IPs). Setting `allow_ip_spoofing = true` disables the check.
* In IP networking, the same IP cannot be live in two places within one routing scope. In DR you want the source's IP on the recovered target, but during steady-state replication the source still owns that address so it cannot be used by the target.
* While not VPC specific, it is worth remembering that for a destination inside its own subnet's CIDR, a {{site.data.keyword.vsi_is_short}} or VPC does not route the packet at all. The guest OS treats the address as "on-link", so resolves it to a MAC address by ARP, and puts the frame straight onto the VPC subnet. VPC custom routes act only on traffic that leaves the subnet, so they cannot steer an in-subnet address elsewhere.
* A duplicate IP address cannot be resolved two different ways inside one routing table. Therefore, every IP retention design is, at heart, a way to keep these identical addresses out of each other's routing scope.
* VPC is a layer-3 network and does not provide a layer-2 segment. Broadcast and multicast are not forwarded, unknown-unicast is not flooded (the "BUM" traffic of a traditional L2 network), and a gratuitous ARP from a guest has no effect because the fabric maps each IP to a VNI rather than learning addresses from ARP. ARP resolution still works, but it is answered by the VPC's ARP proxy, not by the peer {{site.data.keyword.vsi_is_short}} over an L2 broadcast.

## Replication models
{: #virt-sol-vpc-source-ip-retention-patterns}

There are two patterns for replication.

* **Centralized-appliance replication** — RackWare RMM uses this model, where a central appliance reaches both the source and the target over the network. The source and target cannot be configured to use the same IP. You must either:
   * Give the target a dedicated replication NIC on a non-overlapping subnet, or
   * Use a Bridge or NAT host that aliases, NATs, or GRE-tunnels the source.
* **Agent-based replication** — for example OpenText Availability. Source and target agents replicate directly. While the product allows the target to keep its own IP during replication and assume the source IP only at failover (network failover mode), it does not interact with VPC, so the OS IP changes but the VPC subnet and VNI have not, which breaks connectivity to the target. The solution is to give the target a dedicated replication NIC on a non-overlapping subnet.

## IP retention design
{: #virt-sol-vpc-source-ip-retention-design}

In a source-IP retention design, you need to ensure that:

* In normal usage:
   * There is connectivity between source and target to allow replication.
   * Workload traffic is routed to the production site.
* In DR failover:
   * Workload traffic is routed to the DR site.
* In test:
   * There is connectivity between source and target to allow replication.
   * Workload traffic is routed to the DR site for test instances.
   * Workload traffic is routed to the production site for workloads not being DR tested.

IP retention designs in VPC need to balance the needs of the replication products and the constraints of the VPC network.

* The DR-region subnet declares the same CIDR as the source subnet, or a slice that includes the protected source addresses, and each source IP is reserved as a primary IP on the corresponding target subnet and allocated to a VNI.
* A replication subnet is created in the production region and another in the DR region. These subnets have unique CIDRs.
* A global Transit Gateway is used to allow replication traffic between the source and target VPCs hosted in different regions.
* The global Transit Gateway is configured so the source and target CIDRs are not advertised between regions, only the replication subnets are advertised.

## Dedicated replication NICs
{: #virt-sol-vpc-source-ip-retention-replication-nics}

Both the source and target {{site.data.keyword.vsi_is_short}} require a dedicated replication NIC. At a minimum the {{site.data.keyword.vsi_is_short}} require:

* A production NIC that carries the retained IP. This NIC is used for normal traffic to and from the source {{site.data.keyword.vsi_is_short}}. On the target {{site.data.keyword.vsi_is_short}} it only receives traffic in the testing or failed-over states.
* A replication NIC on the separate, non-overlapping replication subnet.

A source whose default route uses another network does not answer an RMM in another VPC. The replies leave by the wrong card and are lost. Route the RMM's subnet through the VPC card. Observed on an OpenShift virtual machine whose default route used the pod network.

## Bridge or NAT host option for centralized-appliance replication
{: #virt-sol-vpc-source-ip-retention-bridge}

When a centralized appliance, such as RackWare RMM, is being used there is an optional pattern using a Bridge or NAT host.

The Bridge or NAT host is a {{site.data.keyword.vsi_is_short}}, hosted in the production VPC alongside the source servers. The Bridge or NAT host presents the source's real IP to the appliance as an alias address on a separate subnet. Only the alias subnet is advertised across the Transit Gateway; the real source CIDR is not. A custom route in the production VPC sends alias-bound traffic from the RMM server to the Bridge or NAT host as its next hop. The Bridge or NAT host's VNI has anti-spoofing disabled so it can forward on behalf of the source addresses.

There is a GRE variant to this option where GRE is used to "hide" the alias IP addresses from the VPC and Transit Gateway routing. The VPC and Transit Gateway then route only the tunnel endpoints of the Bridge or NAT and RMM {{site.data.keyword.vsi_is_short}}, and not the alias CIDRs. GRE between {{site.data.keyword.vsi_is_short}} requires IP protocol 47 to be permitted in security-group and network-ACL rules.

## Default advertisement
{: #virt-sol-vpc-source-ip-retention-advertisement-default}

When a VPC is attached to a Transit Gateway, or to a Direct Link 2.0 gateway directly, the following prefixes are advertised across the attachment by default:

* The VPC's address prefixes — the parent CIDR blocks defined per zone. Subnets carved from an address prefix are reachable because they sit inside an advertised range; the subnet CIDRs themselves are not advertised as discrete routes.
* Custom routes in any VPC routing table that are flagged as advertised. Custom routes default to not advertised, in which case they affect only intra-VPC routing and never cross the Transit Gateway or Direct Link boundary.

Site-to-site VPN connections advertise differently by mode:

* A policy-based VPN connection uses explicit Local and Peer CIDR lists as IPsec traffic selectors, so only those CIDRs are reachable and there is no dynamic advertisement.
* A route-based VPN relies on VPC routing rather than IPsec traffic selectors. Without BGP it uses static routes in the VPC routing table. With BGP (route-based dynamic routing), the VPN gateway is attached as a spoke to a Transit Gateway. eBGP runs between the VPN gateway and the on-premises peer over the tunnel (you configure an ASN), the VPN gateway and the Transit Gateway exchange the learned routes over GRE, and the Transit Gateway distributes them into the VPC. Retention is therefore enforced through BGP route advertisement and Transit Gateway route control, not a fixed local-CIDR list.

## Advertisement by retention mode
{: #virt-sol-vpc-source-ip-retention-advertisement-posture}

| Prefix | DNS-based cutover (no retention) | Source-IP retention | Bubble-test subnet |
| -------------- | -------------- | -------------- | -------------- |
| Source application CIDR | May be advertised between regions; no IP collision because the target uses its own DR-region IP. | Not advertised between regions in steady state. Toward the corporate network: with BGP, advertised from the production site with the higher preference; with static routes, not advertised, and a static route points to production. | Subnet re-uses the source CIDR; remains local to the DR-region VPC and must not be advertised. |
| DR-region target workload CIDR | May be advertised between regions. | Not advertised between regions in steady state. Toward the corporate network: with BGP, advertised from the DR site in steady state too, with the lower preference; with static routes, not advertised, and the static route is re-pointed to DR at failover. | Subnet re-uses the source CIDR; remains local to the DR-region VPC and must not be advertised. |
| Replication CIDRs | Not required, as replication can use workload subnets. | Advertised between regions. Required for cross-region replication traffic. | Not advertised. |
{: caption="Prefix advertisement by retention mode" caption-side="bottom"}

## Enforcement points
{: #virt-sol-vpc-source-ip-retention-advertisement-enforcement}

Three enforcement points produce the steady-state non-advertisement of the source CIDR. The choice depends on operational preference and on how much of the failover runbook touches routing.

| Enforcement point | How it works | When to choose |
| -------------- | -------------- | -------------- |
| Transit Gateway connection export filter | A deny rule on the source-region VPC's Transit Gateway connection for the source CIDR. The CIDR remains in the VPC's address prefixes but is not exported to the Transit Gateway. The deny rule is removed at failover. Observed with RMM 7.7.4.19 on OpenShift virtual machines in one region: the filter takes about 1 minute to apply, a RackWare failover through it took 7 min 02 s, and the admin VPN also loses the DR subnet. | Default choice. The VPC retains a complete address-prefix layout, and the filter localizes the intent to "do not cross between regions". Easiest to audit because the filter explicitly names the excluded prefix. |
| Direct Link BGP export filter | When a Direct Link is in the path, typically for on-premises connectivity, apply BGP export filters at the Direct Link gateway to control which prefixes leave the {{site.data.keyword.cloud_notm}} environment to on-premises. | Required when on-premises routing is the cutover point and the source CIDR must be announced from only one site at a time. Combined with the Transit Gateway filter rather than used in place of it. |
| Site-to-site VPN (Local CIDR list, or BGP Advertised CIDRs) | For a policy-based VPN, omit the source CIDR from the connection's Local CIDR list so it is never offered to the peer. For a route-based VPN that uses BGP, omit it from the gateway's Advertised CIDRs (and from the routes redistributed through Transit Gateway). Static-route route-based VPNs are controlled through the VPC routing table. | Required when site-to-site VPN, rather than Direct Link, is the cutover path. |
{: caption="Enforcement points for steady-state non-advertisement of the source CIDR" caption-side="bottom"}

## Example design
{: #virt-sol-vpc-source-ip-retention-example}

To assist in knowledge transfer, the following example is used, as shown in the diagram that follows. Every protected {{site.data.keyword.vsi_is_short}} has two NICs: a workload (failover) NIC that keeps the same IP on the source and the target, and a replication NIC on a different, routable CIDR that carries the replication and control traffic.

![Dual-NIC source-IP retention design, showing the workload (failover) NIC keeping the same IP on source and target and the replication NIC on a separate routable CIDR](images/vpc-dr-dual-nic-retained-ip.drawio.svg "Dual-NIC source-IP retention design")
{: caption="Figure 1. Dual-NIC source-IP retention design" caption-side="bottom"}

[Download the editable diagram (draw.io SVG)](images/vpc-dr-dual-nic-retained-ip.drawio.svg).

Bold items are the target side and the replication path. Grey items are the production side.

1. Replication traffic crosses between the replication NICs, which sit on different, routable CIDRs.
2. Transit Gateway prefix filters keep the workload subnet 10.10.1.0/24 off the gateway.
3. The failover NIC on the target keeps 10.10.1.50, the same address as the source. A security group and a network ACL block its traffic until failover.

## Source (production VPC)
{: #virt-sol-vpc-source-ip-retention-example-source}

Two subnets exist in the source VPC:

* A replication subnet with a CIDR different from the target (example 10.20.1.0/24).
* A production subnet (example 10.10.1.0/24).

The source {{site.data.keyword.vsi_is_short}} exposes interfaces on both subnets:

* The source's replication-subnet interface uses a reserved IP (example 10.20.1.50).
* The source's production (failover) interface uses a reserved IP (example 10.10.1.50).

## Target (DR VPC)
{: #virt-sol-vpc-source-ip-retention-example-target}

Two subnets exist in the target VPC:

* A replication subnet with a CIDR different from the source (example 10.30.1.0/24).
* A failover subnet with a CIDR matching the source's production subnet (example 10.10.1.0/24).

The target {{site.data.keyword.vsi_is_short}} exposes interfaces on both subnets:

* The target's replication-subnet interface uses a reserved IP (example 10.30.1.50).
* The target's failover interface is reserved using the same IP the source uses (example 10.10.1.50). This IP is a reserved IP on the VNI, so VPC's anti-spoofing check permits it; the OS does not need to add it.

The target {{site.data.keyword.vsi_is_short}} runs continuously (Hot pattern), so the failover interface is configured with 10.10.1.50 at all times, the same address the source is using. To stop that duplicate address from being active on the network in normal operations, security groups and network ACLs on the failover interface block all inbound and outbound traffic. The interface is addressed but silent until failover.

## Replication global Transit Gateway
{: #virt-sol-vpc-source-ip-retention-example-tgw}

A global Transit Gateway is deployed in the DR region. It has two connections, one to the production VPC and one to the DR VPC. It is configured so that only the replication subnets are advertised; connection prefix filters deny the workload subnet (10.10.1.0/24) on both connections. A filter of this kind was applied in about 1 minute in the PoC, same region.

Replication traffic flows between the source's replication interface (10.20.1.50) and the target's replication interface (10.30.1.50) across the global Transit Gateway. The workload addresses never traverse it.

## Client access and failover routing
{: #virt-sol-vpc-source-ip-retention-example-routing}

Each VPC connects to the corporate network through a Local Transit Gateway and an on-premises router over {{site.data.keyword.cloud_notm}} Direct Link:

* Each Local Transit Gateway advertises its VPC prefixes to its on-premises router and injects a default route (0.0.0.0/0) from on-premises into the VPC.
* The on-premises routers advertise 0.0.0.0/0 into the Local Transit Gateways and re-advertise the replication subnets to the corporate network (optional for the production side). They do not pass the workload CIDR between the two Local Transit Gateways: only 0.0.0.0/0 goes inbound to the VPCs, and the workload CIDR is advertised only toward the corporate network. This keeps the duplicate workload CIDR from being injected back into either VPC.

Both sites present the workload CIDR (10.10.1.0/24) to the corporate network, so which site receives client traffic is decided by routing, in one of two ways:

* **Option 1 — BGP.** Both sites advertise 10.10.1.0/24, with the production route given higher BGP preference. In normal operations the corporate network prefers production. If the production site fails, its advertisement is withdrawn and BGP reconverges automatically onto the DR advertisement, with no manual routing step. The security groups and network ACLs on the DR failover interface must still be opened. For test, one or more /32 host routes are advertised from DR; longest-prefix-match steers just those hosts to DR while the rest of 10.10.1.0/24 stays at production.
* **Option 2 — Static routes.** The workload subnet is not advertised to the corporate network. A static route for 10.10.1.0/24 points to the production VPC in normal operations; failover is performed by re-pointing that static route to the DR VPC. For test, one or more /32 static routes are added, pointing to the DR site.

### In normal operations
{: #virt-sol-vpc-source-ip-retention-example-normal}

* The source {{site.data.keyword.vsi_is_short}} serves clients on 10.10.1.50 through its production interface. Replication uses its replication interface (10.20.1.50). RackWare RMM runs a periodic file-level sync. An agent-based product sends a continuous stream of writes.
* The target {{site.data.keyword.vsi_is_short}} runs and receives the replicated data on its replication interface (10.30.1.50). Its failover interface holds 10.10.1.50, but the security groups and network ACLs on that interface block all traffic, so the duplicate address is dormant: no client traffic, and the running DR {{site.data.keyword.vsi_is_short}} cannot reach corporate services (for example Active Directory) with the duplicate source IP.
* The corporate network reaches the workload at the production site, because routing prefers production (BGP preference, or a static route to production).
* The global Transit Gateway advertises only the replication subnets.

### In failover
{: #virt-sol-vpc-source-ip-retention-example-failover}

* The DR orchestration applies the source's system state (hostname, machine identity, applications) at cutover. The agent does not add an IP at the OS level; the IP is already bound, by VPC, on the failover interface.
* The security groups and network ACLs on the target's failover interface are opened, so 10.10.1.50 now carries production traffic in the DR VPC.
* Routing moves the workload to DR: with BGP, production routes have been withdrawn and the corporate network has already reconverged on the DR advertisement automatically; with static routes, the 10.10.1.0/24 route is re-pointed to the DR VPC manually.
* Clients reach the recovered workload at the same 10.10.1.50, now running in the DR site.

### In test
{: #virt-sol-vpc-source-ip-retention-example-test}

* A test copy is brought up without disturbing production or replication.
* One or more single IP addresses are steered to DR: advertise one or more /32 host routes from DR (BGP), or add one or more /32 static routes to DR. Longest-prefix-match sends just those hosts to DR; the rest of 10.10.1.0/24 continues to resolve to production.
* The DR orchestration test failover brings the recovered instance up in isolation. Production keeps running and replication continues uninterrupted. Security groups on the failover interface are opened only for the test.

### In failback
{: #virt-sol-vpc-source-ip-retention-example-failback}

* After the production site is restored, the DR orchestration job is reversed: the now-active DR {{site.data.keyword.vsi_is_short}} becomes the source and the recovered production {{site.data.keyword.vsi_is_short}} becomes the target. Replication runs DR-to-production over the replication interfaces (10.30.1.50 to 10.20.1.50).
* When ready to return, cut back: the DR orchestration applies state on the production {{site.data.keyword.vsi_is_short}}, the security groups and network ACLs on the production failover interface are opened, and routing preference is restored to production (BGP preference back to production, or the static route re-pointed to production).
* The original direction is re-established (production as source, DR as target), and the DR failover interface is blocked again by security groups and network ACLs.

## Next steps
{: #virt-sol-vpc-source-ip-retention-next-steps}

* [Cross-region VPC DR for virtual servers with RackWare RMM](reference-architecture-vsi-dr-rackware.md) places this design in the full cross-region architecture.
* [RackWare RMM disaster recovery architecture on IBM Cloud](reference-architecture-rackware-dr.md) describes the network identity modes this page implements.

## References
{: #virt-sol-vpc-source-ip-retention-references}

* [About Transit Gateway](/docs/transit-gateway?topic=transit-gateway-about)
* [About Direct Link](/docs/dl?topic=dl-dl-about)
* [About floating IPs for VPC](/docs/vpc?topic=vpc-fip-about)
* [About Virtual Network Interfaces](/docs/vpc?topic=vpc-vni-about)
* [About security groups](/docs/vpc?topic=vpc-using-security-groups) — custom IPv4 protocols, including GRE.
* [Resiliency Design for VPC virtual servers](/docs/virtualization-solutions?topic=virtualization-solutions-virt-sol-vpc-vpc-resiliency-design)
