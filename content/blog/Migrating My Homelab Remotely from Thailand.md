---
title: "Migrating My Homelab Remotely from Thailand"
date: 2026-12-03
publish: true
draft: false
tags: ["homelab", "kubernetes", "gitops", "talos", "networking"]
categories: ["blog"]
summary: "I rebuilt my Talos + GitOps cluster over Tailscale from Bangkok, kept the risky network change for when I got home, and still lost access once, to a power blip."
---

It was late morning on 2 November, and I was in my Airbnb room in Bangkok when my homelab dashboard wouldn't load.

Telegram had the rest of the story. Uptime Kuma had been sending alerts since about six that morning: everything on `homelab10`, my only Proxmox host, was down, and the NAS looked down too. My first thought was simple. Something broke, and I can't fix it from here.

Then I noticed something didn't fit. Obsidian, which syncs through the NAS, was still working. So the NAS wasn't really down.

I messaged my family to ask if the power had gone out at home. It had, but it was back on. Before asking anyone to start pressing buttons, I wanted to see for myself, and that meant finding a way into my home network without the one I'd just lost.

To explain how I got there, I need to go back three weeks.

## Why not wait until I got home?

I set up the original Talos cluster at home, then left for Bangkok on 10 October for about six weeks. The plan was to move the whole cluster to GitOps, and I could have waited until I got back on 20 November.

I didn't want to. The point of GitOps is that Git can rebuild the cluster, and I wanted to prove my disaster recovery actually works. What better test than tearing the cluster down and rebuilding it from another country, with nobody at home who could fix it for me?

![bangkok-trip](/images/bangkok-trip.jpg)
*Bangkok.*

## The branch I was sitting on

My remote access had one weak spot. Tailscale gets me into the home network through a subnet router, and that router is a small LXC container (CT 101) on my only Proxmox host, `homelab10`. The same container also runs my main Pi-hole.

So the host I wanted to re-network was also the host carrying my only way in. One wrong change to the switch port it sits on, or to its Linux bridge, and I'd be locked out until I flew home.

![homelab-rack](/images/homelab-rack.jpg)
*My homelab rack at home.*

## Two stages: remote-safe now, the network later

The plan split the work in two.

**Stage A, from Bangkok:** build the whole GitOps setup (Argo CD, Cilium, Traefik, External Secrets with Bitwarden, the NFS CSI driver) on the subnet the cluster already lived on, VLAN 40. Also prepare everything VLAN 50 would need, without switching anything over.

**Stage B, at home:** make the Proxmox bridge VLAN-aware, turn the switch port into a trunk, and move the cluster to VLAN 50.

The plan also listed five things not to touch remotely: the two switch ports, the Proxmox network config, the router settings that serve the host and CT 101, new firewall drop rules, and tagging the running Talos VMs with VLAN 50. Each one, done wrong, cuts the path Tailscale uses.

Honestly, I didn't keep that list in my head. What I did was simpler: I only picked up tasks the plan marked as remote-safe. Anything else waited.
The plan spread four remote sprints over about a month, 21 October to 19 November. I finished all four in the first week, by 27 October. That left three weeks of waiting for the on-site part.

## Additive changes only

Sprint 2 prepared the network for VLAN 50 without changing anything already in use:

- Made the Talos nodes' DHCP leases static, then shrank the VLAN 40 DHCP pool.

- Created the VLAN 50 interface, its DHCP server and address lists on the MikroTik router, but no firewall rules yet.

- Advertised `192.168.50.0/24` through Tailscale.

- Created a new NFS share on the Synology and MinIO buckets for backups.

- Trunked two empty switch ports, never the one the host uses.

For every router change I used MikroTik's Safe Mode. If my SSH session drops before I commit, RouterOS rolls everything back after about nine minutes. From another country, that's the difference between a mistake and a flight home.

## Rebuilding the cluster over Tailscale

Sprint 4 was the scary-sounding part: destroy the three Talos VMs and rebuild the cluster from Git. It was actually safe to do remotely. Only the VMs changed, not Proxmox or the network, so CT 101 and Tailscale were never at risk. And there was no data to lose: on 22 October the cluster had no persistent volumes, only `kube-system` pods.

