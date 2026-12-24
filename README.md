# Josh's Homelab
This repository serves to document and display my experience of building and maintaining my homelab. There are two main objectives for this project, and they are:

1) **Establish a homelab that will enable me to learn RF networks, experiment bridging RF and TCP/IP networks, and deepen my current understanding of TCP/IP networking.**
2) **Make this lab as compact as possible.** It must be capable of fitting in a 6RU Rugged Network Rack. External power and antennas will be excluded from the rack (though this may be subject to change later in the future).


With these objectives in mind, I'm excited to document and share my struggles and successes as I pursue them! As another thing to note, this will be an ongoing project. So expect frequent updates and changes to this repository.

## Overview
The overall network will handle TCP/IP and RF network traffic. There will be three internal networks: Home, RF, and Servers. To mitigate against a network breach and strengthen network security, all three networks will be assigned to their own VLAN and subnet. The firewall will handle routing between the networks, control network access, block malicious domains and IPs, and provide VPN access.
<br></br>

### Network Topology
![Network Topology](Diagrams/Homelab_Network_Topology.png)

## References 
