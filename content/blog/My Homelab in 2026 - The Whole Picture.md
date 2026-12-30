---
title: "My Homelab in 2026: The Whole Picture"
date: 2026-12-30
slug: "my-homelab-2026"
publish: true
draft: false
tags: ["homelab", "kubernetes", "gitops", "talos", "proxmox"]
categories: ["blog"]
summary: "The homelab where I learn Kubernetes by building, breaking and rebuilding it: one mini PC, one NAS and a MikroTik router running a Talos cluster. Here is the whole setup, layer by layer, and what each later post in this series covers."
---


My homelab is where I learn how the systems I work with actually behave.

I'm a cloud platform engineer, and I'm exploring Kubernetes more deeply. Reading the docs only takes me so far, so I build things myself, break them on purpose, and rebuild them from Git. My test is simple: if I can delete my cluster and bring it back without guessing, I understand it. If I can't, I've found the next thing to learn.

This post is the map of that homelab. It shows every layer from the router up to the apps, what runs where, and where the data goes. Each layer has, or will get, its own post, and I link to them at the end.

## Why I run a homelab

Learning by doing is the best way I know to learn something new, and a homelab is where I get to do it. Right now I'm studying for the CKA, so I run two Kubernetes clusters: a practice lab on three Ubuntu VMs that I build by hand with `kubeadm`, and a "production" cluster on Talos Linux that hosts my own apps.

My homelab is also where I self-host. Immich replaces Google Photos for me, the NAS holds my files, and Pi-hole runs my DNS. There's a lot more to explore in self-hosting, and I might write about it later.

I built a lot of it with AI help, for brainstorming and research. The rule I set myself is that I have to be able to explain every part without the AI. Writing these posts is part of that.

## The hardware

It is a small setup. Everything fits on one shelf.

| Role                | Device                                                                      |
| ------------------- | --------------------------------------------------------------------------- |
| Router and firewall | MikroTik hEX (RB750Gr3)                                                     |
| Switch              | Ruijie RG-ES208GC (managed, 8 ports)                                        |
| Desk switch         | TP-Link TL-SG1005D (unmanaged, 5 ports, gigabit), connects my PC to the Ruijie |
| Wi-Fi               | Ruijie RAP2200 access point                                                 |
| Compute             | Lenovo ThinkCentre M920q (i7-8700, 32 GB RAM, 512 GB NVMe) running Proxmox |
| Storage             | Synology DS225+                                                             |
| Power               | APC Back-UPS BX1600MI, connected to the NAS by USB |
| Internet            | Two ISPs, the second one for failover                                       |
| Agent machine       | MacBook Air M1 running Omarchy on Asahi Linux, where my AI agents run       |

![homelab-hardware-labeled](/images/homelab-hardware-labeled.jpg)
*Everything on one shelf. The NAS, the UPS and the MacBook sit behind the rack.*

The MacBook is where my AI agents run. When I'm home, I work on them from my desktop PC, which also runs Omarchy, through [Herdr](https://herdr.dev), a terminal multiplexer for coding agents. When I travel, I take the MacBook with me.

By my rough estimate, the whole setup draws about 55 to 60 W overnight. That covers everything on the UPS except my desktop PC: the Proxmox host, the NAS, the MikroTik router, both switches and the Wi-Fi access point. The two ISP routers and the MacBook aren't on the UPS, so they aren't in that number. My PC shares the same UPS, and with it switched on the total climbs to around 100 W.

