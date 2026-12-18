---
title: "The Provisioning Domain Aware End System Model"
abbrev: "PvD-Aware End System Model"
category: std

docname: draft-ek-intarea-pvd-endsystem-model-latest
submissiontype: IETF
number:
date:
v: 3
area: Internet

keyword:
  - Provisioning Domain
  - PvD
  - end system
  - multihoming
venue:
  group: INTAREA
  type: Working Group
  mail: int-area@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/int-area/
  github: ekline/draft-pvd-endsystem-model
  latest: https://ekline.github.io/draft-pvd-endsystem-model/draft-ek-intarea-pvd-endsystem-model.html

author:
  - fullname: Erik Kline
    organization: Aalyria Technologies Inc.
    email: ek.ietf@gmail.com

informative:
  RFC1122:
  RFC6724:
  RFC7556:
  RFC8028:
  RFC8801:
  RFC9622:

...

--- abstract

RFC 1122 describes the Strong End System Model and the Weak End System
Model for multihomed IPv4 hosts. RFC 7556 describes an architecture in
which a host can use multiple Provisioning Domains (PvDs).

This document defines a PvD-aware End System Model for IPv4 and IPv6
hosts. It describes how a host uses the network configuration information
associated with a PvD when it performs networking operations. It also
describes logical interfaces through which applications can use PvDs.

--- middle

# Introduction {#intro}

A multihomed host has several IP addresses. These addresses can belong
to one or more network interfaces.
{{Section 3.3.4 of RFC1122}}{:relative="#page-60"} describes how the
relationship between addresses and interfaces affects the way an IPv4
host sends and receives datagrams.

A host can obtain network configuration information from multiple
sources. Information from one source might be unsuitable for use with
information from another source.

For example, a recursive DNS resolver can return an address that is
reachable only through a particular network. A host that uses a route
learned from another network might fail to reach the intended
destination. It might instead reach a different destination that uses
the same address.

{{RFC7556}} describes an architecture in which each consistent set of
network configuration information forms a Provisioning Domain (PvD).
Its reference model covers host behavior, application programming
interfaces (APIs), and the role of policy in the selection and use of
PvDs.

A PvD-aware host maintains the association between network configuration
information and the PvDs to which that information belongs. This
association affects several components of the networking stack. In the
DNS example, the host can use the PvD of the lookup to select a source
address and a next hop for the subsequent connection. The destination
address alone might not convey enough information to make these choices.

{{RFC8801}} specifies how a host identifies PvDs from IPv6 Router
Advertisements (RAs) and associates configuration information with
those PvDs. {{Section 3.4 of RFC8801}} leaves two mechanisms outside
its scope: how an application expresses its choice of a PvD or a set of
PvDs, and how the host enforces that choice.

The Transport Services API provides one way to express such a choice.
The `pvd` Selection Property in {{Section 6.2.12 of RFC9622}} lets an
application require, prohibit, prefer, or avoid a PvD instance or type
when selecting a path. The choice can affect name resolution before
the host attempts to establish a connection.

This document seeks to specify the observable behavior of IPv4 and IPv6
hosts across these operations. It does not prescribe an operating
system, a programming language, or a network configuration protocol.
A host can also obtain PvD configuration from local settings,
administrative policy, or the configuration of a virtual network. The
model does not depend on support for any particular PvD discovery
protocol.

# Terminology and Requirements Language {#terms}

This document uses "host" and "end system" interchangeably. It adopts
the terminology of {{Section 2 of RFC7556}} and {{Section 2 of RFC8801}}.
The following summaries distinguish the general architecture from the
specific procedures for RAs.

Provisioning Domain (PvD):
: A consistent set of network configuration information.

Explicit PvD:
: A PvD that the host constructs from information that explicitly
  identifies the PvD and its configuration. In {{RFC8801}}, a PvD ID
  identifies an Explicit PvD.

Implicit PvD:
: A PvD that the host constructs in the absence of explicit identification.
  For an RA without a PvD Option, {{RFC8801}} uses the receiving interface
  and the source address of the RA to identify the Implicit PvD.

