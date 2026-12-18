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
  RFC4007:
  RFC4291:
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
  has accepted. Examples include an interface attachment, an IP address
  assignment, an IP prefix, an on-link prefix, a route, a default router,
  a recursive DNS resolver configuration, a DNS search domain, a proxy
  configuration, and a NAT64 prefix. This list is not exhaustive.

: A value alone need not identify an object. For example, two address
  assignments can have the same IP address value on different networks.
  Likewise, two resolver configurations can specify the same resolver
  address but different search domains.

Interface attachment:
: Configuration information that associates a network interface with a
  PvD. An attachment can exist before the host configures any addresses
  or routes on the interface.

PvD association:
: The relationship between a network configuration object and a PvD
  to which the information belongs. A transport endpoint can also have
  PvD associations ({{listeners}}). The endpoint is not itself a network
  configuration object.

Eligible configuration object:
: A network configuration object that a host can consider for a
  particular networking operation, subject to the applicable PvD
  associations, host policy, and protocol requirements.

Networking operation:
: An action in which the host uses network configuration information.
  Examples include resolving a name, selecting a source address, and
  sending a datagram.

{::boilerplate bcp14-tagged}

{{background}} summarizes existing specifications. {{eligibility}}
specifies two new requirements for operations that require a specific
PvD. The examples in this document are informative.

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

This model uses the definition of a PvD in {{RFC7556}}. It takes as
input the associations between network configuration objects and PvDs.
Network configuration protocols, administrative configuration, and local
policy can establish these associations. This document does not specify
how a host determines whether a set of configuration information is
internally consistent.

The origin of configuration information can affect how a host
authenticates it and whether the host accepts it. The origin can also
affect precedence and lifetime. Once accepted, locally configured and
externally provisioned objects participate in the same model. Security
restrictions and policy based on origin continue to apply.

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

PvD associations constrain the configuration information available to
existing algorithms. They do not replace the rules for address, route,
or next-hop selection, address scope, or other IP processing. Two
objects associated with the same PvD are not necessarily usable together.

For example, two default routers in the same PvD provide different
exits from an IPv6 network. Only one advertises 2001:db8:1::/64. For a
source address in that prefix, {{Section 3.2 of RFC8028}} recommends
preferring the router that advertised it, regardless of Default Router
Preference. Membership in the same PvD does not make the two routers
equivalent for this transmission.

A host can use several PvDs concurrently, even on behalf of a single
application. For example, an application can serve requests from the
Internet while it retrieves data from a storage service on another
network ({{provider}}).

## Provisioning Domains and Network Interfaces {#interfaces}

A host can have multiple physical or virtual network interfaces. A
network interface can participate in multiple PvDs. A PvD can be
accessible through multiple network interfaces, as described in
{{Section 2.3 of RFC7556}}.

The association between network interfaces and PvDs is many-to-many.
Selecting an interface alone does not always select a PvD. Similarly,
selecting a PvD does not always determine which interface the host will
use.

A router can advertise several Explicit PvDs in separate RAs from the
same link-local address ({{Section 3.2 of RFC8801}}). In this case, even
the combination of the receiving interface and the router address does
not distinguish those PvDs.

A host can represent an interface attachment as a network configuration
object. An administrator can associate an interface with a PvD before
configuring any addresses or routes on it. The model does not prescribe
how the host represents this attachment.

An administrator can assign an interface exclusively to one PvD. That
assignment can identify the PvD for processing incoming traffic. The
absence of configuration for other PvDs on the interface does not
establish an exclusive assignment. Exclusivity does not override packet
validation, destination address checks, or authorization policy.

## Network Configuration Information {#configuration}

A network configuration object can belong to several PvDs at the same
time. The association rules in {{existing}} continue to apply to
configuration obtained by the procedures in {{RFC8801}}.

For example, two routers on the same link each advertise a different
PvD and set the O flag. Under the rules in {{existing}}, the host
associates a recursive DNS resolver learned through stateless
DHCPv6 on that interface with both PvDs. Each PvD can still have its own
source address prefix and default router.

In this example, the address of the resolver alone does not tell the
host which source address or route to use for a query. Conversely, the
fact that both PvDs use that resolver does not imply that a destination
in a DNS answer is reachable through both PvDs.

The lifetime of an association can differ from the lifetime of the
object and from the lifetimes of its other associations. For example,
if one PvD is withdrawn, the host can still use the shared resolver
configuration in the other PvD.

The model does not require every object that a host maintains internally
to have a PvD association at all times. The use of unassociated objects
during bootstrap and configuration is outside the scope of this revision.

## Provisioning Domain Identification {#identification}

The same PvD ID can appear on more than one link. The model distinguishes
an advertised PvD ID from the identity of a local PvD instance. This
revision does not specify when a host treats two advertisements as
referring to the same local instance.

