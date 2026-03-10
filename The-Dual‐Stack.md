# The Dual-Stack



Every host in my homelab uses the Dual-Stack. 


## IPv4

- Every host (bare-metal, docker container, lxc, vm, smartphone etc.) has an IPv4 from the specific VLAN.
- Access to the internet (if configured) is possible over classical NAT Masquerading 

## IPv6

- Every host has a fixed ULA IPv6 
- Every host has a GUA IPv6 configured via NPTv6

## Implementation with OPNSense

For every interface (except WAN) the following steps need to be configured:

1. `Set IPv6 Configuration Type` to `Static IPv6` and set the IP (e.g. fd00:20::1/64 for VLAN20)
2. Configure NPTv6 (`Firewall -> NAT -> NPTv6`. Add new rule with Interface WAN, `Internal IPv6 Prefix` e.g. to ` fd00:20::1/64`, `Destination IPv5 Prefix` to `None` (uses GUA-Prefix from WAN automatically), Description: `Internet access for VLAN20 via NPTv6`
3. `Services -> Router Advertisement -> [Interface]` Mode: `Assisted`, DNS Settings: ULA IPv6 OPNSense or ULA IPv6 Virtual IP DNS
4. `Firewall -> Rules -> [Interface]` Action Pass, Ipv6, Source, [Interface] net, Destination: any (or more restricted)