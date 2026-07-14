# Corporate Network Portfolio: Multi-Site Enterprise Architecture

A complete Cisco Packet Tracer project showing how to design and build a corporate network from scratch. This project simulates a secure, scalable network architecture connecting a main headquarters (HQ) office to two remote branch offices through a simulated cloud network.

## 📌 Project Overview
The goal of this project was to design a functional enterprise network for a multi-site company. Everything is fully configured and tested using the Cisco Command Line Interface (CLI) to ensure a 100% converged network where all devices can successfully talk to each other. 

## 📐 Network Architecture Breakdown
The network is split into three main geographical sites that connect through an ISP backbone:

### 1. Main Headquarters (HQ)
*   *Routing Redundancy:* Built with two routers (*HQ-R1* and *HQ-R2*) to provide backup paths for network traffic.
*   *Core Switching:* Uses a Layer 3 Multi-Layer Switch (*HQ-MLS*) to handle central traffic routing efficiently.
*   *Departmental Segmentation:* Uses local switches to separate corporate departments into different subnets:
    *   *HQ-SW1:* Connects the *IT PC* and *Finance PC*.
    *   *HQ-SW2:* Connects the *Management PC* and *HR PC*.
*   *Central Services:* Hosts a dedicated server (*Server0*) to manage core network services like DHCP and DNS.

### 2. Branch A (BR-A)
*   Managed by an edge router (*BR-A-R1) and a local switch (BR-A-SW1*).
*   Provides connectivity for *Staff* and *Sales* end-user devices.

### 3. Branch B (BR-B)
*   Managed by an edge router (*BR-B-R1) and a local switch (BR-B-SW1*).
*   Provides connectivity for secure departments, specifically *Legal* and *Executive (ExecPC)* offices.

### 4. WAN Core
*   An *ISP-CLOUD* router acts as the internet service provider, linking the headquarters and remote branches together across the wider network.

## 🛠️ Technical Implementation Details
*   *100% Convergence:* All routing protocols have successfully exchanged routing tables, allowing complete end-to-end communication.
*   *Traffic Isolation:* Subnets are properly segmented to ensure broadcast domains are contained and departments remain organized.
*   *Cisco CLI Configuration:* All hostnames, interfaces, ip addresses, and routing setups were configured manually via the command-line interface.

## 🚀 How to Run the Project
1. Download and install *Cisco Packet Tracer*.
2. Clone this repository to your local machine.
3. Open the file MORRIS_KALUNGA_ENTERPRISE_NETWORK.pkt inside Packet Tracer.
4. Wait for the link lights to turn green and test connectivity by using the ping tool between any two devices across the topology.
