---
title: An Address for Every Port
description: How DHCP relay and option 82 give the device on each port a fixed address, coming in Infix OS v27.01
author: troglobit
date: 2026-12-02 09:00:00 +0100
categories: [howto]
tags: [dhcp, relay, option82, webui, dhcprelayd]
image:
  path: /assets/img/dhcprelayd-social.png
  alt: dhcprelayd, DHCP relay agent with option 82
---

A camera on port 3 breaks.  Someone unscrews it and mounts the spare,
and the spare has to come up with the address of the old one, or the
video system does not find it.  The usual way is to look up the MAC
address of the spare and edit the DHCP server before the swap, which is
not what anyone wants to do from the top of a ladder.

This post covers how a DHCP relay agent and option 82 tie the address
to the port instead of the device, and how it is set up in a few clicks
in Infix OS.  It ends with what is coming in Infix OS v27.01: a relay
agent, from [dhcprelayd][] 3.0, and new DHCP pages in the web interface.

dhcprelayd is free software.  It is our fork of the [Westermo][]
[dhcp-helper][], which has been archived, with no release since 2018.
We picked it up because a switch that gives each port its address should
not depend on what one vendor keeps in-house.  dhcprelayd is developed
in the open, where anyone can use it and send patches.

### Finding a Server

A device that starts without an address cannot ask anyone in
particular, so it broadcasts.  [DHCP][dhcp] starts with a DHCPDISCOVER
to everyone on the LAN, and any DHCP server that hears it may answer
with an offer.

Broadcasts stay on the LAN.  Routers do not forward them, so a server
on another network never hears the request.  A site with twenty VLANs
would need twenty DHCP servers, or one server with a leg in each.

### The Relay Agent

A relay agent is the way around that.  It runs on a router or switch
with an address on the client network, picks up the broadcasts, and
sends them on as unicast to one or more DHCP servers.  The replies come
back to the relay agent, which hands them to the clients.

Before it sends a request on, the relay agent writes its own address on
the client network in the request, as the gateway address, `giaddr`.
That is how the server knows which subnet the client is on, and which
pool to pick an address from.

### Option 82

On a switch, the relay agent knows one more thing that the server does
not: the port the request came in on.  With option 82, the relay agent
information option from [RFC 3046][rfc3046], it passes that on.  The
option has two parts, the *circuit-id*, which names the port, and the
*remote-id*, which names the relay agent.

