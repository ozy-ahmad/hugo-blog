---
title: "Migrating My Homelab Remotely from Thailand"
date: 2026-12-03
publish: true
draft: false
tags: ["homelab", "kubernetes", "gitops", "talos", "networking"]
categories: ["blog"]
summary: "I rebuilt my Talos + GitOps cluster over Tailscale from Bangkok, saved the risky network changes for when I got home, and still got locked out once by a power blip."
---

On the morning of 2 November I was in my Airbnb room in Bangkok, and my homelab dashboard wouldn't load.

I checked Telegram and saw that Uptime Kuma had been sending alerts since about six that morning. Everything on `homelab10`, my only Proxmox host, was down, and the NAS looked down too. My first thought was that something had broken and I couldn't fix it from there.

But Obsidian, which syncs through the NAS, was still working, so the NAS wasn't really down. I messaged my family to ask if the power had gone out at home. It had, but it was back on. Before asking them to touch the server, I wanted to check what was actually down, so I needed another way into my home network.

Before I get to how I got back in, here is how I ended up rebuilding my cluster from Thailand in the first place.

## Why not wait until I got home?

I set up the original Talos cluster at home, then left for Bangkok on 10 October for about six weeks. My plan was to move the whole cluster to GitOps, and I could have waited until I got back on 20 November.

I didn't want to wait. The whole point of GitOps is that Git can rebuild the cluster, and I wanted to test if my disaster recovery actually works. Tearing the cluster down and rebuilding it from another country, with nobody at home who could fix it for me, felt like a real test.

![bangkok-trip](/images/bangkok-trip.jpg)
*Bangkok.*

## The single point of failure

My remote access had one weak spot. Tailscale gets me into my home network through a subnet router (a machine that forwards Tailscale traffic into my local networks). That router is a small LXC container (CT 101) on `homelab10`. The same container also runs Pi-hole, my main DNS server.

So the Proxmox host I wanted to re-network was also my only way into the network. If I broke the switch port it sits on, or its Linux bridge, I would be locked out until I got home.

![homelab-rack](/images/homelab-rack.jpg)
*My homelab rack at home.*

## Two stages: remote-safe now, the network later

I split the work into two stages.

**Stage A, from Bangkok:** build the whole GitOps setup (Argo CD, Cilium, Traefik, External Secrets with Bitwarden, the NFS CSI driver) on the subnet the cluster already lived on, VLAN 40. Also prepare everything VLAN 50 would need, without switching anything over.

**Stage B, at home:** make the Proxmox bridge VLAN-aware, turn the switch port into a trunk, and move the cluster to VLAN 50.

My plan also listed five things not to touch remotely. Getting any of them wrong would cut the path Tailscale uses:

| Don't touch remotely | Why |
|---|---|
| Switch port 4 (Proxmox host) and port 1 (router trunk) | A wrong VLAN mode cuts off the host and CT 101 |
| Proxmox `/etc/network/interfaces` (`vmbr0`, `ifreload -a`) | A broken bridge takes the host off the network |
| Router settings that serve the host and CT 101 (`ether1`, VLAN 40 address and DHCP) | Same result from the router side |
| New firewall drop rules | A wrong drop can block Tailscale's return traffic |
| Tagging the running Talos VMs with VLAN 50 | The port and bridge didn't carry VLAN 50 yet, so the VMs would go offline |

Everything else (Argo CD, new router address lists, a new NFS share or a Git branch) only added new things without changing what was already running, so it was safe to do remotely.

Honestly, I didn't keep that list in my head. I just stuck to the tasks marked as remote-safe and left the rest for later.

I planned four remote sprints over about a month, from 21 October to 19 November, but I finished all four in the first week, by 27 October. That left three weeks of waiting for the on-site part.

## Additive changes only

Sprint 2 prepared the network for VLAN 50 without changing anything already in use:

- Made the Talos nodes' DHCP leases static, then shrank the VLAN 40 DHCP pool.

- Created the VLAN 50 interface, its DHCP server and address lists on the MikroTik router, but no firewall rules yet.

- Advertised `192.168.50.0/24` through Tailscale.

- Created a new NFS share on the Synology and MinIO buckets for backups.

- Trunked two empty switch ports, never the one the host uses.

For every router change I used MikroTik's Safe Mode. In the RouterOS terminal, I press `Ctrl+X` before running any command, and press `Ctrl+X` again when I'm done and my session still works. If my SSH session drops before that, RouterOS rolls everything back after about nine minutes, so a bad router change can't lock me out while I'm in another country.

## Rebuilding the cluster over Tailscale

Sprint 4 sounds scary: destroy the three Talos VMs and rebuild the cluster from Git. But it was safe to do remotely. Only the VMs changed, not Proxmox or the network, so CT 101 and Tailscale were never at risk. There was also no data to lose, because on 22 October the cluster had no persistent volumes, only `kube-system` pods.

