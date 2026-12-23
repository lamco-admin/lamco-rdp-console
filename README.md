# Lamco RDP Console for Proxmox VE

Open a Proxmox VE virtual machine's console over RDP, in your browser or in the RDP client you already use. Copy and
paste work both ways, the picture follows the guest, and there's nothing new to learn: Pick the console from the
Proxmox menu and it opens.

This repository is where bug reports and questions go. It holds no source code and no downloads. The download is on
the website, after you read and accept the Alpha Evaluation License: https://lamco.ai/products/lamco-rdp-console/alpha/

## What it does

Proxmox gives each VM a noVNC or SPICE console. Lamco RDP Console for Proxmox VE adds an RDP console, for the VMs you
choose. You turn it on for a VM in the Proxmox web interface: Open the VM's Console button menu, choose "Turn on Lamco RDP
Console...", and stop and start the VM, because a reboot inside the guest isn't enough. It needs the Sys.Modify privilege
on the datacenter. After that start, the VM's console menu gains two entries:

- **Lamco RDP Console** opens the console in the browser.
- **Lamco RDP Console in RDP client** gives you a connection file or a one-time password for a native RDP client.

Proxmox VE's own `VM.Console`
permission decides who can connect.

There are two modes, and in this build they behave like this:

- **Coexist** is the default for a VM whose display is Standard VGA (which is what Proxmox's Default is). The VM keeps
  its display, so Proxmox's noVNC console works beside Lamco RDP Console. The console lets one person have a VM's console
  at a time, but in coexist mode that lock doesn't cover noVNC, so someone on noVNC sees and controls the same screen.
- **Exclusive** is for every other display type, and for a Standard VGA VM where the one-person lock has to hold for
  everyone. It sets the VM's display to none, so noVNC, SPICE and Datacenter Manager's console don't work for that VM
  while Lamco RDP Console is on. They come back after the console is turned off and the VM is stopped and started again.

For a Standard VGA VM the turn-on dialog asks for coexist or exclusive, with coexist preselected. For any other display
it only asks you to confirm, because exclusive is the only mode. As root, `lamco-qemu-rdp vm on VMID` uses the default
for the VM's display, and `lamco-qemu-rdp vm on --mode exclusive VMID` picks exclusive. The mode can't be changed while
the console is on: Turn it off and on again.

Turning the console on changes the VM's configuration (args, hookscript, and the display in exclusive mode). It saves what
it replaced in `/etc/pve/lamco/vms/VMID.cfg`, and turning it off puts it back.

## What works

- The console in the browser and in native RDP clients.
- Text and image copy and paste, both ways, in the browser. Text both ways in a native RDP client.
- Sending files into the VM from the browser, which needs the guest agent.
- Paste as typing, for US-keyboard characters only (printable ASCII, tab and Enter). The console names the characters it
  can't type and types nothing unless you choose to go on without them.
- A picture that follows the guest when it changes resolution.
- One person at a time per VM through the console. The second person is told who has it open and since when. In coexist
  mode that lock doesn't cover noVNC.

So far it has been tested on one Linux guest, Fedora with Xfce on X11. Windows, KDE, sway and Wayland guests aren't
tested yet. Not promised: Sound, printer and drive sharing, copying files out of the VM, and more than one person
at once.

## What you need

- Proxmox VE 9 on amd64, and root on each node. It isn't tested on version 8 and won't install there.
- Port 8443 on each node, reachable from your computer at the same host name you use for the Proxmox web interface and within the node's pveproxy access rules. A reverse proxy in front of the web interface isn't supported: The page builds its address from the web interface's
  host name and port 8443, so it doesn't work behind a reverse proxy or under another name.
- Cisco's OpenH264 library on each node. Every console needs it, and without it none opens. Cisco's license doesn't
  let us ship it, so you download it from Cisco; the package's `OPENH264` file has the steps. Once it's installed,
  consoles open without a restart.

## Install

Download both packages from the page above, check them against the signed `SHA256SUMS`, then on every node, as root:

```bash
apt install ./lamco-pve-rdp_*_all.deb ./lamco-qemu-rdp_*_amd64.deb
```

Remove it with `apt remove lamco-qemu-rdp`. The package refuses while a VM still has the console as its only display.

To turn the console off for a VM, open the VM's Console button menu in the Proxmox web interface and choose "Turn off
Lamco RDP Console...", then confirm. The entry shows for users with Sys.Modify on the datacenter, the same privilege
turning it on needs. As root, `lamco-qemu-rdp vm off VMID` does the same. The change takes effect at the VM's next
start: A running VM keeps Lamco RDP Console until it's stopped and started again (a reboot inside the guest isn't
enough). A coexist VM keeps Proxmox's own noVNC console throughout. An exclusive VM gets its own display back, with
noVNC and SPICE, at that start.

## How the alpha ends

