---
title: "VLAN Segmentation for a Home Network"
date: 2026-12-03
publish: true
draft: false
tags: ["homelab", "networking", "mikrotik", "kubernetes", "vlan"]
categories: ["blog"]
summary: "My Kubernetes nodes shared a VLAN with the Proxmox host that runs them. Here is how I split my home network into six VLANs, moved the cluster to its own VLAN, and checked that a pod can't reach the hypervisor."
---

My Kubernetes nodes used to share a VLAN with the Proxmox host that runs them. If someone broke into a pod, there was no firewall between that pod and the hypervisor.

I used VLANs from the beginning, when I first set up my homelab network. At first I did it to keep guests off my homelab, and partly for learning. Later I added VLAN 50 to isolate Kubernetes.

In this post I will show you how my home network is split into VLANs, why I moved the cluster to its own VLAN, and how I tested that the move actually blocks what I wanted to block.

## My setup

- Router: MikroTik hEX (RB750Gr3). It is the gateway for every VLAN and the only firewall between them.

- Switch: Ruijie RG-ES208GC, an 8-port managed switch.

- Wi-Fi: Ruijie RAP2200 access point.

- One Proxmox host (`homelab10`) running the Talos Kubernetes VMs and a few LXC containers.

- A Synology NAS for storage.

![homelab-network-gear](/images/homelab-network-gear.jpg)
*My Ruijie switch (left) and the MikroTik hEX router (white, in the middle).*

## My VLANs

| VLAN | Name | Subnet | What's on it |
|---|---|---|---|
| 1 | Default | – | Switch management (native VLAN) |
| 20 | Clients | 192.168.20.0/24 | My PC, laptop, phones, Wi-Fi devices |
| 30 | Guest | 192.168.30.0/24 | Guest Wi-Fi, internet only |
| 40 | Proxmox | 192.168.40.0/24 | The Proxmox host and its LXC containers |
| 50 | K8s | 192.168.50.0/24 | The Kubernetes nodes (since 21 November) |
| 70 | Storage | 192.168.70.0/24 | The NAS |



![vlan-segmentation-diagram](/images/vlan-segmentation-diagram.png)
*How my network is split. Every VLAN goes through the router, and the red dashed arrows are traffic it drops.*

The router has one VLAN interface for each of these on `ether1`, and each interface has the `.1` address of its subnet as the gateway. For VLAN 50 it is two commands on the MikroTik:

```routeros
/interface vlan add name=vlan50-k8s vlan-id=50 interface=ether1
/ip address add address=192.168.50.1/24 interface=vlan50-k8s
```

The other VLANs are the same, only the name, ID and subnet change.

## Trunk and access ports

On the switch, a port is either an access port or a trunk. An access port carries one untagged VLAN, so the connected device doesn't need to know about VLANs. A trunk carries several tagged VLANs, and the device on the other end handles the tags.

| Port | Device | Mode | VLANs |
|---|---|---|---|
| 1 | MikroTik `ether1` | Trunk | 1, 20, 30, 40, 50, 70 (native 1) |
| 2 | Small unmanaged switch | Access | 20 |
| 3 | RAP2200 access point | Trunk | 1, 20, 30 (native 20) |
| 4 | Proxmox host | Trunk | 40, 50, 70 (native 40) |
| 5, 6 | Empty, for future Proxmox nodes | Trunk | 40, 50, 70 (native 40) |
| 7, 8 | Synology NAS (bonded) | Access | 70 |

The router port has to be a trunk, because the router is the gateway for all of them. The access point is a trunk too, because it puts clients and guests on different VLANs.

The access point has two Wi-Fi networks: my internal Wi-Fi on VLAN 20 and a guest Wi-Fi on VLAN 30. The guest network can't reach my internal network.

Port 4 was an access port on VLAN 40 until 21 November. To move the cluster, I changed it to a trunk with VLAN 40 as its native VLAN (the VLAN for untagged traffic). That way the Proxmox host's own address stays untagged, and the VMs can use VLAN 50 or 70 tags. On the Proxmox side, I made the `vmbr0` bridge VLAN-aware, so it can pass VLAN tags to the VMs. The last two lines are what I added in `/etc/network/interfaces`:

```text
auto vmbr0
iface vmbr0 inet static
    address 192.168.40.10/24
    gateway 192.168.40.1
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
```

Then `ifreload -a` applies it without a reboot. The untagged traffic from the switch (VLAN 40) still reaches the host, so the host address keeps working.

After that, each Talos VM only needs a VLAN tag on its network card. A worker node has two:

```text
net0: virtio=...,bridge=vmbr0,tag=50
net1: virtio=...,bridge=vmbr0,tag=70
```

`net0` is the node network on VLAN 50, and `net1` is the storage interface to the NAS on VLAN 70.

## The problem with VLAN 40

At first I put the Talos nodes on VLAN 40 because the Proxmox host was already there, and everything worked.

