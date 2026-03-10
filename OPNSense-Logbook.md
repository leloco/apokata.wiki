The following steps are changes that were made on the OPNSense instance via ClickOps. It is essential to document them for migrating to a IaC setup for OPNSense:

1. Changed Hostname to brainstorm and Domain to x3dh.de
2. Deactivated blocking of private networks on WAN
3. Changed LAN IP to 10.0.20.1
4. Activated Kea DHCPv4 with subnets 10.0.10.0/24, ... 10.0.40.0/24 
5. Changed gateway and DNS for every subnet 
6. Deactivated Dnsmasq & DHCP
7. Changed global DNS to x and deactivated overriden option 
8. Created VLANs and assigned them to interfaces 
9. Created KEA DHCP pool for every interface 
10. Created PASS Rule for every interface to talk to anyone (inlcuding VLANs)
11. Unbound: Added Private Domains `x3dh.de` in unbound advanced to deactivate DNS Rebind for them
12. Unbound: Checked Register DHCP Static Mappings
13. Dual Stack Implementation for every interface: https://github.com/leloco/apokata/wiki/The-Dual%E2%80%90Stack