I also replaced the Talos PKI (the cluster's certificates and keys), because the old one had leaked into Git history and a chat. Then I ran `tofu apply` to recreate the VMs, applied each node's config and bootstrapped the cluster. After that I installed Cilium without kube-proxy, and Argo CD with two seed secrets (the Git deploy key and the Bitwarden token). Argo CD's sync waves (the order it deploys apps in) brought up everything else.

One problem I hit: my old `~/.talos/config` still had the old certificates, so `talosctl` failed with `x509: certificate signed by unknown authority`. A new PKI means you need a new client config too.

The rebuild took a few hours. I didn't time it.

At the end of Sprint 4, I wrote the whole VLAN 50 change as two draft pull requests, one in `homelab-infra` and one in `homelab-gitops`. Once CI validated them, I left both unmerged, so the risky part was ready but not applied yet.

## The day I lost access anyway

Back to 2 November. At 05:53 a short power blip hit the house. Everything is on a UPS, so nothing lost power, but the blip probably made the network link drop and come back (a link flap). That triggered a known bug in the `e1000e` driver of the host's built-in Intel network card, and the network card froze. Proxmox kept running, but it was off the network for about eight and a half hours.

CT 101 went down with it, and so did my Tailscale access and my main DNS. The NAS was still up, but it only knew one DNS server, the one that had just disappeared, so my monitoring reported it as down too.

I got back in through a Cloudflare tunnel that was already running on the Synology for Obsidian sync. That site still loaded, so I knew the NAS had internet. I turned on Cloudflare Zero Trust, published an SSH route to the NAS through the tunnel behind an Access login, and checked the network from inside the house. Everything answered except VLAN 40, so the host wasn't actually dead.

At 14:22 my family gave the server's power button a short press. It shut down cleanly and came back up with everything on it.

I wrote the full post-mortem, with the timeline, the root cause and the broken UPS shutdown I found that day, in [When the Proxmox Host Fell Off the Network](/blog/nic-hang-post-mortem/).

My own changes didn't cause the outage, because I stuck to remote-safe tasks. The problem was having one box doing two critical jobs. The fix was already in my notes as an optional step, a second Tailscale subnet router on the Synology, and I hadn't done it. I set it up that afternoon and tested it, and the NAS took over as the primary route for all four subnets.

It runs as a Docker Compose project in Synology's Container Manager. This is my compose file today (it also has VLAN 50 now):

```yaml
services:
  tailscale:
    image: tailscale/tailscale:v1.104.4
    container_name: tailscale
    hostname: synology-nas
    network_mode: host                # needed to route into the home subnets
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./state:/var/lib/tailscale    # keeps the login across restarts
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}      # from a .env file, never in the compose file
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_HOSTNAME=synology-nas
      - TS_USERSPACE=false
      - TS_ROUTES=192.168.20.0/24,192.168.40.0/24,192.168.50.0/24,192.168.70.0/24
      - TS_ACCEPT_DNS=false
    restart: unless-stopped
```

`TS_ACCEPT_DNS=false` is important for me. If the NAS took its DNS from Tailscale, it would depend on the Pi-holes again, which was the problem during the outage. After it started, I approved the routes in the Tailscale admin console and turned off key expiry for this machine.

Tailscale picks one primary router per subnet and fails over to the other one. To see which one is primary:

```bash
tailscale status --json | jq '.Peer[] | {HostName, PrimaryRoutes}'
```

## Coming home: the on-site cutover

I got back on 20 November and did Stage B on the 21st.

Even at home I added safety nets. I ran `tailscale set --accept-routes=false` on my laptop, so my rollback path went over the local network and not through CT 101. Before that, my laptop was reaching the switch and the Proxmox host through Tailscale even though I was sitting next to them.

Before making the Proxmox bridge VLAN-aware, I started a five-minute rollback timer on the host itself:

```bash
cp /etc/network/interfaces /root/interfaces.bak
systemd-run --on-active=5min --unit=vmbr0-rollback /bin/sh -c 'cp /root/interfaces.bak /etc/network/interfaces && ifreload -a'
```

Because it runs on the host, it still works if the network drops, and after five minutes the old config comes back on its own. My checks passed, so I cancelled it with `systemctl stop vmbr0-rollback.timer`.

After three weeks, the draft PRs were out of date. The `homelab-gitops` branch was 48 commits behind `main`, and the `homelab-infra` branch hit three merge conflicts. I rebased both before merging.

Then I rebuilt the cluster on VLAN 50. Nothing locked me out and the network never went down, but a few things needed fixing:

- Argo CD sync waves deadlocked, because the ServiceMonitor CRDs arrived in a later wave than the apps that needed them.

- The NFS CSI controller was scheduled on the control plane node, which has no network interface on the storage VLAN.

- My Cilium egress policy put every selected pod in default-deny until I set `enableDefaultDeny: false`.

- Scanopy came back with an empty database. Its Postgres used local-path storage on a node I had just destroyed, so I restored it from the dump on the NAS.

- Two days later, every request from the NAS to Traefik took about 6.4 seconds. The workers now had a network interface on the storage VLAN, so their replies to the NAS skipped the router. The router only saw half of each connection and dropped the packets as invalid. A MikroTik `notrack` rule, which skips connection tracking for that traffic, fixed it.

At the end of the rebuild I had three nodes on VLAN 50, a separate storage network, and all 24 apps Synced and Healthy in Argo CD.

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

I wanted to see if I could run, and even tear down, my homelab from another country, and it worked. The risk didn't come from anything I typed, though. It came from a power blip and a design I hadn't questioned.