The problem is that traffic inside one VLAN never goes through the router. A node and the Proxmox host on the same subnet talk to each other directly over the switch, so no firewall rule can see that traffic. If something on the cluster got hacked, it could reach the Proxmox web UI and SSH on the host that runs the whole cluster.

So I moved the nodes to VLAN 50. Now every packet from the cluster to anything else at home has to leave through the router, and the router decides what is allowed.

## The firewall: forward chain and rule order

The MikroTik has two firewall chains that matter here. The `forward` chain is for traffic passing through the router, from one VLAN to another or to the internet. The `input` chain is for traffic to the router itself. This post is about the forward chain.

Rules are checked from the top, and the first rule that matches wins. My forward chain looks like this, simplified:

1. Rules 1–4: every VLAN may reach both Pi-holes for DNS.

2. Established and related connections are accepted, and ICMP between VLANs is allowed.

3. Accept rules for each VLAN pair that should talk, for example clients to the NAS, and each VLAN to the internet.

4. Rule 27: guest (`192.168.30.0/24`) to any `192.168.0.0/16` address is dropped and logged.

5. Rules 32–46, all with a `K8S:` comment: who may reach the cluster, what the cluster may reach, and then a drop.

6. Rule 47: drop everything else, logged.

That last rule makes it default-deny. Any traffic between VLANs that I didn't write an accept rule for gets dropped.

Rule order matters more than I thought. When I quizzed myself on my own rules, I thought a DNS query from VLAN 50 matched rule 37 (`K8S: DNS -> Pi-hole`). That was wrong, because rules 1–4 at the top already allow DNS from every VLAN and match first. If I moved the VLAN 50 drop (rule 46) above rule 37, DNS would still work through rules 1–4. But the rules below 37 would stop matching, so MinIO, Uptime Kuma push, monitoring and the Homepage widgets would break.

## The VLAN 50 rules

The `K8S:` rules come in two groups.

Into VLAN 50:

- My clients and Tailscale can reach the load balancer IPs on ports 80 and 443.

- My clients and Tailscale can reach the Kubernetes and Talos APIs on 6443 and 50000.

- Uptime Kuma on the NAS can reach VLAN 50 to monitor it.

Out of VLAN 50:

- DNS to Pi-hole (UDP 53, and TCP 53 and 80 for external-dns).

- MinIO on the NAS (TCP 9000) for backups, and Uptime Kuma push (TCP 3001).

- The internet, through both ISPs.

- Monitoring: node exporter and the Proxmox API on the host (TCP 9100 and 8006).

- The Homepage dashboard widgets, and a ping to the switch.

Then rule 46, `K8S: drop to local VLANs`, drops everything else that comes in from VLAN 50. Rule 47 at the bottom would catch it anyway, but rule 46 keeps VLAN 50 locked even if the order changes later.

Here are a few of these rules from my router export, so you can see what they look like:

```routeros
/ip firewall filter
add action=accept chain=forward comment="K8S: DNS -> Pi-hole" \
    dst-address=192.168.40.20 dst-port=53 in-interface=vlan50-k8s protocol=udp
add action=accept chain=forward comment="K8S: MinIO S3" \
    dst-address=192.168.70.254 dst-port=9000 in-interface=vlan50-k8s protocol=tcp
add action=accept chain=forward comment="K8S: -> WAN1" \
    in-interface=vlan50-k8s out-interface=ether2
add action=accept chain=forward comment="K8S: monitoring -> Proxmox" \
    dst-address=192.168.40.10 dst-port=9100,8006 in-interface=vlan50-k8s protocol=tcp
add action=drop chain=forward comment="K8S: drop to local VLANs" \
    in-interface=vlan50-k8s
```

Be careful: `add` puts a new rule at the bottom of the chain, below the final drop, so it never matches. When I added these, I used `place-before=[find comment="Drop all other forward"]` so each rule landed above rule 47.

One thing I learned here: Tailscale traffic doesn't arrive from a `100.x` address. My Tailscale subnet routers (the machines that forward Tailscale traffic into my home network) use SNAT: they replace the source address with their own LAN address. So the cluster sees a container on VLAN 40, or the NAS on VLAN 70. That's why the "into VLAN 50" rules allow `192.168.40.0/24` and the NAS too, as well as my client VLAN. Without it I would lose `kubectl` and the web UIs over Tailscale.

I added all of these in MikroTik's Safe Mode. If a rule had cut my SSH session, RouterOS would have undone my changes automatically.

## How I tested it

I tested VLAN 50 twice. Before the cluster moved, I created a temporary network namespace on the Proxmox host with an address on VLAN 50. From there:

- Gateway, DNS to both Pi-holes, internet and MinIO: reachable.

- SSH to Proxmox, SSH to my PC, the NAS web UI (DSM) and SSH to the router: blocked.

After the cluster was rebuilt on VLAN 50, I ran a throwaway pod:

