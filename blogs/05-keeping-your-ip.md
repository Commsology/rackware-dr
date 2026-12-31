# Keeping your IP addresses after failover on IBM Cloud VPC

Keep the original IP address on a recovered server in IBM Cloud VPC with RackWare RMM, using two network interfaces and Transit Gateway prefix filters.

Most DR designs change the address. The recovered server comes up in the DR site
with a DR-site IP, DNS is updated, clients follow the name. It is simple and well
understood, and it is the default choice.

Sometimes you cannot use it. This post is for architects who have hit one of those
cases on IBM Cloud VPC, where the platform behaves differently from the networks
this problem was originally solved on. The proof of concept behind this series did
not test a VPC source, so the two-interface design below has not been run end to end.
Test it before you rely on it.

## Terms used in this post

- **Source-IP retention:** the recovered server comes up at the address its source had, so clients need no change.
- **Dual-NIC design:** each protected server has two network interfaces. One keeps the production address and one carries replication traffic on its own range.
- **Transit Gateway:** the IBM Cloud service that connects VPCs in different regions and advertises their address prefixes to each other.
- **Direct Link:** the IBM Cloud service that connects an on-premises network to IBM Cloud over a private link.
- **BGP:** the Border Gateway Protocol, with which sites advertise address ranges to each other.
- **Security group and network ACL:** the two VPC rule sets that allow or block traffic to an interface.

## First, check you actually need this

Retention costs you operational complexity for the life of the system. Use it only
when one of these applies.

- Hard-coded addresses in configuration files, connection strings or license files
  that cannot be changed or reissued.
- Kerberos or Active Directory trust paths pinned to addresses, where
  re-establishing trust at failover is unacceptable.
- DNS you do not fully control. Some Java runtimes, some embedded devices and some
  older applications cache a resolved address for the life of the process and ignore
  TTL. If you have those, your recovery time is bounded by process restarts, not by
  DNS.
- Whitelists on firewalls or partner systems keyed to specific addresses.
- Compliance requirements that pin workloads to documented addresses.

If none of those apply, use DNS.

## Why VPC makes this harder than it used to be

On a traditional network you moved an address by moving it. The server came up, sent
a gratuitous ARP, and the switches learned the new location.

VPC is a layer-3 network. There is no layer-2 segment to do that on.

| What you could rely on | What VPC does |
|---|---|
| Set the IP in the guest OS | Addresses bind to a Virtual Network Interface and must come from the attached subnet. Setting it in the OS alone achieves nothing |
| Gratuitous ARP moves an address | The fabric maps each address to an interface. ARP is answered by a proxy, and GARP has no effect |
| A floating VIP the guest moves itself | Not possible. You can reassign a secondary address through the API, but the MAC does not travel with it |
| Send from any source address | Anti-spoofing drops outbound packets whose source is not assigned to that interface |
| Route around a local address | For a destination inside its own subnet the guest treats it as on-link. VPC routes only act on traffic leaving the subnet |

Underneath all of it sits the constraint that shapes every design: **the same
address cannot be live in two places in one routing scope.** During normal running
your production server owns that address. The DR copy cannot also have it.

Every retention design is a way of keeping two identical addresses out of each
other's routing scope until you want one to take over.

## The design that works: two interfaces per server

Give every protected server a **workload interface** carrying the retained address —
identical on production and DR — and a **replication interface** on a different,
routable range.

That separation is what makes the rest possible. Replication never touches the
duplicated address.

![Dual-NIC source-IP retention design. Each protected server has a workload interface carrying the retained IP address, which is identical on the production and DR servers, and a separate replication interface on its own unique address range. Only the replication ranges are advertised between regions. On the DR side the workload interface is addressed but blocked by security groups until failover.](images/05-dual-nic-retained-ip.drawio.svg)

[Download the editable diagram (draw.io SVG)](images/05-dual-nic-retained-ip.drawio.svg).

