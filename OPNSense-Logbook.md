The following steps are changes that were made on the OPNSense instance via ClickOps. It is essential to document them for migrating to a IaC setup for OPNSense:

- Changed Hostname to brainstorm and Domain to `internal`
- Deactivated blocking of private networks on WAN
- Changed LAN IP to 10.0.20.1
- Activated Kea DHCPv4 with subnets 10.0.10.0/24, ... 10.0.40.0/24 
- Changed gateway and DNS for every subnet 
- Deactivated Dnsmasq & DHCP
- Deactivated overriden option for global DNS
- Created VLANs and assigned them to interfaces 
- Created KEA DHCP pool for every interface 
- Created PASS Rule for every interface to talk to anyone (inlcuding VLANs)
- Unbound: Added Private Domains `x3dh.de` in unbound advanced to deactivate DNS Rebind for them
- Unbound: Checked Register DHCP Static Mappings
- Unbound: Overrides for *.x3dh.de for IPv4 and IPv6 of proxy1
- Dual Stack Implementation for every interface: https://github.com/leloco/apokata/wiki/The-Dual%E2%80%90Stack