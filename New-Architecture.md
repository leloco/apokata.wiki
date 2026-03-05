## Let's talk about the current state 

### Old Architecture (Overview)

Currently (February 26) my Homelab (apokata) consists of two separate networks in two separate locations. One of the networks consists only of a Proxmox Backup Server. The main network on the other hand is structured in the following way:

<img width="1074" height="685" alt="image" src="https://github.com/user-attachments/assets/a200b46d-d9c7-459a-8305-76a6ac38d824" />

### Old Architecture (Problems)

1. The main problem is the lack of support for VLAN tagging with my current router (FRITZ!Box). One of my LXCs is a self-hosted runner to manage my whole infrastrucutre with automatic deployment and configuration with OpenTofu and Ansible. The restricted access inside this network is configured on every managable host with complex firewall rules to add security and isolation only at layer 3.

2. It worth to mention that the self-hosted runner is a LXC and inside runs a docker daemon to run each runner instance in isolation. This kind of runner architecture with docker doens't play well with UFW.

3. Further my WiFi isn't split into multiple logical areas. I use Shelly webservers and other IoT Devices that have directly access to the whole network. 

4. I'm planning to run a N-node K3S cluster that would greatly benefit from VLAN tagging.


Due to this reasons a central but dedicated firewall is needed. With this need of managing the infrastructure more professionaly, new hardware is neccessary.

## New Architecture 

<img width="888" height="740" alt="image" src="https://github.com/user-attachments/assets/8ee38f67-e028-46c6-9a1e-3181531e9527" />

This diagram is WIP. 

### Managed Switches 

For supporting VLAN tagging I'm planning to replace three desktop switches with managed switches.

### The usage of the FRITZ!Box

The FRITZ!Box will only function as modem and will handle VOIP communication. **No WiFi.**

### The firewall (OPNSense)

DHCP, VLANs and firewall rules.

OPNSense will be installed on specific hardware. There are preconfigured servers with PFSense like netgate etc. But from a cost perspective there are better solutions. I deciced to buy a Fujitsu Futro S940 thin Client which is extensible with another NIC ([Intel i226-V 2.5G. The PC has a really low power usage (Idle 4-6 Watt, Peak 15-20 Watt).
This physical Dual-LAN setup enables better security, full bandwith and simplier troubleshooting.

### WiFi with Unifi AP

A Unifi AP AC Lite that supports VLAN tagging will send different SSID's out to separate the WiFi in isolated sections.


## Roadmap (Overview)

### Phase 0

- [ ] Hardware configuration: Add dual LAN PCIe card on the Fujitsu device (from now on `brainstorm`)
- [ ] Software configuration: Install OPNSense on `brainstorm` (WAN=PCIe, LAN=Onboard with 10.0.20.1/24, DHCP activated)
- [ ] Initial connection: Connect LAN 1 from FRITZ!Box with WAN Port from `brainstorm`, Connect LAN PORT from `brainstorm` with `ironhide`
- [ ] OPNSense settings: Disable `Block private network` and `block bogon networks` in `Interfaces -> WAN`

#### Checks 

- [ ] `https://10.0.20.1` (OPNSense) works from `ironhide`
- [ ] `https://192.168.13.1` (FRITZ!Box) works from `ironhide`
- [ ] `google.com` (Internet) works from `ironhide`
- [ ] Set `brainstorm` as Exposed Host on FRITZ!Box (for IPv4 and IPv6)

### Phase 1 (VLANs)

- [ ] Create VLAN with Tag 10, Parent: LAN-Port, Description: 'PRIVATE' `Interfaces -> Other Types -> VLAN`
- [ ] Allocate interface under `Interfaces -> Assignments` 
- [ ] Configuration: Description, Privat; IPv4 Type: `Static IPv4` with Address `10.0.10.1/24`
- [ ] `Firewall -> Rules -> PRIVATE`; Action: Pass, Protocol: any, Source: PRIVATE net, Destination any
- [ ] `Services -> DHCPv4 -> PRIVATE`: Enable DHCP Range from `10.0.10.100 - 10.0.10.199`
- [ ] Configure DNS Server to `192.168.13.249` (temporarely)

Repeat for VLAN with Tag 20 (10.0.20.1/24), 21, 22, 30, ...

### Phase 2 (Switches)

- [ ] Activate STP (Spanning Tree Protocol)
- [ ] Configure each switch 'offline' with `ironhide`: Create new username+password; Create VLANs set tagged/untagged ports and configure PVID for untagged ports.
- [ ] Change Management IP to `10.0.20.200`, `10.0.20.201`, `10.0.20.202` with default gateway `10.0.20.1` (VLAN20)
- [ ] Create VLANs in switch menu und define trunk or access for each port (VLAN1 -> VLAN20)
- [ ] Connect LAN port from `brainstorm` with main switch

#### Checks 

- [ ] `ironhide` on defined port with PVID 10 is online (Internet works)

- [ ] Connect the rest of the switches 

### Phase 3 (IaC)

- [ ] `System -> Configuration -> Backups` 
- [ ] Create API-Key in OPNSense `System -> Access -> Users` for OpenTofu
- [ ] Manually rewrite the VLAN20 definition (use Aliases for hosts)

- [ ] Change `shadow` IPv4 and IPv6 directly on host
- [ ] Unplug `shadow` from FRITZ!Box and connect it to the dedicated port on `brainstorm` for PVID20 and untagged
- [ ] Define static IP in OPNSense for `shadow`

