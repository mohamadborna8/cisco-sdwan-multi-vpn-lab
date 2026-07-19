# Cisco SD-WAN Multi-VPN Enterprise Lab

## Overview

This project demonstrates a Cisco SD-WAN (Viptela) enterprise lab environment designed to simulate a real-world WAN architecture.

The lab includes:

* One Data Center site
* Three Branch sites
* Cisco SD-WAN controllers
* Docker-based Root Certificate Authority

The main goal of this project is to implement multiple SD-WAN VPN segmentation models using centralized policies and different communication designs.

---

# Lab Topology

The SD-WAN topology is deployed on **EVE-NG** and consists of:

* vManage
* vSmart
* vBond
* Data Center Edge Router
* Branch1 Edge Router
* Branch2 Edge Router
* Branch3 Edge Router

## Topology Diagram

![SD-WAN Topology](topology/sdwan-topology.png)

---

# High-Level Architecture

The topology contains four sites:

* Data Center (Hub)
* Branch 1
* Branch 2
* Branch 3

```text
                    Data Center
                       (HUB)
                         |
        --------------------------------
        |              |               |
      Branch1       Branch2        Branch3
```

---

# SD-WAN Components

## vManage

Management Plane:

* Device management
* Configuration deployment
* Monitoring
* Template management

## vSmart

Control Plane:

* OMP route exchange
* Control policy enforcement
* VPN route distribution

## vBond

Orchestration Plane:

* Initial device authentication
* NAT traversal
* Controller discovery

---

# Certificate Infrastructure

A dedicated Docker-based Root Certificate Authority is deployed for SD-WAN device authentication.

Certificate workflow:

```text
                 Root CA
            (Docker Container)
                    |
        -------------------------
        |           |           |
     vManage      vSmart      vBond
                    |
                  vEdge
```

Implemented:

* Root CA deployment
* CSR generation
* Certificate signing
* Device certificate installation

---

# Lab Environment

## Virtualization Platform

* EVE-NG
* KVM/QEMU Hypervisor

## SD-WAN Components

### Controllers

* vManage
* vSmart
* vBond

### Edge Devices

* Data Center Edge Router
* Branch1 Edge Router
* Branch2 Edge Router
* Branch3 Edge Router

### Certificate Server

* Docker-based Root CA Server

---

# Site LAN Segmentation

Each site contains three separated LAN segments.

The Data Center and all Branch sites have dedicated LAN networks mapped to each SD-WAN VPN.

```text
                    Site

                      |
        --------------------------------
        |              |               |
     LAN VPN10      LAN VPN20      LAN VPN30
```

## VPN Mapping

| VPN    | LAN Segment | Purpose                   |
| ------ | ----------- | ------------------------- |
| VPN 10 | LAN 10      | Data Center Access        |
| VPN 20 | LAN 20      | Hub Transit Communication |
| VPN 30 | LAN 30      | Full Mesh Communication   |

Example:

```text
Data Center:

LAN10  ---> VPN10
LAN20  ---> VPN20
LAN30  ---> VPN30


Branch1:

LAN10  ---> VPN10
LAN20  ---> VPN20
LAN30  ---> VPN30
```

This design provides complete traffic separation between different services and allows independent SD-WAN policies for each VPN.

---

# VPN Segmentation Design

The SD-WAN fabric contains three VPNs with different communication models.

---

# VPN 10 - Data Center Access (Hub & Spoke)

## Purpose

Branch sites can communicate only with the Data Center.

Topology:

```text
                 Data Center
                      |
          -------------------------
          |           |           |
        BR1         BR2         BR3
```

Allowed:

```text
Branch1 ---> Data Center

Branch2 ---> Data Center

Branch3 ---> Data Center
```

Blocked:

```text
Branch1 ---> Branch2  X

Branch1 ---> Branch3  X

Branch2 ---> Branch3  X
```

Use Cases:

* ERP Systems
* Central Applications
* Database Services
* Internal Resources

---

# VPN 20 - Hub Transit Communication

## Purpose

Branch sites communicate with each other through the Data Center.

Topology:

```text

BR1 --------
             \
              Data Center
             /
BR2 --------

BR3 --------

```

Traffic Flow:

```text
Branch1 ---> Data Center ---> Branch2

Branch2 ---> Data Center ---> Branch3
```

Use Cases:

* Central Firewall Inspection
* Security Control
* Traffic Monitoring
* Centralized Services

---

# VPN 30 - Full Mesh Communication

## Purpose

Branch sites communicate directly with each other.

Topology:

```text

          BR1
         /   \
        /     \
      BR2-----BR3

```

Traffic Flow:

```text
BR1 <----> BR2

BR1 <----> BR3

BR2 <----> BR3
```

Use Cases:

* Voice Applications
* Real-Time Services
* Low Latency Communication

---

# Implemented Features

* Cisco SD-WAN Controller Deployment
* Certificate-Based Authentication
* OMP Routing
* TLOC Management
* VPN Segmentation
* Centralized Policies
* Hub and Spoke Design
* Hub Transit Design
* Full Mesh Design
* Multi-VPN LAN Segmentation

---

# Repository Structure

```text
cisco-sdwan-multi-vpn-lab/

├── README.md
│
├── topology/
│   └── sdwan-topology.png
│
├── eve-ng/
│   └── lab-files/
│
├── controllers/
│   ├── vmanage/
│   ├── vsmart/
│   └── vbond/
│
├── edge-devices/
│   ├── datacenter/
│   ├── branch1/
│   ├── branch2/
│   └── branch3/
│
├── certificates/
│   ├── ca/
│   └── csr/
│
├── policies/
│
├── ip-plan/
│
└── troubleshooting/

```

---

# Troubleshooting Notes

Common issues and solutions will be documented:

* Certificate Problems
* Control Connection Failures
* Controller Connectivity Issues
* Policy Deployment Problems
* Routing Issues

Example:

```text
Issue:
Device unable to establish control connection.

Root Cause:
Certificate authentication failure.

Solution:
Regenerate CSR and install signed certificate.
```

---

# Project Goals

This lab demonstrates practical knowledge of:

* SD-WAN Architecture
* Enterprise WAN Design
* VPN Segmentation
* Policy-Based Traffic Control
* PKI Infrastructure
* EVE-NG Virtual Lab Deployment

---

# Author

Mohamad

Network Engineering Lab Project