PvD ID:
: An identifier for a PvD. In {{RFC8801}}, the PvD ID is a fully
  qualified domain name (FQDN). A host can use the FQDN or a different
  identifier in a local API ({{Section 6.2.12 of RFC9622}}).

PvD-aware host:
: A host that groups network configuration information into PvDs and
  uses those associations when it performs networking operations.
  {{RFC7556}} calls this a "PvD-aware node".

PvD-aware application:
: An application whose code or configuration explicitly accounts for
  PvDs or for particular PvD elements or properties. A PvD-unaware
  application has no such awareness.

This document also uses the following descriptive terms:

Network configuration object:
: An individual item of network configuration information that a host
  maintains. Examples include an IP address, a route, a recursive DNS
  resolver, a DNS search domain, and a proxy configuration.

PvD association:
: The relationship between a network configuration object and a PvD
  to which the information belongs.

Networking operation:
: An action in which the host uses network configuration information.
  Examples include resolving a name, selecting a source address, and
  sending a datagram.

{::boilerplate bcp14-tagged}

This revision introduces no new requirements. {{background}} describes
existing specifications. {{model}} introduces the proposed model. The
sections that follow identify behavior for further specification.

# Background {#background}

{{Section 3.3.4.2 of RFC1122}}{:relative="#page-61"} describes two
optional restrictions on a multihomed IPv4 host. The receive restriction
relates the destination address to the incoming physical interface. The
transmit restriction relates the source address to the outgoing physical
interface. It applies only to datagrams without a source route.

{{RFC1122}} expresses no preference between the following models. In the
route computations, TOS denotes the IPv4 Type of Service.

## The Weak End System Model {#weak}

On reception, the host does not discard a datagram solely because the
destination address corresponds to a different physical interface.

On transmission, the host does not restrict the choice of outgoing
interface to the interface that corresponds to the source address.
The route computation selects both a gateway and an interface:

~~~
route(dest IP addr, TOS) -> gateway, interface
~~~

## The Strong End System Model {#strong}

On reception, the host silently discards a datagram if its destination
address does not correspond to the physical interface on which it
arrived.

On transmission, the host sends a datagram without a source route only
through the physical interface that corresponds to its source address.
The route computation uses the source address to select a gateway that
is directly reachable through that interface:

~~~
route(src IP addr, dest IP addr, TOS) -> gateway
~~~

## Multiple Provisioning Domains {#multiple}

The architecture in {{RFC7556}} groups configuration information by
its intended use. A PvD can include source address prefixes, routes,
DNS search domains, and recursive DNS resolvers. It can contain IPv4
configuration, IPv6 configuration, or both ({{Section 2.5 of RFC7556}}).

For Implicit PvDs, {{Section 2.3 of RFC7556}} describes a default of one
PvD per interface. Additional information can lead a host to group the
configuration differently. For example, the RA procedure in {{existing}}
distinguishes Implicit PvDs on the same interface by RA source address.

{{Section 5.1 of RFC7556}} describes how a host constructs and maintains
separate PvDs. The host does not automatically fill gaps in one PvD
with information from another. Local policy can explicitly permit the
host to supplement or combine configuration information.

{{Section 5.2 of RFC7556}} follows a connection request from name
resolution through next-hop and address selection. It also discusses
listening applications and the enforcement of security policy. A PvD
can provide access to a particular service without providing general
Internet connectivity. {{Section 5.3 of RFC7556}} discusses how a host
assesses connectivity and the limits of connectivity tests.

{{Section 6 of RFC7556}} describes three levels of API support. At the
basic level, the host selects PvDs without application input. At the
intermediate level, applications express requirements and preferences.
At the advanced level, applications can enumerate and select PvDs.
Host policy and user choices can limit which PvDs an application can
see or use. The architecture also provides for notifications of changes
in the set of available PvDs.

## Existing PvD-Aware Host Requirements {#existing}

The following rules apply to hosts that implement the procedures in
{{RFC8801}}. They describe how the host associates information with
PvDs, not how it chooses among those PvDs for a particular operation.

