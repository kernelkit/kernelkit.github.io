---
title: Network Boot and Provisioning
author: troglobit
date: 2026-10-27 10:00:00 +0200
categories: [howto]
tags: [tftp, dhcp, netboot, provisioning]
image:
  path: /assets/img/netboot-topology.png
  alt: An Infix unit with DHCP and TFTP servers, and three clients on its network that each fetch a file
  show_in_post: false
---

Infix v26.09 adds a TFTP server and network boot parameters to the DHCP
server.  Together they let one Infix unit serve boot images and
configuration files to the devices on its network: a fallback image for
units whose own firmware has failed, a boot script for units being
installed, or configuration files for IP phones.

![An Infix unit with DHCP and TFTP servers, and three clients on its network that each fetch a file](/assets/img/netboot-topology.svg){: width="700" }
_DHCP tells each client which file to fetch and from where, TFTP delivers it._

### TFTP Server

The [TFTP server][tftp] is read-only and serves `/var/lib/tftpboot` by
default, a persistent directory writable by admin users, or a directory
on USB media.  Enable it, and restrict it to the interfaces facing the
clients:

<pre class="cli"><code>admin@example:/&gt; <b>configure</b>
admin@example:/config/&gt; <b>set tftp enabled true</b>
admin@example:/config/&gt; <b>set tftp interface eth1</b>
admin@example:/config/&gt; <b>leave</b></code></pre>

Files get there with the CLI `copy` command, from any of the supported
remote sources, or from USB:

<pre class="cli"><code>admin@example:/&gt; <b>copy tftp://192.168.1.1/fallback.itb /var/lib/tftpboot/</b>
admin@example:/&gt; <b>copy /media/usb/phones.cfg /var/lib/tftpboot/</b></code></pre>

`show tftp` lists what the server hands out.  A file missing from the
list is not world-readable, `copy` sets that mode, a shell `cp` does not.

TFTP has no authentication.  Anything below the root can be read by any
client that reaches the server, so never keep a saved configuration
there.

### Uploading with SFTP

Infix also runs an SFTP server, so files can be pushed to the unit
from a laptop instead of pulled with `copy`.  Log in as an admin user
with a graphical client like [WinSCP][winscp] on Windows, or `sftp`
and `scp` on Linux and macOS:

```
$ scp fallback.itb admin@example.local:/var/lib/tftpboot/
```

Check the result with `show tftp`, a file uploaded without
world-readable permissions will not be served.

### Per-Client Directories

IP phones and similar devices ask for a file with a fixed name that
differs per device.  With `client-directory mac`, a request for
`config.xml` from `00:11:22:33:44:55` is answered from
`00-11-22-33-44-55/config.xml` below the root if it exists, otherwise
from the root.  `client-directory ip` names the directories after the
client address instead.

### Handing Out Boot Parameters

Devices that boot over the network learn the file name and the server
address from DHCP.  The [`boot` setting][dhcp] goes on the server, a
subnet, or a static host, and the most specific scope wins:

<pre class="cli"><code>admin@example:/config/dhcp-server/&gt; <b>edit subnet 192.168.2.0/24</b>
admin@example:/config/dhcp-server/…/192.168.2.0/24/&gt; <b>set boot file fallback.itb</b>
admin@example:/config/dhcp-server/…/192.168.2.0/24/&gt; <b>leave</b></code></pre>

The server address defaults to the unit's own address on the interface
facing the client, matching the built-in TFTP server.  Both are sent in
the BOOTP header fields, which U-Boot and PXE ROMs read, and as DHCP
options 66 and 67.  A `boot` on a static host entry hands a single
device a different image, for a staged rollout.

### Netbooting Infix Itself

This is also how a new board is installed.  An Infix build can produce
`boot.itb`, a FIT with kernel, root filesystem and every device tree,
which a vendor U-Boot starts with a single `bootm`.  The netbooted
system then writes the eMMC image itself.  The [Netboot HowTo][netboot]
shows the U-Boot side, and the [Tactical-1000 post][tactical] the whole
sequence on a real board.

[tftp]: https://kernelkit.org/infix/latest/tftp/
[dhcp]: https://kernelkit.org/infix/latest/dhcp/#network-boot
[netboot]: https://kernelkit.org/infix/latest/netboot/
[tactical]: /posts/novarq-tactical-1000/
[winscp]: https://winscp.net/
