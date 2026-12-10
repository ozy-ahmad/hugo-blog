---
title: "When the Proxmox Host Fell Off the Network: A NIC Hang Post-Mortem"
date: 2026-12-04
slug: "nic-hang-post-mortem"
publish: true
draft: false
tags: ["homelab", "proxmox", "incident", "sre", "tailscale"]
categories: ["blog"]
summary: "My only Proxmox host fell off the network for about 8.5 hours while I was in Bangkok. The host was on, the network card was stuck. My post-mortem."
---

On 2 November I was in Bangkok when my only Proxmox host, `homelab10`, fell off the network for about 8.5 hours. The host was still on. The network card was stuck.

I wrote it up as a post-mortem, the same way I would at work, so next time I know what to do. I already wrote about the travel side in [my post about migrating my homelab from Thailand](/blog/migrating-my-homelab-remotely-from-thailand/). This post shows how I would handle an incident in a real production environment, with a root cause analysis.

All times are UTC+7.

## What happened

The "NAS down" alerts started around 06:00. I was sleeping, because I felt exhausted, and I only really started on my homelab around noon.

My first guess was a power outage, because lately my home often has scheduled power outages. NUT has been a troublemaker for me before: after a power outage it powered off my Proxmox host right away, over and over. So I believed this was the same thing. But this time it was the network card (NIC) that was stuck.

At first I just asked my mom if everything was turned on. Then I figured out that my Obsidian sync site, which runs on the NAS, was still up. That meant the NAS was up and the internet was up, but the NIC hang made everything on the Proxmox host go down. So I asked my brother-in-law to reboot it.

![The power button on homelab10, a ThinkCentre M920q](/images/homelab10-power-button.jpg)

Before that, I needed a way in. I decided to open SSH to the NAS through the Cloudflare tunnel, but I still put a filter on it: only my email, with a one-time password, can get through.

![How I got in from Bangkok while the host's network card was stuck](/images/nic-hang-outage-diagram.png)

| Time | What happened |
|---|---|
| 05:53 | The NIC on `homelab10` hangs. Everything on VLAN 40 drops off |
| ~06:00 | Last healthcheck ping from the NAS, "NAS down" alerts start |
| ~11:45 | I start looking. Tailscale shows the Pi-hole container offline, and the NAS isn't in my tailnet |
| ~12:30 | My mom confirms everything is powered on |
| ~13:00 | My Obsidian sync site on the NAS answers, so the NAS and the internet are up |
| ~13:30 | SSH to the NAS through the Cloudflare tunnel, behind an email login |
| ~13:45 | From the NAS: router and switch fine, all of VLAN 40 down. I fix the NAS DNS by hand |
| 14:22 | My brother-in-law gives the power button a short press. Clean shutdown, then boot |
| ~14:30 | All services back |
| 15:44 | Planned test reboot |

## Root cause

The host is a Lenovo ThinkCentre M920q with an onboard Intel I219 NIC, using the `e1000e` driver. At 05:53:21 the kernel log shows `Detected Hardware Unit Hang`, repeating every 2 seconds until the reboot. The NAS logged a short power blip at about the same time.

Everything is on a UPS, so nothing lost power. But the blip probably made the link drop and come back, and that hit a known `e1000e` bug with TSO, GSO and GRO offloads turned on.

The OS was fine the whole time. The MikroTik's ARP table showed every VLAN 40 entry as `failed` or `incomplete`, the power button press logged `Power key pressed short. Powering off...` and shut down cleanly, and `journalctl -b -1` showed the hang messages after the reboot.

The fix was to turn the offloads off, and keep it after a reboot under `vmbr0` in `/etc/network/interfaces`:

```text
        post-up /usr/sbin/ethtool -s nic0 wol pg
        post-up /usr/sbin/ethtool -K nic0 tso off gso off gro off
```

At 15:44 I did a planned reboot to check that the network fix survives a boot. The host went down at 15:44:29 and was back at 15:45:30, all guests were up by 15:50, and Traefik answered at 15:53:43. So about 9 minutes from reboot to a working cluster.

## What the outage exposed: NUT was broken

I did not notice it at the time, but while I was on the host I found that `nut-monitor` had not started once since 10 September.

My old fix for the NUT boot loop was a 2-minute delay, `ExecStartPre=/bin/sleep 120`. But systemd only gives a service 90 seconds to start by default, so it killed the service and tried again, 12,298 times on the previous boot. For seven weeks I had no UPS protection.

The corrected override adds `TimeoutStartSec=180`:

```ini
# /etc/systemd/system/nut-monitor.service.d/override.conf
[Unit]
Wants=network-online.target
After=network-online.target

[Service]
TimeoutStartSec=180
ExecStartPre=
ExecStartPre=-/usr/bin/systemd-tmpfiles --create /usr/lib/tmpfiles.d/nut-client.conf
ExecStartPre=/bin/sleep 120
```

Three weeks later, on 24 November, a real 1.5-hour power cut drained the UPS, and NUT shut everything down cleanly. So the fix worked for the problem I had on 2 November.

It didn't last, though. When the power came back, the battery was still below 10%, so the UPS reported low battery, and `nut-monitor` shut the host down again on every boot. That same day I replaced this override with a boot guard. It keeps the 2-minute delay, then waits up to about 55 minutes until the UPS is on mains with no low-battery or forced-shutdown flag before `nut-monitor` starts. So don't copy the override above as it is. I haven't tested the guard in a real low-battery boot yet. In a planned unplug test on 26 November it started right away, because the battery wasn't low. The full story is for another post.

The outage also left my Proxmox Backup Server container (CT 105) unable to open its datastore on the NAS (`Permission denied (os error 13)`). `pct reboot 105` fixed it that time. It came back after the 24 November outage too, and I still don't know the real cause.

## How I used AI

I did use AI to check the logs, to troubleshoot, and most importantly to document it as a post-mortem for future reference.

## What I learned

Sometimes we need to be physically at the server to do something, for example a reboot. But we can make sure we still have backup access, like two Tailscale subnet routers, two DNS servers and a cloudflared tunnel, and keep single points of failure to a minimum.

## Action items

| Action | Status |
|---|---|
| NIC offloads off, kept after reboot | ✅ Done 2 Nov |
| NAS uses two DNS servers: the Pi-hole on the NAS first, then `1.1.1.1` | ✅ Done 2 Nov |
| Fix the NUT override (`TimeoutStartSec=180`) | ✅ Done 2 Nov. Replaced on 24 Nov by a boot guard that waits for the battery to recover |
| Second Tailscale subnet router on the NAS | ✅ Done 2 Nov |
| Emergency SSH and DSM access through the Cloudflare tunnel, email login only | ✅ Done 2 Nov |
| Tailscale split DNS for my home domains | ✅ Done |
| Second healthcheck from the MikroTik, to tell "internet down" from "NAS down" | ➖ Skipped. Opening my Obsidian sync site tells me the same thing |
| Remote power control (BIOS power-on after AC loss, check for Intel AMT) | 🟡 BIOS part done: the host powered itself on in a planned unplug test on 26 Nov. AMT or a smart plug is still open |

Next time, before I ask anyone at home to press a button, I will:

1. Check when the last healthcheck ping arrived.

2. Open my Obsidian sync site to see if the internet at home is up.

3. SSH into the NAS through the tunnel and ping every VLAN from there.
