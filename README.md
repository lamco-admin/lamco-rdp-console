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
- Paste as typing, for characters on a US keyboard. The console names any others and asks first.
- A picture that follows the guest when it changes resolution.
- One person at a time per VM through the console. The second person is told who has it open and since when. In coexist
  mode that lock doesn't cover noVNC.

So far it has been tested on one Linux guest, Fedora with Xfce on X11. Windows, KDE, sway and Wayland guests aren't
tested yet. Not promised: Sound, printer and drive sharing, copying files out of the VM, and more than one person
at once.

## What you need

- Proxmox VE 9 on amd64, and root on each node. It isn't tested on version 8 and won't install there.
- Port 8443 on each node, reachable from your computer at the same host name you use for the Proxmox web interface and within the node's pveproxy access rules. A reverse proxy in front of the web interface isn't supported.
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
every node shares one clock. For the last 14 days the console warns you. After the end no new console opens
and the console can't be turned on for more VMs. Your VMs keep running. On a coexist VM, the Console button opens
Proxmox's own console again. An exclusive VM has no graphical console until Lamco RDP Console is turned off and the VM is
stopped and started.

This build doesn't contact Lamco Development LLC or any other outside host. Its gateway makes one network connection, to
Proxmox's API on the same node, to check logins. These are descriptions of how this build behaves today, not promises.

## Known issues

- Windows Remote Desktop connects with a connection file, but only if the PC trusts the cluster's certificate authority
  or the node has a public certificate. Typing a one-time password into it hasn't been tested.
- FreeRDP up to 3.15 shows a doubled picture on processors without SSE4.1. The fault is in FreeRDP.
- Open a console VM's console from the web interface of the node it runs on. Opening it from another node's web
  interface doesn't work yet.
- Copy and paste go both ways automatically. Once the browser has clipboard permission, what's on your clipboard is sent
  to the VM when the console gets focus.
- Cloning a console VM, or making a template from one, hasn't been tested.
- Restarting the gateway service ends open sessions. The browser page reconnects by itself.
- An RDP client that doesn't support the graphics pipeline shows a black picture and no message.
- Windows Remote Desktop shows only a vague error when a password or connection file has expired or was already used.
- Paste as typing covers US-keyboard characters only. The console names the others and asks first.
- Twice in our testing, keys typed just after connecting were lost. We couldn't reproduce it and don't know the cause.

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
