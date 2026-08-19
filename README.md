## Corporate Enterprise Network Topology
A comprehensive, scalable corporate network architecture designed and simulated in Cisco Packet Tracer. This project demonstrates hierarchical network design principles, redundant core routing, and departmental segmentation across six distinct functional business units.
## Topology Overview
The network follows a multi-tier tree and mesh hierarchy to provide structured data paths and high availability at the core layer.
+-------------------+
| Router0 (Core) |
+---------+---------+
/ 
[Serial/WAN] / \ [Serial/WAN]
/ 
+------------+-------+------------+
| Router1 (Dist.) | Router2 (Dist.)|
+-----+------+-------+------+-----+---+
| | | |
+--------+ +----+ +----+ +--------+
| | | |
+-------v-------+ +----v----v-----+ +------v------+
| Multi-Switch0 | | Multi-Switch1 | | Multi-Switch|
| (Left Dist) | | (Mid Dist) | | (Right Dist)|
+---+-------+---+ +---+-------+---+ +---+-------+-+
| | | | | |
+---v-+ +-v---+ +---v-+ +-v---+ +---v-+ +-v---+
| IT | |Admin| |Fin. | | HR | | Ops | |Mgmt |
+-----+ +-----+ +-----+ +-----+ +-----+ +-----+
## Key Components

* Core Layer: Three interconnected Cisco Routers (Router0, Router1, and Router2) configured with redundant WAN Serial links to eliminate single points of failure.
* Distribution Layer: Multi-layer switches and distribution-level routers handling traffic routing between subnets and the core network.
* Access Layer (Departmental Clusters): Six color-coded subnets isolate departmental traffic to optimize performance and apply localized security policies.

## Departmental Segmentation
The corporate infrastructure is divided into six logical domains, each equipped with dedicated end-user workstations (PCs and Laptops) and networked peripherals:

* IT (Blue): Dedicated Switch, 2x PCs, 1x Laptop, 1x Server/Printer
* Admin (Yellow): Dedicated Switch, 2x PCs, 1x Laptop, 1x Printer
* Finance (Magenta): Dedicated Switch, 2x PCs, 1x Printer
* HR (Light Blue): Dedicated Switch, 2x PCs, 1x Laptop
* Operations (Green): Dedicated Switch, 2x PCs, 1x Printer
* Management (Orange): Dedicated Switch, 2x PCs

## Technical Features Implemented

* Hierarchical Design: Implements clean Access, Distribution, and Core layer isolation.
* Redundant Routing Paths: Core routers are interconnected via full-mesh serial configurations to ensure continuous uptime during link degradation.
* VLAN Segmentation: Broadcast domains are localized to individual departments to minimize network noise and secure sensitive data.
* End-Device Integration: Seamless mixed-media support for desktop computers, mobile laptops, and local enterprise network printers.

## How to Run the Simulation## Prerequisites

* Cisco Packet Tracer (v8.0 or higher recommended)

## Deployment Steps

   1. Clone the Repository:
   git clone github.com
   2. Open the Project:
   * Launch Cisco Packet Tracer.
      * Navigate to File > Open and select the .pkt file included in this repository.
   3. Verify Routing Stability:
   * Wait for all link lights to transition from amber to green (STP convergence).
      * Open any end-device (e.g., a PC in the IT department).
      * Go to the Desktop tab, open the Command Prompt, and test connectivity across departments using the ping command.
   
## Future Enhancements

* Implement OSPF or EIGRP dynamic routing protocols across the core mesh infrastructure.
* Deploy Access Control Lists (ACLs) to control inter-departmental resource accessibility (e.g., restricting Finance access).
* Configure Inter-VLAN routing on the multi-layer switches using Router-on-a-Stick or Switched Virtual Interfaces (SVIs).
* Introduce a centralized DHCP server to dynamically assign IP addresses across all subnets.


