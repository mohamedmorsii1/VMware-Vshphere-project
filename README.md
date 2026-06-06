## VMware vSphere Enterprise Architecture & Private Cloud Deployment
## 📋 Executive Summary
This repository documents the end-to-end design and deployment of a robust VMware vSphere 6.7 private cloud. By utilizing nested virtualization, this project simulates a high-availability enterprise data center, focusing on resource optimization, automated failover, and infrastructure reliability.
## 🏗️ Technical Blueprint
The infrastructure is designed to emulate production-grade environments, focusing on traffic segmentation and hardware abstraction.
## Infrastructure Components
* Hypervisors: 3x ESXi 6.7 Nodes (Triple-Host Cluster)
* Management: VMware vCenter Server Appliance (VCSA) 6.7
* Storage: Linux-based NFS Datastore (Ubuntu)
* Virtualization Topology: Nested architecture deployed on VMware Workstation
## Networking Logic
To ensure production-level performance, traffic is bifurcated via dual virtual switching:
vSwitch0: Dedicated to Management and VM Traffic.
vSwitch1: Reserved for Storage (NFS), vMotion, and Fault Tolerance (FT) synchronization to eliminate network congestion.
## 📊 Deployment Specifications
| Resource | IP Address | Role |
| :--- | :--- | :--- |
| ESXi Host 0/1/2 | 10.29.24.90 - 92 | Compute Nodes |
| vCenter Server | 10.29.24.95 | Cluster Management |
| NFS Storage | 10.29.24.130 | Shared Datastore |

* Network: 10.29.24.0/24
* Gateway: 10.29.24.80
## 🛠️ Key Implementation Pillars
* Clustering & DRS: Orchestrated a logical pool (ITI-SA-Cluster) with Fully Automated DRS to dynamically balance workloads and optimize resource utilization across the compute layer.
* Resiliency & High Availability (HA): Implemented cluster-level HA to ensure rapid recovery from node failure.
* Zero-Downtime Migration: Configured dedicated VMkernel ports to facilitate live vMotion and continuous Fault Tolerance (FT) for mission-critical applications.
* Automated Lifecycle Management: Established a centralized Content Library for rapid VM provisioning, templating, and automated guest customization.
## 🚀 Engineering Obstacles & Resolutions
* Nested Virtualization: Overcame hardware passthrough limitations by configuring Intel VT-x/EPT flags on the virtualized hypervisors.
* Network Segmentation: Strategically mapped secondary virtual NICs to dedicated subnets, providing the benefits of physical air-gapping without additional hardware.
* Cross-Host Connectivity: Resolved vMotion handshake errors by ensuring consistent subnet alignment and MTU sizing across the physical machine landscape.
## 🤝 Project Credits
Developed as a capstone infrastructure project for the ITI_SYSTEM_ADMIN_46 intake.
Development Team:
Mohamed Morsi | Marwan Tarek | Omar Hesham | Ahmed Kamel 
## Mentorship:
Special thanks to ENG. Ekram Abdelwahab Nour for guidance and oversight.