Router Advertisements:
: {{Section 3.4 of RFC8801}} requires the host to associate an RA and
  its configuration information with the Explicit PvD identified by the
  first PvD Option, if present. The host ignores any further PvD Options
  in that RA. If the RA contains a header both inside and outside the
  PvD Option, the inner header takes precedence. The host compares PvD
  IDs without regard to case.

: If no PvD Option is present, the host associates the RA and its
  configuration information with the Implicit PvD identified by the
  receiving interface and the RA source address.

: The association extends to the objects that the RA provisions. These
  include default routers, addresses, more specific routes, and recursive
  DNS resolvers. For example, an address that the host generates from a
  Prefix Information Option (PIO) is associated with the PvD of the most
  recent RA that contained that PIO.

Stateless DHCPv6 configuration:
: {{Section 3.4.1 of RFC8801}} requires the host to associate stateless
  configuration, such as a resolver address or a DNS search list, with
  all Explicit and Implicit PvDs advertised on the same interface in
  RAs with the Other Configuration (O) flag set.

Stateful DHCPv6 assignments:
: {{Section 3.4.1 of RFC8801}} requires the host to associate a stateful
  assignment with the PvD advertised in an RA that has the Managed
  Address Configuration (M) flag set and includes a matching PIO. A PIO
  matches if its prefix contains the assignment. If no PvD matches an
  assigned address, the specification permits the host to associate that
  address with one or more Implicit PvDs received on the same interface.

DHCPv4 configuration:
: {{Section 3.4.2 of RFC8801}} requires the host to associate DHCPv4
  configuration with an Explicit PvD if exactly one Explicit PvD on
  the interface sets the Legacy (L) flag in its PvD Option. If several
  Explicit PvDs set the flag, the network is misconfigured. In that
  case, the specification recommends against association with any
  Explicit PvD. If no single Explicit PvD claims the configuration,
  the specification requires association with all Implicit PvDs on
  the interface used for DHCPv4.

For operations such as name resolution, address selection, and default
router selection, {{Section 3.4 of RFC8801}} permits hosts and
applications to consider only the configuration associated with a
nonempty subset of PvDs.

# The PvD-Aware End System Model {#model}

The model distinguishes two aspects of a networking operation:

Selection:
: The host or application identifies a PvD or a set of candidate PvDs
  for the operation.

Use:
: The host performs the operation with configuration information
  associated with a selected PvD.

These are distinct aspects of behavior, not a prescribed sequence of
steps. For example, an application can request a lookup using a
particular PvD. Alternatively, the host can assess whether a destination
is reachable through each of several candidate PvDs. The result of that
assessment can influence the choice of a PvD for a connection attempt.

A host can use several PvDs concurrently, even on behalf of a single
application. For example, an application can serve requests from the
Internet while it retrieves data from a storage service on another
network ({{provider}}).

## Provisioning Domains and Network Interfaces {#interfaces}

A host can have multiple physical or virtual network interfaces. A
network interface can participate in multiple PvDs. A PvD can be
accessible through multiple network interfaces, as described in
{{Section 2.3 of RFC7556}}.

The provisional model treats the association between network interfaces
and PvDs as many-to-many. Consequently, selecting a network interface
alone does not always select a PvD. Similarly, selecting a PvD does not
always determine which network interface the host will use.

A router can advertise several Explicit PvDs in separate RAs from the
same link-local address ({{Section 3.2 of RFC8801}}). In this case, even
the combination of the receiving interface and the router address does
not distinguish those PvDs.

## Network Configuration Information {#configuration}

A host can associate a network configuration object with one or more
PvDs. For example, two routers on the same link each advertise a
different PvD and set the O flag. Under the rules in {{existing}}, the
host associates a recursive DNS resolver learned through stateless
DHCPv6 on that interface with both PvDs. Each PvD can still have its own
source address prefix and default router.

In this example, the address of the resolver alone does not tell the
host which source address or route to use for a query. Conversely, the
fact that both PvDs use that resolver does not imply that a destination
in a DNS answer is reachable through both PvDs.

The model describes which information the host uses. It does not
specify how the host stores routes or implements name resolution.

## Provisioning Domain Identification {#identification}