Bold items are the target side and the replication path. Grey items are the production side.

1. Replication traffic crosses between the replication NICs, which sit on different, routable CIDRs.
2. Transit Gateway prefix filters keep the workload subnet 10.10.1.0/24 off the gateway.
3. The failover NIC on the target keeps 10.10.1.50, the same address as the source. A security group and a network ACL block its traffic until failover.

*The retained address exists on both sides. Only the replication ranges cross between regions.*

It is easier to follow with real numbers. Say production runs in 10.10.1.0/24 and
the server you care about is 10.10.1.50.

| | Production side | DR side |
|---|---|---|
| Workload subnet | 10.10.1.0/24 | **10.10.1.0/24** — the same range, declared again |
| The server's workload IP | 10.10.1.50 | **10.10.1.50** — the same address, reserved and dormant |
| Replication subnet | 10.20.1.0/24 | 10.30.1.0/24 |
| The server's replication IP | 10.20.1.50 | 10.30.1.50 |

A global Transit Gateway connects the two regions and advertises **only** the
replication subnets. Replication runs 10.20.1.50 to 10.30.1.50. The duplicated
10.10.1.0/24 never crosses it.

On the DR side, 10.10.1.50 exists on the interface from day one, and security groups
and network ACLs block every packet in and out of it. At failover you open those
rules and the address goes live.

### The dormant address is doing something useful

Leave those rules open and the DR copy of 10.10.1.50 can reach your corporate
network while the production 10.10.1.50 is still serving users. Two machines, one
address, both talking to your domain controllers. The blocked rules are what make
this design safe, not merely tidy.

## Deciding where client traffic goes

Both sites present the same range to your corporate network. Routing decides which
one receives traffic.

**BGP.** Both sites advertise the range, production with higher preference. If
production fails its advertisement is withdrawn and the network reconverges on DR
automatically, with no manual routing step. You still open the security groups and
network ACLs on the DR interface. For a partial test, advertise a /32 host route
from DR — longest-prefix-match steers that one server while everything else stays at
production.

**Static routes.** The range is not advertised. A static route points at production,
and failover means re-pointing it. Tests use /32 static routes.

BGP is the better answer if you have it, because the routing change needs only the
loss of an advertisement, not a task someone has to remember.

## Where to enforce non-advertisement

| Enforcement point | How it works | When to use it |
|---|---|---|
| Transit Gateway connection filter | A deny rule for the source range on the production VPC's connection, removed at failover | The default. Easy to audit, because the filter names the excluded range |
| Direct Link BGP export filter | Controls which prefixes leave IBM Cloud toward on-premises | When on-premises routing is the cutover point. Use alongside the Transit Gateway filter, not instead of it |
| VPN local CIDR list or advertised CIDRs | Omit the range so it is never offered to the peer | When a site-to-site VPN is the cutover path |

## Testing

The safe pattern is a subnet in the DR VPC that re-uses the production range, is
declared local to that VPC, and is never advertised. Testers reach it through a
dual-homed jump host. Production keeps running. Replication keeps running.

Get this right before the first test. A test server that reaches your production
domain controllers will register itself there, and the cleanup is tedious and
public.

## Summary

Work through these in order:

1. **Prove you need retention.** Most workloads do not. The complexity is permanent.
2. **Give every protected server a second interface** for replication, on its own
   range.
3. **Decide BGP or static routes now**, because it changes who does what at
   failover and whether failover needs a human at all.
4. **Block the dormant interface with security groups and network ACLs** before the
   DR server ever runs.
5. **Build the isolated test subnet before the first test**, not after it.

## Next steps

- [Retain source IP addresses after failover in IBM Cloud VPC](../source-ip-retention-vpc-dr.md) is the full design, with the Transit Gateway and routing detail.
- [Cross-region VPC DR for virtual servers with RackWare RMM](../reference-architecture-vsi-dr-rackware.md) places it in the full cross-region architecture.
