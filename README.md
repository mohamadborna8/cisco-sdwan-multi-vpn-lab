# Cisco SD-WAN Multi-VPN Enterprise Lab

## Overview

This project demonstrates a Cisco SD-WAN (Viptela) enterprise lab environment designed to simulate a real-world WAN architecture.

The lab includes a centralized Data Center, three Branch sites, Cisco SD-WAN controllers, and a dedicated Docker-based Certificate Authority for secure device authentication.

The main goal of this project is to implement multiple SD-WAN VPN segmentation models using centralized policies.

---

# Lab Architecture

The topology consists of four sites:

* Data Center (Hub)
* Branch 1
* Branch 2
* Branch 3

High-level topology:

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

## Controllers

### vManage

Management Plane:

* Device management
* Configuration deployment
* Monitoring
* Template management

### vSmart

Control Plane:

* OMP route exchange
* Control policies
* VPN route distribution

### vBond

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

The SD-WAN topology is deployed on:

* EVE-NG
* KVM/QEMU Hypervisor

## Components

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

# VPN Segmentation Design

This SD-WAN fabric contains three VPNs with different communication models.

---

# VPN 10 - Data Center Access (Hub & Spoke)

## Purpose

Branch sites can access only the Data Center.

Topology:

```text
                 Data Center
                      |
          -------------------------
          |           |           |
        BR1         BR2         BR3
```

Allowed communication:

```text
BR1 ---> Data Center

BR2 ---> Data Center

BR3 ---> Data Center
```

Blocked communication:

```text
BR1 ---> BR2  X

BR1 ---> BR3  X

BR2 ---> BR3  X
```

Use Cases:

* Centralized Applications
* ERP Systems
* Internal Services
* Database Access

---

# VPN 20 - Hub Transit Communication

## Purpose

Branch sites can communicate with each other through the Data Center.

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

* Voice Traffic
* Real-Time Applications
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

---

# Repository Structure

```text
cisco-sdwan-multi-vpn-lab/

├── README.md
│
├── topology/
│   ├── sdwan-topology.png
│   └── eve-ng-topology.png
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
* Virtual Lab Deployment

---

# Author

Mohamad

Network Engineering Lab Project