## Provisioning Domain Selection {#selection}

Application input, host policy, and available connectivity can constrain
the set of candidate PvDs. A requirement to use a specific PvD excludes
other PvDs for that operation. A preference for a PvD influences the
choice without excluding alternatives. This distinction corresponds to
`Require` and `Prefer` for the `pvd` Selection Property in
{{Section 6.2.12 of RFC9622}}.

## Configuration Eligibility {#eligibility}

Let `C` be the set of network configuration objects on a host. For an
object `c`, let `P(c)` be the set of PvDs associated with that object.
For a particular PvD `p`, the set of associated objects is:

~~~
C(p) = { c in C | p in P(c) }
~~~

In other words, `C(p)` contains each object whose associations include
`p`, even if the object also belongs to other PvDs. Host policy and
protocol requirements can further restrict which of these objects are
eligible for an operation.

When a host performs a networking operation that requires a specific
PvD, the host MUST restrict its selection of network configuration
objects for that operation to objects associated with that PvD.

If the host cannot perform the operation under this constraint, it
MUST NOT silently perform the operation using a different PvD.

These requirements do not apply to a preference alone. They do not
specify a failure reporting API, a retry algorithm, or timing behavior.
For example, a connection request can permit attempts over either of
two PvDs. If an attempt that requires the first PvD fails, the
application or host policy can permit a separate attempt over the second
PvD within the constraints of the original request.

An operation that the host initiates internally can have its own
configuration requirements. This revision does not specify how those
requirements propagate across tunnels or virtual private networks
(VPNs).

Consider an ordinary unicast DNS query. In this example, the host can
use either of two PvDs, X and Y. Both include the same resolver
configuration. Each has its own source address assignment, route to the
resolver, and interface attachment. The network reached through Y
discards packets with a source address from X.

If the host pools the objects from X and Y without regard to their
associations, it can select the source address from X and the route
from Y. Each object belongs to a permitted PvD, but the resulting
combination fails.

For this example, let `A` denote the set of permitted candidate PvDs,
`s` the source address assignment, `r` the route, and `i` the outgoing
interface attachment. A useful test is whether the following intersection
is nonempty:

~~~
A intersect P(s) intersect P(r) intersect P(i)
~~~

The intersection is empty for the source address assignment from X
and the route and attachment from Y. If the host uses all three
objects from X, the intersection contains X. This identifies a common
permitted PvD but does not establish reachability. The test is
illustrative, not a general rule for all networking operations.

## Relationship to Other End System Models {#relationship}

The transmit and receive restrictions in
{{Section 3.3.4.2 of RFC1122}}{:relative="#page-61"} are independent.
The following examples illustrate how PvD associations and host policy
can represent the behaviors in {{weak}} and {{strong}} for IPv4
datagrams without a source route.

Weak End System behavior:
: A host has two interfaces, an address assignment on each, and routes
  through both. All the attachments, assignments, and routes belong to
  a common PvD. The PvD associations alone do not restrict transmission
  to the interface on which the source address was configured. A
  compatible receive policy permits local delivery to either address
  through either interface.

Strong End System behavior:
: Each interface attachment, its address assignments, and its routes
  belong exclusively to a separate PvD. For a transmission that
  requires the PvD of the source address assignment, only routes through
  the corresponding interface are eligible. A receive policy that
  silently discards a datagram when the destination address assignment
  and the incoming attachment have no common PvD reproduces the receive
  restriction in this configuration.

PvD membership alone does not determine receive policy. These examples
do not establish equivalence between the models. In particular,
{{Section 1.1 of RFC8028}} distinguishes selecting a router that
advertised a prefix from selecting a particular interface.

# IP Layer Behavior {#ip}

PvD associations constrain the configuration a host can use to send,
receive, or respond to IP packets. The following discussion does not
prescribe an order for PvD, address, and route selection.

## Source Address Selection {#source}

{{Section 3.3.4.2 of RFC1122}}{:relative="#page-61"} requires a multihomed
IPv4 host to let an application specify a source address for a new
connection or request. If the application does not specify one, the host
selects one ({{Section 3.3.4.3 of RFC1122}}{:relative="#page-64"}).

If an application specifies a source address and requires a particular
PvD, the host can use that address only if an eligible assignment of
that address exists in the required PvD. An assignment of the same
address in another PvD does not suffice. If the application leaves the
choice to the host, only eligible assignments contribute candidate
source addresses ({{eligibility}}).

For an IPv6 destination, the candidate set and selection rules in
{{Sections 4 and 5 of RFC6724}} still apply. The outgoing interface can
constrain the candidate set. Conversely, the choice of source address
can break a tie between otherwise equivalent routes, as described in
{{Section 7 of RFC6724}}.

