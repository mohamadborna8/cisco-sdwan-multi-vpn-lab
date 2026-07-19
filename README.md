# Cisco SD-WAN Multi VPN Enterprise Lab
<p align="center">
  <img src="topology/sdwan-topology.png" alt="SD-WAN Topology" width="900">
</p>
## Overview

This project demonstrates a Cisco SD-WAN enterprise lab designed and implemented in EVE-NG.

The lab simulates a real-world enterprise WAN architecture with:

- Cisco SD-WAN Overlay
- MPLS Service Provider Underlay
- Internet Transport
- Multi VPN Segmentation
- Docker Based Certificate Authority


## Topology Summary

The topology contains:

- 1 Data Center
- 3 Branch Sites
- 1 MPLS Core Network
- 4 MPLS Provider Edge Routers
- vManage
- vSmart
- vBond


---

# Lab Environment

## Platform

- EVE-NG

## SD-WAN Controllers

- vManage
- vSmart
- vBond


## Enterprise Sites

- Data Cente
- Branch1
- Branch2
- Branch3


## Certificate Server

- Docker Based Root CA


---

# Network Architecture


The design consists of two layers:


## Underlay Network

WAN connectivity is provided using:

- MPLS Transport
- Internet Transport


## Overlay Network

Cisco SD-WAN provides:

- Secure tunnels
- VPN segmentation
- Dynamic path selection
- Centralized policies


---

# High Level Topology


                MPLS Provider Network


          PE1                        PE2

           |          core           |

           |                         |

          PE3                       PE4



                MPLS Transport




                SD-WAN Overlay


                Data Center

                     |

    ---------------------------------

    |              |                |

 Branch1        Branch2         Branch3



               Internet Transport




---

# MPLS Underlay


The MPLS network simulates a Service Provider environment.


## MPLS Devices


| Device | Role |
|---|---|
| PE1 | Provider Edge |
| PE2 | Provider Edge |
| PE3 | Provider Edge |
| PE4 | Provider Edge |
| Core | MPLS Backbone |


## Implemented Technologies

- ISIS
- MPLS
- LDP
- VRF
- MPLS L3VPN
- MP-BGP VPNv4


## MPLS Responsibilities

- Label switching
- Customer connectivity
- VPN route exchange
- WAN transport


---

# WAN Transport Design


Each SD-WAN site has two WAN connections:


             Site


              |

    ----------------------

    |                    |

  MPLS              Internet

Transport          Transport






Benefits:

- Transport redundancy
- Path diversity
- Failover capability
- Better traffic engineering


---

# SD-WAN Controllers


## vManage

Management Plane:

- Device management
- Configuration templates
- Monitoring
- Policy deployment


## vSmart

Control Plane:

- OMP routing
- Route distribution
- Control policies
- TLOC management


## vBond

Orchestration Plane:

- Authentication
- NAT traversal
- Controller discovery


---

# Certificate Infrastructure


A Docker based Root CA is used for SD-WAN authentication.


Certificate Flow:

              Root CA

         Docker Container

                |

    ------------------------

    |          |           |

 vManage    vSmart      vBond

                |

           Edge Devices



Implemented:

- Root CA deployment
- CSR generation
- Certificate signing
- Certificate installation


---

# Site Design


| Site | Role |
|---|---|
| Data Center | Hub |
| Branch1 | Remote Branch |
| Branch2 | Remote Branch |
| Branch3 | Remote Branch |


Each site contains three LAN segments:

                Site


                  |

    ----------------------------

    |            |             |

  LAN10        LAN20        LAN30

    |            |             |

  VPN10        VPN20        VPN30





---

# VPN Segmentation


## VPN10 - Hub and Spoke


Purpose:

Branch sites can communicate only with Data Center.



          Data Center

                |

   -------------------------

   |          |            |

Branch1    Branch2     Branch3



Allowed:
Branch1 ---> Data Center
Branch2 ---> Data Center
Branch3 ---> Data Center



Blocked:

Branch1 ---> Branch2
Branch1 ---> Branch3
Branch2 ---> Branch3



---

# VPN20 - Hub Transit


Purpose:

Branch-to-Branch communication through Data Center.


Traffic Flow:


Branch1 ---> Data Center ---> Branch2

Branch1 ---> Data Center ---> Branch3

Branch2 ---> Data Center ---> Branch3



Use Cases:

- Firewall inspection
- Central security services
- Traffic monitoring


---

# VPN30 - Full Mesh


Purpose:

Direct communication between branches.


          Branch1

          /     \

         /       \

    Branch2 ----- Branch3




Branch1 <----> Branch2

Branch1 <----> Branch3

Branch2 <----> Branch3




# Repository Structure


cisco-sdwan-multi-vpn-lab/

├── README.md

├── topology/
│   └── sdwan-topology.png

├── certificates/
│   ├── ca/
│   └── csr/

├── controllers/
│   ├── vbond/
│   │   └── config.txt
│   ├── vmanage/
│   │   └── config.txt
│   └── vsmart/
│       └── config.txt

├── mpls-underlay/
│   ├── core/
│   │   └── config.txt
│   ├── edge1/
│   │   └── config.txt
│   ├── edge2/
│   │   └── config.txt
│   ├── edge3/
│   │   └── config.txt
│   └── edge4/
│       └── config.txt

├── vedge-devices/
│   ├── branch1/
│   │   └── config.txt
│   ├── branch2/
│   │   └── config.txt
│   ├── branch3/
│   │   └── config.txt
│   └── datacenter/
│       └── config.txt

└── troubleshooting/
---

# Troubleshooting


Common issues:

- Certificate authentication failure
- Control connection problems
- MPLS connectivity issues
- VPN routing problems
- Policy deployment issues


Useful commands:
show control connections

show omp peers

show ip route

show bgp vpnv4 summary

show mpls ldp neighbor







---

# Future Improvements

Planned:

- Segment Routing MPLS
- MPLS Traffic Engineering
- BFD

---

# Project Goals


This lab demonstrates practical knowledge of:

- Cisco SD-WAN Architecture
- MPLS Service Provider Networks
- Enterprise WAN Design
- Overlay and Underlay Integration
- VPN Segmentation
- PKI Infrastructure
- EVE-NG Network Simulation


---

# Author

Mohamad

Network Engineering Lab Project
