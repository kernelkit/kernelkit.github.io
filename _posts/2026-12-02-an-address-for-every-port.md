---
title: Quick and Easy Device Replacement
description: DHCP option 82 and preempt give a spare the address of the device it replaces, coming in Infix OS v27.01
author: troglobit
date: 2026-12-02 09:00:00 +0100
categories: [howto]
tags: [dhcp, relay, option82, webui, dhcprelayd]
image:
  path: /assets/img/dhcprelayd-social.png
  alt: dhcprelayd, DHCP relay agent with option 82
---

A device on the plant floor stops answering, and part of the process
goes dark on the operator's screen.  A service technician fetches a
spare from the shelf and swaps the unit.  For the control system to
find it, the spare has to come up with the same address as the old
one, and the technician should not need a laptop, or a call to the
network group, to make that happen.

A DHCP relay agent with option 82 ties the address to the port instead
of the device, and the `preempt` setting lets the spare take over the
address at once.  Both come in Infix OS v27.01, with [dhcprelayd][] 3.0
and new DHCP pages in the web interface.

### The Relay Agent

A device that starts without an address broadcasts a DHCPDISCOVER to
everyone on the LAN, and any [DHCP][dhcp] server that hears it may
answer with an offer.  Routers do not forward broadcasts, so a server
on another network never hears the request.

A relay agent is the way around that.  It runs on a router or switch
with an address on the client network, picks up the broadcasts, and
sends them on as unicast to one or more DHCP servers.  It also writes
its own address on the client network in the request, as the gateway
address, `giaddr`, which tells the server which subnet the client is on
and which pool to pick an address from.  The replies come back the same
way.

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
instead of per MAC address.  Whatever is plugged into port `e1` gets
10.0.0.41.

![Three devices on ports e1 to e3 of a switch, which relays their requests with option 82 to a DHCP server that has one address per port](/assets/img/dhcp-relay-use-case.svg){: #fig2 width="700" }
_**Figure 2**: A switch relaying from three ports to a DHCP server
with one address set for each port._

### Preempt

One thing still stands in the way of a quick swap: the lease of the
old device.  It has usually not expired when the spare asks for an
address, so a server that plays by the book gives the spare another
address, or none at all, and the technician is left waiting for the
lease to run out.  With `preempt` set on a static host, the port wins
over the lease and the spare gets the address right away.

The switch itself is the other obstacle.  It normally floods a broadcast to
its other ports before the CPU sees it, so the request would also reach the
server, or the next relay agent, without option 82.  Infix OS traps DHCP
requests to the CPU and leaves the forwarding to the relay agent.

### In Infix OS

Infix OS can run the server and the relay agent on the same device, so
one switch on its own gives each of its ports an address.  That is the
setup shown here, in the web interface.

Under Configuration, DHCP, *Set up* asks what the device should do,
and sets up both the relay agent and the server that this case needs:

![](/assets/img/webui-dhcp-wizard.png){: #fig3 width="550" }
_**Figure 3**: The setup wizard, with a fixed address per port on
bridge `br0`._

The wizard stages the result like any other change, so you can read it
in the changes pane before applying it.  For the bridge above that is
a static host for each port, matched on the circuit-id the relay agent
adds, and *Preempt*, so the spare takes over the address at once:

![](/assets/img/webui-dhcp-static-hosts.png){: #fig4 width="700" }
_**Figure 4**: The DHCP server, with one static host per port._

The other half is the relay agent on the same bridge, with every port
relayed from, and the port name as circuit-id:

![](/assets/img/webui-dhcp-relay-ports.png){: #fig5 width="700" }
_**Figure 5**: The relay agent, with the ports of the bridge._

From there, a port can be left out, marked as trusted when it leads to
another relay agent, or given another circuit-id.  Status, DHCP shows
it working, here with the device on `e1` holding the first address:

![](/assets/img/webui-dhcp-relay-status.png){: #fig6 width="745" }
_**Figure 6**: Status of the relay agent, with counters and the last
client on each port._

The CLI shows the same, as do NETCONF and RESTCONF:

<pre class="cli"><code>admin@example:/> <b>show dhcp-relay</b>
br0              : gateway address 192.168.1.1

<span class="header">INTERFACE  PORT  REQUESTS  RELAYED  DROPPED  REPLIES  CLIENT             ADDRESS       LAST REQUEST       </span>
br0                     2        2        0        2
           e1           2        2        0        2  ae:b6:69:3c:c9:e0  192.168.1.11  2026-12-01 18:52:07
           e2           0        0        0        0

<span class="header">SERVER       INTERFACE  REQUESTS  REPLIES  LAST REPLY         </span>
127.0.0.1                      2        2  2026-12-01 18:52:07
</code></pre>

A dropped request is logged with the client, the port and the reason.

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

The relay agent is [dhcprelayd][].  It began as Simon Kelley's
dhcp-helper, and [Westermo][] added bridge and option 82 support in
2018, as [dhcp-helper][] v2.0.  dhcprelayd 3.0 is the first release
under the new name, with a new configuration file format, the option 82
policy, trusted and tagged ports, a status file with counters and a new
test suite.  It runs on any Linux system with a bridge, and its
[ChangeLog][changelog] has the details.

[dhcp]: https://www.rfc-editor.org/rfc/rfc2131.html
[dhcp-helper]: https://github.com/westermo/dhcp-helper
[rfc3046]: https://www.rfc-editor.org/rfc/rfc3046.html
[rfc5107]: https://www.rfc-editor.org/rfc/rfc5107.html
[dhcprelayd]: https://github.com/kernelkit/dhcprelayd
[Westermo]: https://www.westermo.com/
[changelog]: https://github.com/kernelkit/dhcprelayd/blob/main/doc/ChangeLog.md