```bash
kubectl run fwtest --rm -it --image=busybox:1.37 --restart=Never -- sh -c '
  nslookup google.com 192.168.40.20 >/dev/null && echo "DNS ok";
  wget -q -T5 -O- https://1.1.1.1 >/dev/null 2>&1 && echo "internet ok";
  wget -q -T5 -O- http://192.168.40.10:8006 >/dev/null 2>&1 && echo "PROXMOX REACHABLE (bad)" || echo "proxmox blocked";
  wget -q -T5 -O- http://192.168.20.1 >/dev/null 2>&1 && echo "ROUTER REACHABLE (bad)" || echo "router blocked"'
```

It printed `DNS ok`, `internet ok`, `proxmox blocked` and `router blocked`.

I also tested the guest Wi-Fi with my phone. On the guest network, my dashboard and my NAS didn't load, so the guest-to-home drop rule works.

## What went wrong after the move

With a default drop at the end, anything I forgot to allow broke after the move. These are the ones I hit:

- Prometheus lost the Proxmox exporters and the router's SNMP. I added the monitoring rule and an SNMP rule on the router's input chain.

- Most Homepage widgets timed out, and the switch showed a red dot because ping was blocked. I added an address list for the widget targets and the ping rule.

- Every request from the NAS to Traefik (my Kubernetes ingress) took about 6.4 seconds. The worker nodes also have a second network interface on VLAN 70, the storage VLAN, so their replies to the NAS went straight over VLAN 70 and skipped the router. The router only saw one direction of each connection, so its connection tracking marked the packets as invalid and dropped them. I fixed it with a `notrack` rule in the router's raw table for the load balancer IPs, which skips connection tracking for that traffic, and requests went down to 12–24 ms.

## A gap I found while writing this post

The monitoring rule on the router lets VLAN 50 reach the Proxmox host on port 8006 (the Proxmox API, for the Proxmox exporter) and 9100 (node exporter, for Prometheus). That rule went in after the pod test above, so the "proxmox blocked" result was no longer true for 8006.

I already had a Cilium network policy (Cilium is my Kubernetes network plugin) that blocks normal app pods from the Proxmox VLAN. But it skipped whole namespaces, like `monitoring` and `homepage`. Grafana runs in `monitoring`, so when I checked, a Grafana pod could still reach 8006.

I fixed it with a second Cilium policy that applies to every namespace. Now only three pods may reach the Proxmox host: the Proxmox exporter and Homepage on 8006, and Prometheus on 9100. This is the main part of it:

```yaml
apiVersion: cilium.io/v2
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: deny-proxmox-api-except-allowed
spec:
  enableDefaultDeny: { egress: false, ingress: false }
  endpointSelector:
    matchExpressions:
      - { key: io.kubernetes.pod.namespace, operator: NotIn, values: [monitoring, homepage] }
  egressDeny:
    - toCIDR: [192.168.40.10/32]
specs:
  - description: monitoring pods other than pve-exporter and Prometheus
    enableDefaultDeny: { egress: false, ingress: false }
    endpointSelector:
      matchExpressions:
        - { key: io.kubernetes.pod.namespace, operator: In, values: [monitoring] }
        - { key: app, operator: NotIn, values: [pve-exporter] }
        - { key: app.kubernetes.io/name, operator: NotIn, values: [prometheus] }
    egressDeny:
      - toCIDR: [192.168.40.10/32]
  # plus the same block for the homepage namespace, allowing only Homepage
```

In this policy, `egressDeny` (a rule that blocks outgoing traffic) wins over any allow rule. It only blocks this one address, so pods can still reach other VLAN 40 hosts like Pi-hole. I also set `enableDefaultDeny: false`, so Cilium doesn't block all other outgoing traffic from the selected pods (default-deny), which broke things for me once before.

I tested it after the change:

- Grafana pod: 8006 and 9100 time out, and DNS still works.

- A throwaway pod in another namespace: 8006 blocked, and internet still works.

- The exporter and Homepage pods: 8006 connects.

- Prometheus: the Proxmox targets are still up.

- The Proxmox widget on my Homepage dashboard still shows data.

I also checked that both Proxmox API tokens are read-only.

I left the router rule as it is. The router limits which ports VLAN 50 can reach on the Proxmox host, and Cilium limits which pods can use them.

## What I learned

- Two devices on the same VLAN talk directly over the switch, and the router firewall never sees it. That's why the cluster shouldn't share a VLAN with the Proxmox host.

- End the forward chain with a drop rule and add accept rules only for what you need. I forgot a few at first, and I found out when those services stopped working.

- Rule order decides what matches. Check which rule actually catches a packet before you move rules around.

- After the apps come up, also test that blocked traffic is really blocked, for example with a throwaway pod. And test again after every new allow rule.

The router's own input chain, which stops VLAN 30 and VLAN 50 from logging in to the router, is a separate post.