The same PvD ID can appear on more than one link. This section will
describe how a host relates information from different configuration
sources to the PvDs it makes available to applications.

## Provisioning Domain Selection {#selection}

This section will describe how application input, host policy, and
available connectivity affect the set of candidate PvDs. It will also
address how an application learns the result of selection.

## Relationship to Other End System Models {#relationship}

This section will compare how hosts receive and transmit datagrams
under the PvD-aware model and the models in {{weak}} and {{strong}}.
{{Section 1.1 of RFC8028}} illustrates the distinction between selecting
a router that advertised a prefix and selecting a particular interface.

# IP Layer Behavior {#ip}

The following topics concern the use of PvD associations when a host
sends, receives, or responds to IP packets. Address selection and route
selection can affect each other ({{Section 7 of RFC6724}}).

## Source Address Selection {#source}

{{Section 3.3.4.2 of RFC1122}}{:relative="#page-61"} requires a multihomed
IPv4 host to let an application specify a source address for a new
connection or request. If the application does not specify one, the host
selects one ({{Section 3.3.4.3 of RFC1122}}{:relative="#page-64"}). This
section will cover both cases and the effect of PvD associations on the
IPv6 candidate set and selection rules in {{Sections 4 and 5 of RFC6724}}.

## Destination Address Selection {#destination}

{{Section 6 of RFC6724}} orders IPv4 and IPv6 destinations using, among
other inputs, the availability of a source address. This section will
address destination lists that include results from different PvDs.

## Route and Next-Hop Selection {#routes}

This section will cover the choice of routes and next hops for a
destination reachable through several PvDs. For IPv6 networks with
multiple prefixes and exits, {{Section 3.2 of RFC8028}} recommends
preferring a default router that advertised the source address prefix.

## Outgoing Packet Processing {#outgoing}

An application can specify a source address and an outgoing interface
that have no PvD in common. This section will cover such conflicts and
their effect on transmission.

## Incoming Packet Processing {#incoming}

This section will examine what the host can infer from the receiving
interface, local destination address, and transport state. Several PvDs
can be consistent with the same observations.

## ICMP Processing {#icmp}

This section will cover the selection of a source address and a route
for ICMP and ICMPv6 replies. It will also cover how a host relates an
incoming error to the operation that caused it.

## Multicast and Broadcast {#multicast}

This section will address multicast group membership, the choice of an
outgoing interface, and delivery to local listeners. It will also cover
IPv4 broadcasts on links that carry traffic for several PvDs.

# Name Resolution {#resolution}

{{Section 3.4.4 of RFC8801}} recommends using a source address provisioned
for the resolver's PvD and using answers only on that PvD. This section
will address resolver and search domain selection, reuse of cached
answers, and the use of lookup results in subsequent operations.

# Transport Layer Behavior {#transport}

A transport operation can involve several IP layer operations. This
section will describe which PvD information is available to the transport
and which results are visible to the application.

## Connection Establishment {#establishment}

This section will follow a connection request from the application's
path preferences through name resolution and connection attempts. It
will cover attempts that use different candidate PvDs.

## Listening Applications {#listeners}

{{Section 5.2.3 of RFC7556}} discusses policy for listening applications.
This section will address the effect of that policy on listeners bound
to a specific local address and on listeners that accept connections at
any local address.

## Connectionless Communication {#connectionless}

For IPv4, {{Section 3.3.4.2 of RFC1122}}{:relative="#page-61"} recommends
the specific-destination address of the request as the source address
of the response. This section will cover the information available to a
datagram recipient and its use in selecting a PvD for a reply.

## Multipath Communication and Connection Migration {#multipath}

A transport can use several paths concurrently or move a connection
from one path to another. This section will address both cases when
the paths use different PvDs.

# Changes to Network Configuration {#changes}

An address can expire, a route can change, or a PvD can become
unavailable. This section will address the effects on pending requests,
established communication, and notifications to applications.

# Logical Interfaces {#logical}

This section will describe how applications can learn which PvDs are
available, express selection criteria, and observe changes. It will
relate these functions to {{Section 6 of RFC7556}} and the `pvd`
Selection Property in {{Section 6.2.12 of RFC9622}}. These interfaces
describe interactions with the host, not a particular API binding.