## Destination Address Selection {#destination}

{{Section 6 of RFC6724}} orders IPv4 and IPv6 destinations using, among
other inputs, the availability of a source address. This section will
address destination lists that include results from different PvDs.

## Route and Next-Hop Selection {#routes}

When an operation requires a specific PvD, {{eligibility}} limits the
choice of routes and next hops to those associated with that PvD.
The usual rules for longest-prefix matching and route preference apply
among eligible routes. This constraint does not require a separate
routing table for each PvD.

For example, PvD X has a default route. A route for 203.0.113.0/24
belongs only to PvD Y. For a transmission to 203.0.113.7 that requires
X, the more specific route in Y is ineligible. The host can use the
default route in X if it is otherwise suitable.

In an IPv6 network with multiple prefixes and exits, the default router
selection recommendations in {{Section 3.2 of RFC8028}} apply among
eligible routers. {{Section 3.3 of RFC8028}} also recommends that a
host following those recommendations implement Rule 5.5 of
{{Section 5 of RFC6724}}. That rule favors a source address in a prefix
advertised by the selected next hop.

## Outgoing Packet Processing {#outgoing}

For an ordinary unicast transmission that requires a specific PvD, the
source address assignment, route, and outgoing interface attachment
are subject to {{eligibility}}.

For example, an application requires PvD X and specifies both a source
address and an outgoing interface. The only assignment of the address
belongs to X. The administrator has assigned the outgoing interface
exclusively to PvD Y. The two objects have no permitted PvD in common.
The host cannot satisfy both constraints for this transmission. Sending
through Y instead would not satisfy the request.

## Incoming Packet Processing {#incoming}

An exclusive administrative assignment can identify the PvD for an
incoming packet ({{interfaces}}). On a shared interface, the host can
consider the PvD associations of assignments that match the local
destination address. Existing transport or flow state can further
identify the PvD used for an exchange.

For example, the same address value can match assignments in two PvDs
on the receiving interface. A packet for an established connection
might match state associated with one of them. For an initial packet,
both PvDs might remain possible. This revision does not specify a
general rule for resolving such ambiguity.

Classifying a packet does not authorize its delivery. The host also
checks the destination, applies the transport protocol's demultiplexing
rules, and determines whether policy permits the endpoint to receive
the packet ({{listeners}}).

## ICMP Processing {#icmp}

This section will cover the selection of a source address and a route
for ICMP and ICMPv6 replies. It will also cover how a host relates an
incoming error to the operation that caused it.

## Multicast and Broadcast {#multicast}

This section will address multicast group membership, the choice of an
outgoing interface, and delivery to local listeners. It will also cover
IPv4 broadcasts on links that carry traffic for several PvDs.

## Local Communication {#local}

A PvD can consist entirely of locally configured network information.
For communication between applications on the same host, this can
include attachments to loopback interfaces, loopback address assignments,
and routes for local delivery. Local administrative policy can associate
these objects with one or more PvDs.

Local delivery is not limited to loopback addresses. A host can also
deliver a packet locally when its destination is another IP address
assigned to the host. The fact that the address is local does not make
it reachable from every PvD.

PvD associations do not change the semantics of loopback addresses.
{{Section 3.2.1.3 of RFC1122}}{:relative="#page-31"} prohibits IPv4
loopback addresses (127.0.0.0/8) from appearing outside the host.
Under {{Section 2.5.3 of RFC4291}}, the IPv6 loopback address (`::1`)
has link-local scope and cannot be assigned to a physical interface.
A node cannot send a packet with that source or destination outside
the node. IPv6 routers do not forward packets destined to `::1`. A node
discards packets received from a link with that destination.

A host can maintain stable local addresses and routes within a PvD as
external configuration changes. Local communication can continue
without external connectivity ({{changes}}).

A host can restrict access to a local IP service according to the PvD
associations of the communicating endpoints and local policy. A service
can be private to one PvD, shared by a subset of PvDs, or available to
all PvDs permitted by policy ({{shared-local}}).

The model requires neither loopback connectivity in every PvD nor any
particular number of loopback interfaces. It does not specify how a host
implements local delivery. PvD associations do not isolate processes
or govern interprocess communication that does not use IP.

## IPv6 Address Scopes and Zones {#scopes}

An IPv6 scope zone is a connected region of the topology of a given
scope ({{Section 5 of RFC4007}}). A PvD groups configuration information.
Several PvDs can share a link-local zone. Conversely, one PvD can
include attachments to several links.

Selecting a PvD therefore need not identify the zone for a link-local
destination. Selecting a zone need not identify a PvD. The usual IPv6
scope and zone rules apply, including identification of the intended
zone when sending to a non-global destination ({{Section 7 of RFC4007}}).

