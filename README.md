# Hierarchical-VLAN-Switching-Network-Cisco-Packet-Tracer
Cisco Packet Tracer lab featuring 13 switches, 3 VLANs, hierarchical network design, 802.1Q trunking, VLAN segmentation and switching configuration.




# VLAN Segmentation and Hierarchical Switching Network Using Cisco Packet Tracer

## Project Overview

This project demonstrates the design of a hierarchical switched network using Cisco Packet Tracer.

The topology consists of 13 interconnected switches, including a central switch, four distribution switches, and eight access switches.

The network is organized into three VLANs to provide logical separation between different groups of end devices.

The project focuses on Ethernet switching, VLAN segmentation, trunk connections, and hierarchical network design.

## Project Objectives

- Design a hierarchical switching topology.
- Create and manage multiple VLANs.
- Assign end devices to the appropriate VLANs.
- Configure access and trunk ports.
- Understand IEEE 802.1Q VLAN tagging.
- Explore VLAN connectivity across multiple switches.
- Understand the role of VTP in centralized VLAN management.
- Verify VLAN membership and trunk configurations.
- Practice switching troubleshooting in Cisco Packet Tracer.

## Network Topology

![Hierarchical VLAN Network](network-topology.png)

The topology follows a hierarchical design with three functional layers:

**Core Layer**

One central switch connects the distribution layer switches.

**Distribution Layer**

Four multilayer switches aggregate connections from the access switches.

**Access Layer**

Eight access switches provide connectivity to PCs, laptops, and servers.

Although multilayer switches are used, Layer 3 routing is not assumed to be configured unless verified separately.

### Network Components

| Device Type | Quantity |
|---|---:|
| Core Switch | 1 |
| Distribution Switches | 4 |
| Access Switches | 8 |
| PCs | 8 |
| Laptops | 6 |
| Servers | 2 |
| Total Network Devices | 29 |

## VLAN Design

Three VLANs are represented in this network:

| VLAN ID | Network | Purpose |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | PC network |
| VLAN 20 | 192.168.20.0/24 | Laptop and PC network |
| VLAN 30 | 192.168.30.0/24 | Server network |

VLANs logically separate devices into different broadcast domains, even when those devices are connected through the same physical switching infrastructure.

## IP Addressing

### VLAN 10

| Device | IP Address |
|---|---|
| PC0 | 192.168.10.10 |
| PC1 | 192.168.10.11 |
| PC2 | 192.168.10.12 |
| PC3 | 192.168.10.13 |
| PC4 | 192.168.10.14 |
| PC5 | 192.168.10.15 |
| PC6 | 192.168.10.16 |

### VLAN 20

| Device | IP Address |
|---|---|
| Laptop0 | 192.168.20.10 |
| Laptop1 | 192.168.20.11 |
| Laptop2 | 192.168.20.12 |
| Laptop3 | 192.168.20.13 |
| Laptop4 | 192.168.20.14 |
| Laptop5 | 192.168.20.15 |
| PC7 | 192.168.20.17 |

### VLAN 30

| Device | IP Address |
|---|---|
| Server0 | 192.168.30.10 |
| Server2 | 192.168.30.11 |

All networks use a `/24` subnet mask (`255.255.255.0`).

## VLAN Configuration

Example Cisco IOS configuration for creating the VLANs:

```cisco
enable
configure terminal

vlan 10
name USERS
exit

vlan 20
name LAPTOPS
exit

vlan 30
name SERVERS
exit

end
```

VLAN names are illustrative and can be adapted to the network requirements.

### Access Port Configuration

Access ports connect end devices to their assigned VLAN.

Example for VLAN 10:

```cisco
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
no shutdown
end
```

Example for VLAN 20:

```cisco
configure terminal
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
no shutdown
end
```

Actual interface numbers depend on the switch and cable connections.

## Trunk Configuration

Trunk links carry traffic from multiple VLANs between switches.

The topology includes trunk connections between the central, distribution, and access switches.

IEEE 802.1Q uses VLAN tags to identify the VLAN associated with traffic carried across a trunk.

### Example Trunk Configuration

```cisco
enable
configure terminal

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
no shutdown

end
```

This configuration permits VLANs 10, 20, and 30 on the trunk, assuming the connected switch ports support and are configured for trunking.

### Verification

```cisco
show interfaces trunk
```

This command displays operational trunk interfaces and the VLANs allowed across them.

## VLAN Trunking Protocol (VTP)

VTP is a Cisco protocol used to distribute VLAN database information between compatible switches within the same VTP domain.

Three commonly studied operating modes are:

| Mode | Function |
|---|---|
| Server | Creates and advertises VLAN database changes |
| Client | Receives VLAN database updates |
| Transparent | Manages its local VLAN database independently |

### Example VTP Server Configuration

```cisco
configure terminal
vtp domain CAMPUS-LAB
vtp mode server
vtp version 2
end
```

### Example VTP Client Configuration

```cisco
configure terminal
vtp domain CAMPUS-LAB
vtp mode client
vtp version 2
end
```

### VTP Verification