# PvD-Unaware Applications {#unaware}

A PvD-unaware application supplies no explicit PvD selection.
{{Section 3.4.4 of RFC8801}} recommends that a PvD-unaware name
resolution API use resolvers from a single PvD for a given query. This
section will consider how host policy affects that lookup and subsequent
communication.

# Operational Considerations {#operations}

This section will cover diagnosis of failures when name resolution
succeeds but the destination is unreachable. Useful observations include
the resolver that answered the query, the source address, the next hop,
and the PvD associations of each.

# Security Considerations {#security}

Association with a PvD does not by itself establish trust in the
configuration source or authorize an application to use the PvD.
{{Sections 7 and 8 of RFC7556}} discuss trust and attacks on configuration
information. {{Section 6 of RFC8801}} describes the security limits of
PvD identification in RAs.

An untrusted router can advertise a familiar PvD ID with a route or a
recursive DNS resolver under its control. A host that relies on the ID
alone can send traffic through an unintended network. If the networks
use overlapping address spaces, the traffic can reach a different host
without any apparent routing failure.

An application with unauthorized access to a PvD could reach services
that the administrator intended to restrict. An application with access
to several PvDs could also relay data between networks that otherwise
have no route to each other.

# Privacy Considerations {#privacy}

A query sent to an unintended resolver can disclose an internal service
name even if the host never attempts a connection. A search domain can
also reveal an organization's name. {{Section 7 of RFC8801}} discusses
information disclosed when a host retrieves PvD Additional Information,
including the DNS lookup for that retrieval.

An application that can inspect PvD configuration can learn about
network attachments that it does not use. Resolver addresses, search
domains, and prefixes can reveal the networks available to the host.
An observer can correlate attachments over time by comparing PvD IDs.
An ID can also identify a service available on several access networks,
so a repeated ID does not establish that the host returned to the same
link ({{Section 3 of RFC8801}}).

# IANA Considerations {#iana}

This document requests no IANA actions.

--- back

# Example Deployments {#examples}

These examples are informative.

## A Host with Multiple Network Interfaces {#two-interfaces}

A laptop connects to an office network over Ethernet and to a guest
network over Wi-Fi. Each network provides an address, a default route,
and DNS configuration:

* On Ethernet, the laptop uses 192.0.2.10/24, a default route via
  192.0.2.1, the resolver at 192.0.2.53, and the search domain
  `office.example`.
* On Wi-Fi, it uses 198.51.100.10/24, a default route via 198.51.100.1,
  the resolver at 198.51.100.53, and the search domain `guest.example`.

The office resolver returns 203.0.113.20 for `printer.office.example`.
Only the office network has a route to the printer. A connection through
the office PvD can succeed even if the laptop normally uses Wi-Fi for
Internet access.

## Multiple PvDs on a Single Network Interface {#one-interface}

A host receives two RAs on one interface. The same router sends both
RAs from the same link-local address. Each RA contains one PvD Option,
as described in {{Section 3.2 of RFC8801}}.

One RA identifies `access.example` and advertises 2001:db8:1::/64.
The other identifies `voice.example` and advertises 2001:db8:2::/64.
Each Explicit PvD has its own recursive DNS resolver. Binding an
application to the interface selects neither the prefix nor the
resolver. Both PvDs use that interface.

## A Virtual Machine with Access to Provider Services {#provider}

A virtual machine has one virtual network interface. The infrastructure
provider supplies two PvDs through the virtual network configuration.
This example does not assume that DHCPv4 or the procedures in {{RFC8801}}
alone can convey this configuration.

One PvD provides a default route and a recursive DNS resolver for
general Internet access. The other provides a route to 2001:db8:30::/48
and a resolver at 2001:db8:30::53. That resolver supplies addresses for
`storage.provider.example` and `api.provider.example`. This PvD provides
access to storage services and other provider APIs. It need not provide
general Internet connectivity.

An application can use both PvDs concurrently. For example, it can
retrieve an object from the provider's storage service while it sends
that object to a client over the Internet.
