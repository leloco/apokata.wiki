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

<img width="754" height="658" alt="image" src="https://github.com/user-attachments/assets/428fce2d-fdd5-40cf-86cf-393779e22610" />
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

- [x] Hardware configuration: Add dual LAN PCIe card on the Fujitsu device (from now on `brainstorm`)
- [x] Software configuration: Install OPNSense on `brainstorm` (WAN=PCIe, LAN=Onboard with 10.0.20.1/24, DHCP activated)
- [x] Initial connection: Connect LAN 1 from FRITZ!Box with WAN Port from `brainstorm`, Connect LAN PORT from `brainstorm` with `ironhide`
- [x] OPNSense settings: Disable `Block private network` and `block bogon networks` in `Interfaces -> WAN`

#### Checks 

- [x] `https://10.0.20.1` (OPNSense) works from `ironhide`
- [x] `https://192.168.13.1` (FRITZ!Box) works from `ironhide`
- [x] `google.com` (Internet) works from `ironhide`
- [x] Set `brainstorm` as Exposed Host on FRITZ!Box (for IPv4 and IPv6)

### Phase 1 (VLANs)

- [x] Create VLAN with Tag 10, Parent: LAN-Port, Description: 'Trusted' `Interfaces -> Other Types -> VLAN`
- [x] Allocate interface under `Interfaces -> Assignments` 
- [x] Configuration: Description, Privat; IPv4 Type: `Static IPv4` with Address `10.0.10.1/24`
- [x] `Firewall -> Rules -> Trusted`; Action: Pass, Protocol: any, Source: Trusted net, Destination any
- [x] `Services -> DHCPv4 -> Trusted`: Enable DHCP Range from `10.0.10.100 - 10.0.10.199`
- [x] Configure DNS Server to `192.168.13.249` (temporarely)

Repeat for VLAN with Tag 20 (10.0.20.1/24), 21, 22, 30, 40...

### Phase 2 (Switches)

- [x] Configure each switch 'offline' with `ironhide`: Create new username+password; Create VLANs set tagged/untagged ports and configure PVID for untagged ports.
- [x] Change Management IP to `10.0.20.200`, `10.0.20.201`, `10.0.20.202` with default gateway `10.0.20.1` (VLAN20)
- [x] Create VLANs in switch menu and define trunk or access for each port
- [X] Connect LAN port from `brainstorm` with main switch

#### Checks 

- [x] `ironhide` on defined port with PVID 10 is online (Internet works)
- [x] Management Interfaces are accessible from `ironhide` due to OPNSense rules

### Phase 3 (Manual Configuration)
- [x] Migrate ninja to new architecture
- [x] Migrate shadow to new architecture


### Phase 4 (IaC and CaC)

- [ ] New migration branch: Migrate VMs / LXCs, update inventory.ini, Reconfigure shadow with playbooks, new virtualIP
- [ ] Update all DNS servers on OPNSense back to new virtual IP

- [ ] `System -> Configuration -> Backups` 
- [ ] Validate OPNSense Log-Book entries (manual configuration steps that need to be automated)
- [ ] Create API-Key in OPNSense `System -> Access -> Users` for OpenTofu
- [ ] Manually rewrite the VLAN20 definition (use Aliases for hosts)

- [ ] Change `shadow` IPv4 and IPv6 directly on host
- [ ] Unplug `shadow` from FRITZ!Box and connect it to the dedicated port on `brainstorm` for PVID20 and untagged
- [ ] Define static IP in OPNSense for `shadow`