At about 58 W around the clock, that comes to roughly 42 kWh a month. My house is on a 900 VA prepaid meter at the non-subsidised rate of Rp1.352 per kWh ([PLN's tariff for October to December 2026](https://batarienergy.com/tarif-listrik); the subsidised 900 VA rate is Rp605), so the homelab costs me about **Rp56.500 a month** before tax. With the regional electricity tax of up to 10%, call it Rp62.000.

### How I measured it

I don't own a power meter, so I read it from the UPS. The NAS already talks to the UPS over USB and shares its readings on the network with NUT (Network UPS Tools), so any machine on the LAN can query it:

```bash
upsc ups@192.168.70.254 ups.load              # 14  (percent)
upsc ups@192.168.70.254 ups.realpower.nominal # 900 (watts)
```

My UPS doesn't report watts directly. It reports `ups.load`, the percentage of its rated capacity in use, and the rating itself, 900 W. So the estimate is a single multiplication:

```text
watts = load % × 900 W ÷ 100
14% × 900 W ÷ 100 = 126 W
```

That 14% reading was taken during the day with my PC on, which is why it's well above the overnight figure.

One reading tells you very little, so I log it. A systemd timer on the Proxmox host runs a short script every five minutes that saves the time, load, rating, estimated watts and UPS status to a CSV file. For the homelab-only figure I used one night's readings, from midnight to 07:00 local time, after I switched my PC off. With the PC on, readings sit around 100 W and sometimes reach 135 W, so I left those hours out.

So treat 55 to 60 W as a rough estimate. The UPS reports load in whole percent, so the number moves in 9 W steps. It also comes from the UPS's own sensor, which isn't a calibrated meter, and I don't know how far off that sensor is at a load this low. The real draw could be somewhat higher or lower. For a feel of what a homelab like this costs to run, that's good enough. For an exact figure, I'd need a plug-in power meter between the wall and the UPS.

There is one Proxmox host, which means one single point of failure. I found out what that means in practice when [the host's network card hung while I was in Bangkok](/blog/nic-hang-post-mortem/).

## The layers

From the bottom up, the homelab has four layers:

1. **Network.** The MikroTik is the gateway and the main firewall between six VLANs: switch management, clients, guests, Proxmox, Kubernetes and storage. I explain the split in [VLAN Segmentation for a Home Network](/blog/vlan-segmentation-for-a-home-network/).
2. **Proxmox.** The M920q runs small LXC containers for services, three Talos Linux VMs for Kubernetes, and three Ubuntu VMs for my CKA lab.
3. **The NAS.** The Synology runs its own containers and gives the cluster NFS and iSCSI storage.
4. **Kubernetes.** Three Talos nodes (one control plane and two workers), with Argo CD pulling everything from Git.

![homelab-layers-diagram](/images/homelab-layers-diagram.png)
*The four layers, from the network up to the apps.*

Here is the same homelab in full detail: every device, VLAN, service and backup path.

![homelab-architecture](/images/homelab-architecture.png)
*The full architecture. Solid lines are network links and changes, dashed lines are backups.*

## What runs where

I keep some services outside Kubernetes on purpose. If the cluster is down, I still need DNS, I still need an alert telling me it is down, and I still need the state file that rebuilds it. So those things never live inside the cluster.

**On Proxmox, in LXC containers:**

- Pi-hole with Unbound, my main DNS
- Proxmox Backup Server
- Nginx Proxy Manager, for the admin web UIs
- 9Router, an AI gateway
- The Scanopy daemon, which scans the network for Scanopy
- Tailscale subnet router, for remote access

**On Proxmox, as VMs:**

- The three Talos VMs that run my Kubernetes cluster
- Three Ubuntu 24.04 VMs for my CKA practice lab

The lab is a second cluster that I build by hand with `kubeadm`, break on purpose, and reset from a Proxmox snapshot. OpenTofu keeps it separate from Talos, with its own state file and VM IDs, so tearing it down can't touch the cluster that runs my apps.

**On the Synology NAS:**

- Immich, for photos
- CouchDB for Obsidian LiveSync, so my notes sync between my laptop and phone
- A second Pi-hole and Unbound, so DNS survives one of them going down
- Uptime Kuma, which watches everything else and sends alerts to Telegram
- MinIO, which holds the OpenTofu state and the etcd snapshots
- A second Tailscale subnet router, so remote access survives if one goes down

**In Kubernetes:**

- The 2 apps: Scanopy (a network map that updates itself) and my personal finance dashboard
- Argo CD manages 26 apps in total, so the other 24 are platform components that keep those 2 running: Cilium, Traefik, cert-manager, External Secrets, external-dns, the storage drivers, kube-prometheus-stack, Homepage, and Argo CD itself

## How a change reaches the cluster

I use two Git repos, and they work in opposite directions.

`homelab-infra` holds OpenTofu for the VMs and the Talos machine config. I apply it by hand. That is push.

`homelab-gitops` holds everything that runs inside the cluster. Argo CD watches it and applies every change on its own. If I `kubectl edit` something by hand, Argo CD puts it back the way Git says. That is pull.

I split them for two reasons. The cluster can't create the machines it runs on. And a deploy key gives access to a whole repo, not one folder, so the cluster can never read the keys that rebuild it.

## Where the data goes

Git rebuilds my config. It doesn't rebuild my data. So the data has its own path:

- **Proxmox Backup Server** backs up the LXCs every night. Its datastore is an NFS share on the NAS. It doesn't back up the Talos VMs, and that's on purpose: OpenTofu and Git rebuild them, and the etcd snapshots below hold the cluster state.
- **Hyper Backup** copies the NAS's Docker and Kubernetes shares to Google Drive every day, encrypted.
- **Scanopy's database** runs on an iSCSI disk from the NAS, so it can move to either worker. That disk sits on the same NAS, so it isn't a backup. The backup is a nightly `pg_dump` to NFS, and I tested a restore of it.
- **etcd** is snapshotted every day to MinIO.

One thing I haven't tested yet is restoring from the Google Drive copy. Until I do, I can't say for sure that it works.

## What is still rough

- One Proxmox host. If it dies, everything on it dies with it. I plan to add more mini PCs, and ports 5 and 6 on the Ruijie switch are already set up for Proxmox nodes 2 and 3. But a second box alone wouldn't fix this. Two Proxmox nodes can't survive losing either one, because neither has a majority vote. Real high availability needs a third vote (a third node or a small QDevice), storage every node can reach, and Kubernetes control planes spread across the machines. Adding the hardware is the easy part.
- A UPS doesn't stop every problem. A short power blip still froze the host's network card while I was abroad, and [I was cut off for about eight and a half hours](/blog/migrating-my-homelab-remotely-from-thailand/).
- Prometheus keeps its data on one worker's local disk. If I rebuild the cluster, the metric history is gone. That is a trade-off I accepted.

## The rest of this series

Already published:

- [Migrating My Homelab Remotely from Thailand](/blog/migrating-my-homelab-remotely-from-thailand/)
- [When the Proxmox Host Fell Off the Network: A NIC Hang Post-Mortem](/blog/nic-hang-post-mortem/)
- [VLAN Segmentation for a Home Network](/blog/vlan-segmentation-for-a-home-network/)

Coming next:

- A tour of my two GitOps repos
- Secrets in a homelab: SOPS/age, Bitwarden and External Secrets
- Argo CD app of apps and sync waves in practice
- Cilium and Traefik: why I use both
- Monitoring with kube-prometheus-stack
- Running a homelab with AI agents without losing ownership
