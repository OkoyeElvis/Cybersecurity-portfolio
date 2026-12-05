# Network Segmentation Incident (Cisco Packet Tracer)

Scenario: Administration users could reach Student Lab systems despite a design requiring separation, and users reported intermittent access to an internal server.

## What I did
- Built a topology with 2 user LANs, a router, a switch and a server
- Created an IP addressing and subnetting plan (network, host range, gateway, broadcast)
- Configured VLANs and inter-VLAN routing
- Applied access-control rules so only required traffic passes between Administration, Student Lab and Server networks, with a business reason for each flow
- Tested before and after the controls using ping and Simulation mode
- Diagnosed the intermittent server access from [addressing / gateway / VLAN / routing / ACL] evidence

## Tools
Cisco Packet Tracer

Report with diagrams and screenshots: [network-segmentation-incident-eport.pdf](network-segmentation-incident-report.pdf)
Packet Tracer file: [network-segmentation.pkt](network-segmentation.pkt)