```cisco
show vtp status
show vlan brief
```

**Important:** VTP configuration is provided as an optional lab exercise. The topology screenshot alone does not confirm that VTP has been enabled or that VLAN synchronization has been tested.

VTP should be configured carefully because unwanted VLAN database updates can affect other switches within the domain.

## Understanding VLAN Segmentation

Devices within the same VLAN and IP subnet can normally communicate at Layer 2 when VLAN membership and trunk forwarding are configured correctly.

For example:

```text
PC0 (192.168.10.10)
        |
     VLAN 10
        |
   Trunk Links
        |
     VLAN 10
        |
PC6 (192.168.10.16)
```

Devices in different VLANs require Layer 3 routing to communicate.

For example:

```text
VLAN 10 (192.168.10.0/24)
           |
    Layer 3 Routing
           |
VLAN 20 (192.168.20.0/24)
```

Inter-VLAN routing can be implemented using a Layer 3 switch with Switch Virtual Interfaces (SVIs) and IP routing enabled.

Inter-VLAN routing is a possible extension of this lab and should not be considered implemented solely from the diagram.

## Network Verification

The following commands can be used to validate the configuration.

### Display VLAN Information

```cisco
show vlan brief
```

Displays VLANs and associated access ports.

### Display Trunk Interfaces

```cisco
show interfaces trunk
```

Displays operational trunk information.

### Check VTP Configuration

```cisco
show vtp status
```

Displays the VTP domain, operating mode, version, and configuration revision information where supported.

### Check Interface Status

```cisco
show interfaces status
```

Displays switchport information where supported by the device IOS.

### Check MAC Address Learning

```cisco
show mac address-table
```

Displays learned MAC addresses and their associated VLANs and ports.

## Connectivity Testing

### Test 1: VLAN 10 Connectivity

From PC0:

```text
ping 192.168.10.16
```

This tests connectivity between two hosts assigned to VLAN 10.

### Test 2: VLAN 20 Connectivity

From Laptop0:

```text
ping 192.168.20.15
```

This tests connectivity between hosts assigned to VLAN 20.

### Test 3: VLAN 30 Connectivity

From Server0:

```text
ping 192.168.30.11
```

This tests connectivity between servers assigned to VLAN 30.

### Test 4: Inter-VLAN Connectivity

If Layer 3 routing has been configured, test communication between VLAN 10 and VLAN 20:

```text
ping 192.168.20.10
```

This test will require a suitable gateway and routing configuration.

The results of these tests should be recorded after executing them in Packet Tracer.

## Troubleshooting

### Problem 1: Devices in the Same VLAN Cannot Communicate

Possible causes:

- Incorrect VLAN assignment.
- Incorrect IP address or subnet mask.
- Trunk not carrying the required VLAN.
- Incorrect switchport configuration.
- Interface shutdown.
- Spanning Tree blocking a link.

Verification commands:

```cisco
show vlan brief
show interfaces trunk
show interfaces status
```

### Problem 2: VLAN Not Available on Another Switch

Check whether the VLAN has been created locally or synchronized through VTP.

```cisco
show vlan brief
show vtp status
```

### Problem 3: Trunk Connection Not Working

Check the trunk interface and the allowed VLAN list.

```cisco
show interfaces trunk
show running-config
```

### Problem 4: Devices in Different VLANs Cannot Communicate

Different VLANs represent separate Layer 2 broadcast domains.

Communication requires inter-VLAN routing through a router or Layer 3 switch.

Check VLAN gateways, routing configuration, and device default gateways.

## Key Learning Outcomes

This lab provides hands-on practice with:

- Hierarchical network topology design
- VLAN segmentation
- Access port configuration
- IEEE 802.1Q trunking
- VLAN propagation concepts
- VTP operating modes
- IP addressing across multiple VLANs
- MAC address learning
- Switching verification and troubleshooting

It also provides a foundation for more advanced topics such as Inter-VLAN Routing, Spanning Tree Protocol (STP), EtherChannel, network redundancy, and campus network design.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- Ethernet Switching
- VLANs
- IEEE 802.1Q Trunking
- VTP Concepts
- IPv4 Addressing
- Hierarchical Network Design
- ICMP Ping
- MAC Address Tables

## Repository Structure

Suggested structure:

```text
Hierarchical-VLAN-Switching-Lab/
|
|-- README.md
|-- VLAN-Switching-Lab.pkt
|-- network-topology.png
```

## Conclusion

This project demonstrates a hierarchical switching network designed with multiple VLANs and trunk connections across 13 Cisco switches.

The topology illustrates how network devices can be logically segmented while sharing a common switching infrastructure.

The project supports practical learning of VLAN assignment, trunking, switching architecture, and connectivity troubleshooting.

Additional verification of VTP operation and Inter-VLAN Routing can extend the lab into a more comprehensive enterprise campus networking exercise.

---

**Project Type:** Networking Lab  
**Platform:** Cisco Packet Tracer  
**Focus:** VLANs, Switching, Trunking, Hierarchical Network Design  
**Level:** CCNA / Networking Fundamentals