The license sets the alpha period at 90 days for each cluster, from the first time the gateway runs there. In this build,
every node shares one clock. For the last 14 days the console warns you. This build also stops opening new consoles on April 22, 2027, 120 days after it was built, even where a cluster's 90 days haven't run out. After the end no new console opens
and the console can't be turned on for more VMs. Your VMs keep running. On a coexist VM, the Console button opens
Proxmox's own console again. An exclusive VM has no graphical console until Lamco RDP Console is turned off and the VM is
stopped and started.

This build doesn't contact Lamco Development LLC or any other outside host. Its gateway makes one network connection, to
Proxmox's API on the same node, to check logins. These are descriptions of how this build behaves today, not promises.

## Known issues

These describe how this build behaves today.

- **Upgrading with a console open:** Installing a new package version restarts the gateway, which closes any open
  browser console. A VM's console engine that was in use at that moment keeps running the previous version until it's
  restarted. Reconnecting works. To move it to the new version, run `systemctl restart lamco-qemu-rdp@<vmid>` when no
  one is connected to that VM's console.
- **Clients without the graphics pipeline:** An RDP client that doesn't support the RDP graphics pipeline (RDPEGFX) gets
  a black picture and no error message. The browser console, FreeRDP 3 and Windows' Remote Desktop Connection use it.
- **Keys lost right after connecting:** In testing, keys typed in the first moments after connecting were lost twice,
  and it couldn't be reproduced afterward. If text typed right after connecting is missing characters, type it again.
- **Short pauses on a host short of CPU:** When the host can't give the console engine enough CPU, the engine reconnects
  its display link to QEMU every 1.5 to 2.5 s, and each time it can hold the VM's QEMU monitor for up to about 0.6 s.
  Proxmox actions on that VM that use the monitor at that moment wait that long.
- **Display inactive after many resolution changes:** After repeated resolution changes in the guest, its display can go
  inactive ("Display output is not active"). The guest's mode changes cause it, with or without the console.
- **A console engine that stops responding:** If a VM's console engine stops responding, it's restarted within a few
  seconds and that session ends. Open the console again.
- **A file the VM can't save:** When the VM refuses a sent file, the page says "The VM couldn't save the file." without
  saying why (for example, not enough free space in the VM).
- **Windows Remote Desktop:** It connects with a connection file, but only if the PC trusts the cluster's certificate
  authority or the node has a public certificate. Typing a one-time password into it hasn't been tested.

Other things to know:

- It has been tested on one Linux guest, Fedora with Xfce on X11. KDE, sway, Windows and Wayland guests are untested.
- One person at a time per VM. The lock covers the browser console and native RDP clients, both ways. In coexist mode
  noVNC works beside it and isn't covered.
- Paste as typing types US-keyboard characters only (printable ASCII, tab and Enter). The console names the characters
  it can't type and types nothing unless you choose to go on without them.
- The web interface opens the console from the gateway of the node you're logged in to. If the VM runs on another node,
  the console says "This VM is on node <name>; open its console from that node."
- Copying in the VM puts the text in your browser's clipboard (tested in Chrome only). To paste into the VM, press the
  paste shortcut or click Paste. In Chrome and other Chromium-based browsers, once you've allowed clipboard access, what
  you copied elsewhere is also offered to the VM when you come back to the console.
- A clone of a console VM won't start until you turn its console on or off; the message names the VM it was copied from.
  Templates haven't been tested.
- FreeRDP up to 3.15 shows a doubled picture on processors without SSE4.1. The fault is in FreeRDP, and it's fixed in
  FreeRDP 3.16.
- With a connection file, Windows Remote Desktop refuses a reused file and the message gives no reason (tested on
  Windows 11). The one-time-password case is still untested.

## Report a problem

Open an issue with the bug report form. Send the normal logs, never the trace logs: Trace logs can contain what was
typed and what was copied. This repository is public, so remove passwords, tickets, one-time passwords and anything
else you don't want shared. For anything private or security related, write to office@lamco.io.

## Licenses

- `lamco-qemu-rdp`, the console engine, gateway and browser page, is under the Alpha Evaluation License, Version 1,
  December 22, 2026: https://lamco.ai/legal/licenses/lamco-rdp-console/
- `lamco-pve-rdp`, which adds the button and dialogs to the Proxmox web interface, is under the AGPL-3.0-or-later.
  Its source: https://github.com/lamco-admin/lamco-pve-rdp
- The open-source libraries in the engine are listed with their licenses in the package, in
  `/usr/share/doc/lamco-qemu-rdp/`.

## Notices

Lamco RDP Console for Proxmox VE is not affiliated with or endorsed by Proxmox Server Solutions GmbH. Proxmox is a
registered trademark of Proxmox Server Solutions GmbH. OpenH264 Video Codec provided by Cisco Systems, Inc.

Lamco Development LLC, https://lamco.ai