# Name Resolution {#resolution}

{{Section 3.4.4 of RFC8801}} recommends associating recursive DNS server
addresses with the corresponding PvD. It recommends sending queries
from a local address provisioned for that PvD by RA or DHCP and using
answers only on that PvD.

When a lookup requires a specific PvD, {{eligibility}} constrains the
choice of recursive DNS resolver and any search domains used to form
query names. It also constrains the source address assignment, route,
and next hop used to send a query to that resolver. The host can use
the same resolver address in several PvDs ({{configuration}}). An
identical address does not establish that the answers are interchangeable.

For example, a query for the A record of `files.example` returns
192.0.2.20 in PvD X and 198.51.100.20 in PvD Y. A second name,
`backup.example`, exists only in Y. Reusing a negative response
(NXDOMAIN) from X for `backup.example` would incorrectly suppress a
lookup in Y.

A DNS cache needs to retain enough information for the host to determine
whether a positive or negative entry applies to the requested PvD. In
this example, the query name, type, and class alone cannot distinguish
the answers. The host need not use separate caches or resolver processes.

The address returned by DNS does not by itself select a PvD. For a
connection to `files.example` that requires X, the host can use the
answer from X with an eligible source address and route in X. This
revision does not specify general rules for transferring DNS results
between PvDs.

# Transport Layer Behavior {#transport}

A transport operation can involve several IP layer operations. This
section will describe which PvD information is available to the transport
and which results are visible to the application.

## Connection Establishment {#establishment}

This section will follow a connection request from the application's
path preferences through name resolution and connection attempts. It
will cover attempts that use different candidate PvDs.

## Listening Applications {#listeners}

{{Section 5.2.3 of RFC7556}} discusses host policy for listening
applications. The model distinguishes three aspects of delivery:

* The PvDs that the application is authorized to use.
* The PvDs on which a particular listening endpoint accepts
  communication. These can be a subset of the authorized PvDs.
* The PvD used for an individual communication, when one is identified.

A listener can accept communication on one or more PvDs. Binding to a
wildcard local address broadens the set of matching destination
addresses. It does not by itself authorize the listener to accept
communication on every PvD. Ordinary transport demultiplexing rules
still apply to both wildcard and specific address bindings.

For local communication ({{local}}) that requires a particular PvD, a
listening endpoint is eligible only if it accepts communication within
that PvD and all other delivery and authorization conditions hold.
The communicating applications need not have identical sets of PvDs.
For example, a local service listens on PvDs X and Y. A client
authorized to use only X can reach the service through X. This does not
give the client access to other services restricted to Y.

This revision leaves overlapping listener precedence, binding conflicts,
and ambiguous delivery unresolved.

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

A local PvD instance, an interface attachment, and an individual
address assignment or other configuration object can have different
lifetimes. An object's association with a PvD can end while both the
object and the PvD remain ({{configuration}}). The lifetime of a
transport endpoint is also distinct from these lifetimes.

For example, an administrator configures a PvD for a VPN. A service
listens on a locally configured address in that PvD. If the VPN loses
external connectivity, the host can retain the PvD, the local address
assignment, and the route for local delivery. Authorized applications
can still reach the service.

Loss of connectivity therefore need not imply the disappearance of a
PvD. This revision does not specify how a host identifies a PvD across
reconnections or whether established connections survive a change.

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

A shared local service can allow applications to communicate even when
they have no direct IP connectivity to each other. For example, the
service can intentionally act as a proxy between PvDs. Administrators
should consider these indirect paths when configuring access to local
services ({{shared-local}}).

Restricting an application's direct IP communication to one PvD does
not restrict every indirect means of communication available to it.
Host security policy can impose additional restrictions on local
communication and application access. An advertised PvD ID is not an
authorization credential.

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

## Local Services Shared Among Provisioning Domains {#shared-local}

A host has four PvDs: A, B, C, and D. In this example, the host uses
four logical loopback interfaces. Their names are illustrative. The
use of multiple interfaces is an implementation choice.

| Local configuration | Associated PvDs |
|---------------------|-----------------|
| lo0                 | A, B, C, D      |
| lo1                 | A, B            |
| lo2                 | B, C            |
| lo3                 | D               |

A host-wide service accepts requests through `lo0` from all four PvDs.
A second service is shared by A and B through `lo1`. A third is shared
by B and C through `lo2`. A fourth service is private to D and accepts
requests through `lo3`.

Sharing one service between A and B and another between B and C does
not automatically give A access to services restricted to C. The
example depends on the listener bindings, local routes, and delivery
and authorization policies described in {{local}} and {{listeners}}.
Creating several loopback interfaces alone does not provide isolation.
