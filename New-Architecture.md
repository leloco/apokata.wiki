## Let's talk about the current state 

### Old Architecture (Overview)

Currently (February 26) my Homelab (apokata) consists of two separate networks in Germany. One of the networks contains only a Proxmox Backup Server. The main network is structured in the following way:

<img width="1074" height="685" alt="image" src="https://github.com/user-attachments/assets/a200b46d-d9c7-459a-8305-76a6ac38d824" />

### Old Architecture (Problems)

The main problem is the lack of support for VLAN tagging with my current router (FRITZ!Box). One of my LXCs is a self-hosted runner to manage my whole infrastrucutre with automatic deployment and configuration with OpenTofu and Ansible. The restricted access inside this network is configured on every managable host with complex firewall rules to add security and isolation only at layer 3.

Further my WiFi isn't split into multiple logical areas. I use Shelly webservers and other IoT Devices that have directly access to the whole network. 