I also rotated the Talos PKI, because the old one had leaked into Git history and a chat. Then it was `tofu apply`, apply each node's config, bootstrap, install Cilium without kube-proxy, install Argo CD with two seed secrets, and let the sync waves bring up everything else.

One gotcha: my old `~/.talos/config` still held the old certificates, so `talosctl` failed with `x509: certificate signed by unknown authority`. A new PKI means a new client config too.

The rebuild took a few hours. I didn't time it.
The last step of Sprint 4 mattered most. I wrote the whole VLAN 50 change as two draft pull requests, one in `homelab-infra` and one in `homelab-gitops`. CI validated them, and then I left them alone. The risky change was written and checked, just not applied.

## The day I lost access anyway

On 2 November at 05:53, a short power blip hit the house. Everything is on a UPS, so nothing lost power, but the blip probably caused a link flap. That triggered a known bug in the `e1000e` driver of the host's onboard Intel NIC, and the NIC hung. Proxmox kept running, but it was off the network for about eight and a half hours.

CT 101 went with it, and so did my Tailscale access and my main DNS. The NAS was still up, but it only knew one DNS server, the one that had just disappeared, so my monitoring reported it as down too.

What got me back in was a Cloudflare tunnel already running on the Synology for Obsidian sync. That site still loaded, so I knew the NAS had internet. I turned on Cloudflare Zero Trust, published an SSH route to the NAS through the tunnel behind an Access login, and checked the network from inside the house. Everything answered except VLAN 40. The host looked dead, but it wasn't.

At 14:22 my family pressed the power button on the server. A short press, a clean shutdown, and the host came back with everything on it.

Staying remote-safe protected me from my own changes. What took me down was a single box doing two critical jobs. The fix was already in my notes as an optional step, a second Tailscale subnet router on the Synology, and I hadn't done it. I did it that afternoon and checked it: the NAS took over as the primary route for all four subnets.

## Coming home: the on-site cutover

I got back on 20 November and did Stage B on the 21st.

Even at home I added safety nets. I ran `tailscale set --accept-routes=false` on my laptop, so my rollback path went over the local network and not through CT 101. Before making the Proxmox bridge VLAN-aware, I started a five-minute `systemd-run` timer that would restore the old network config on its own, and cancelled it once the checks passed.

The draft PRs had aged in three weeks. The `homelab-gitops` branch was 48 commits behind `main`, and the `homelab-infra` branch hit three merge conflicts. I rebased both before merging.

Then the cluster rebuild on VLAN 50. Nothing locked me out, and the network never went down. But a handful of things needed fixing:

- Argo CD sync waves deadlocked, because the ServiceMonitor CRDs arrived in a later wave than the apps that needed them.

- The NFS CSI controller landed on the control plane, which has no leg on the storage VLAN.

- My Cilium egress policy put every selected pod in default-deny until I set `enableDefaultDeny: false`.

- Scanopy came back with an empty database. Its Postgres used local-path storage on a node I had just destroyed, so I restored it from the dump on the NAS.

- Two days later, every request from the NAS to Traefik took about 6.4 seconds. The new storage leg meant replies took a different path, so the router dropped packets as invalid. A MikroTik `notrack` rule fixed it.

End state: three nodes on VLAN 50, a separate storage network, and all 24 apps Synced and Healthy in Argo CD at the end of the rebuild.

## What I'd keep, and what I'd change

**Keep:**

- Splitting work into remote-safe and on-site, and only doing the first kind from abroad.

- Additive-only changes remotely.

- Writing the risky change as a draft PR, checked and ready, but not merged.

- Safe Mode and rollback timers for anything network-related.

**Change:**

- No single box for remote access and DNS. That was the real risk, and I'd left its fix as optional.

- Rebase draft PRs before the trip home, not on the day.

- Back up local-path data before every rebuild.

- Time the rebuild properly. The VLAN 50 rebuild took about three hours, mostly because pulling Talos images was slow that day.

I wanted to know whether I could run, and even tear down, my homelab from another country. I could. What I didn't expect was where the risk came from: a power blip and a design I hadn't questioned, not anything I typed.
