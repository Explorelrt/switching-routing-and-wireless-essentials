# Configure single-office LAN with inter-VLAN routing

## Project Overview
This project demontrates the set up of office network with Router-on-a-Stick topology and configuring inter-VLAN routing and basic services. The design is built in Cisco Packet Tracer with 2911 router, 2960 switch, servers and end devices placed in different VLANs. 

## Objectives
- Configuring switch ports and trunk link.
- Configuring inter-VLAN routing and DHCP on a router.
- Verifying connectivity.

## Tools and Technologies
- Cisco Packet Tracer
- Networking Devices
- Network Media
- DHCP


## Network Topology
<img alt="01-topology" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/01-topology.png" />

## VLAN ID
| Department | VLAN ID | Subnet |
|------------|---------|--------|
| HR | 10 | 192.168.10.0/24 |
| Sales | 20 | 192.168.20.0/24 |
| Server | 30 | 192.168.30.0/24 |

## IP Addressing
| Device | Port/sub-int | IP Address | Subnet Mask |
|--------|--------------|------------|-------------|
| Office Edge | g0/1.10 | 192.168.10.1 | 255.255.255.0 |
| Office Edge | g0/1.20 | 192.168.20.1 | 255.255.255.0 |
| Office-Edge | g0/1.30 | 192.168.30.1 | 255.255.255.0 |
| HR-PC-1 | f0 | 192.168.10.11 | 255.255.255.0 |
| HR-PC-2 | f0 | 192.168.10.12 | 255.255.255.0 | 
| Sales-PC-1 | f0 | 192.168.20.11 | 255.255.255.0 |
| Sales-PC-2 | f0 | 192.168.20.12 | 255.255.255.0 |



## Configure Switch Ports and Trunk
- Open the 2960 switch CLI tab and create the VLANs.
<img alt="02-VLAN-Configuration" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/02-VLAN-configuration.png" />

- Assign access ports.
<img alt="03-switchport-access" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/03-switchport-access.png" />

- Configure trunk link.
<img alt="04-switchport-trunk" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/04-switchport-trunk.png" />

## Configure Inter-VLAN Routing and DHCP on Router
- Open the 2911 router CLI tab to create 802.1Q subinterfaces on GigabitEthernet0/1.
<img alt="05-inter-VLAN-routing" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/05-inter-VLAN-routing.png" />

- Serve IP address via DHCP.
<img alt="06-DHCP-assignment" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/06-DHCP-assignment.png" />

- Configure IP on a server via Desktop tab. 
<img alt="07-DNS-server" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/07-DNS-server.png" />

## Assign PCs and Verify Connectivity
- Request DHCP on PCs: On each PC, open Desktop > IP Configuration and select DHCP. Confirm each gets an IP in its matching VLAN subnet (192.168.10.x for HR, 192.168.20.x for Sales) with a .1 default gateway.
<img alt="08-HR-PC-1" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/08-HR-PC-1.png" />

<img alt="09-Sales-PC-1" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/09-Sales-PC-1.png" />

- On the switch: run show vlan brief and show interfaces trunk to confirm ports are in the right VLANs and Gi0/1 is trunking.
<img alt="10-switch-state" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/10-switch-state.png" />

- On the router: run show ip interface brief and show ip route to confirm all subinterfaces are up/up and connected routes are present.
<img alt="11-router-state" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/11-router-state.png" />

- Test routing: Open Desktop > Command Prompt on an HR PC and run ping 192.168.20.11 (Sales PC) and ping 192.168.30.10 (Server).
<img alt="12-ping-routes" src="https://raw.githubusercontent.com/Explorelrt/switching-routing-and-wireless-essentials/main/configure-single-office-LAN-inter-VLAN-routing/screenshots/12-ping-routes.png" />