![A DHCP request from the client, and the same request after the relay agent has set the gateway address and added option 82](/assets/img/dhcp-relay-option82.svg){: #fig1 width="700" }
_**Figure 1**: A request before and after the relay agent.  The
gateway address is set, and option 82 added with the port and the name
of the switch._

A server that looks at option 82 can hand out addresses per port
instead of per MAC address.  The camera on port `e1` gets 10.0.0.41,
whatever camera it is.

![Three devices on ports e1 to e3 of a switch, which relays their requests with option 82 to a DHCP server that has one address per port](/assets/img/dhcp-relay-use-case.svg){: #fig2 width="700" }
_**Figure 2**: A switch relaying from three ports to a DHCP server
with one address set for each port._

Two details decide if this works in practice.  The first is the lease
of the old device.  It has usually not expired when the spare asks, so
a server that plays by the book offers the spare another address, or
none.  The server has to let the port win over the lease.

The second is the switch itself.  A switch floods a broadcast to its
other ports before the CPU sees it, so the request also reaches the
server, or the next relay agent, without option 82.  The switch has to
trap DHCP requests to the CPU and leave the forwarding to the relay
agent.

### In Infix OS

Infix OS takes care of both.  It can also run the server and the relay
agent on the same device, so one switch on its own gives each of its
ports an address.  That is the setup shown here, in the web interface.

A device where DHCP is not set up has one card under Configuration,
DHCP:

![](/assets/img/webui-dhcp-not-set-up.png){: #fig3 width="730" }
_**Figure 3**: The DHCP page before anything is set up._

*Set up* asks what the device should do, in the words of the person
standing in front of it.  Nobody has to know what a relay agent is, or
that this case needs both a relay agent and a server:

![](/assets/img/webui-dhcp-wizard.png){: #fig4 width="550" }
_**Figure 4**: The setup wizard, with a fixed address per port on
bridge `br0`._

The wizard stages the result as any other change, so it can be read in
the changes pane before it is applied.  For the bridge above that is a
static host for each port, matched on the circuit-id the relay agent
adds.  *Preempt* is what lets the spare take over the address at once:

![](/assets/img/webui-dhcp-static-hosts.png){: #fig5 width="700" }
_**Figure 5**: The DHCP server, with one static host per port._

The other half is the relay agent on the same bridge, with every port
relayed from, and the port name as circuit-id:

![](/assets/img/webui-dhcp-relay-ports.png){: #fig6 width="700" }
_**Figure 6**: The relay agent, with the ports of the bridge._

After that the page is the full view.  A port can be left out, marked
as trusted when it leads to another relay agent, or given another
circuit-id, and the server gets its other subnets, pools and options.
Status, DHCP shows it working, here with the device on `e1` holding the
first address:

![](/assets/img/webui-dhcp-relay-status.png){: #fig7 width="745" }
_**Figure 7**: Status of the relay agent, with counters and the last
client on each port._

The same is there without a browser, in the CLI, and over NETCONF and
RESTCONF:

<pre class="cli"><code>admin@example:/> <b>show dhcp-relay</b>
br0              : gateway address 192.168.1.1

<span class="header">INTERFACE  PORT  REQUESTS  RELAYED  DROPPED  REPLIES  CLIENT             ADDRESS       LAST REQUEST       </span>
br0                     2        2        0        2
           e1           2        2        0        2  ae:b6:69:3c:c9:e0  192.168.1.11  2026-12-01 18:52:07
           e2           0        0        0        0

<span class="header">SERVER       INTERFACE  REQUESTS  REPLIES  LAST REPLY         </span>
127.0.0.1                      2        2  2026-12-01 18:52:07
</code></pre>

Each port has its counters, and the client a request was last relayed
for, with the address it got.  A dropped request is logged with the
client, the port and the reason.

### Coming in Infix OS v27.01

All of this lands in Infix OS v27.01:

 - A DHCP relay agent for IPv4, on any interface with an address.  On a
   bridge, or a VLAN interface on top of a bridge, requests are relayed
   per bridge port
 - Option 82 with circuit-id, by default the port name, and remote-id,
   by default the base MAC address of the device
 - A `policy` for requests that already carry option 82: `replace`,
   which is the default, `keep` or `drop`.  A client cannot pick its
   own circuit-id, and with it someone else's address
 - `trusted` ports, for chains and rings of relaying switches
 - `force-server-identity`, from [RFC 5107][rfc5107], so renewals also
   pass the relay agent
 - In the DHCP server, a static host can match on circuit-id, remote-id
   or both, and `preempt` lets a new device take over the address
   before the old lease has expired
 - The DHCP pages in the web interface, with the setup wizard, for both
   the server and the relay agent
 - DHCP requests are trapped to the CPU on Marvell mv88e6xxx, MediaTek
   MT7531 and Microchip SparX-5 and lan969x switches

The relay agent is DHCPv4 only, and it always sets the gateway address,
so every relaying switch needs an address in each VLAN it relays from.

The relay agent is [dhcprelayd][], and it has a history.  It began as
Simon Kelley's dhcp-helper, and [Westermo][] added bridge and option 82
support in 2018, as dhcp-helper v2.0.  dhcprelayd 3.0 is the first
release under the new name.  It comes with a new configuration file
format, the option 82 policy, trusted and tagged ports, a status file
with counters, a new test suite, and a long list of fixes.  It runs on
any Linux system with a bridge, and its [ChangeLog][changelog] has the
details.

[dhcp]: https://www.rfc-editor.org/rfc/rfc2131.html
[dhcp-helper]: https://github.com/westermo/dhcp-helper
[rfc3046]: https://www.rfc-editor.org/rfc/rfc3046.html
[rfc5107]: https://www.rfc-editor.org/rfc/rfc5107.html
[dhcprelayd]: https://github.com/kernelkit/dhcprelayd
[Westermo]: https://www.westermo.com/
[changelog]: https://github.com/kernelkit/dhcprelayd/blob/main/doc/ChangeLog.md
