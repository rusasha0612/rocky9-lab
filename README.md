# Rocky Linux 9 Automated 3-Tier Architecture Lab

![OS](https://img.shields.io/badge/OS-Rocky_Linux_9-green)
![Automation](https://img.shields.io/badge/Automation-Ansible-blue)
![Virtualization](https://img.shields.io/badge/Virtualization-Vagrant_%7C_VirtualBox-orange)
![Status](https://img.shields.io/badge/Status-Active_Development-success)

## 📖 Overview

This repository contains an Infrastructure as Code (IaC) project designed to automatically provision, configure, and manage a secure, enterprise-grade 3-Tier Web Architecture. 

Built from scratch using Vagrant and Ansible, this lab simulates a real-world production environment, demonstrating network isolation, load balancing, automated database provisioning, and secure storage management.

---

## 🏗️ Architecture Design

The infrastructure consists of 5 headless Rocky Linux 9 nodes operating within an isolated private network (`192.168.56.0/24`).

```mermaid
graph TD
    %% Management Layer
    subgraph Management
        Node1[Node 1: Ansible Controller]
    end

    %% Load Balancing Layer
    subgraph Entry
        Node2[Node 2: HAProxy Load Balancer]
    end

    %% Application Layer
    subgraph Application
        Node3[Node 3: Apache Web Server]
        Node4[Node 4: Apache Web Server]
    end

    %% Database Layer
    subgraph Database
        Node5[Node 5: MariaDB & LVM Storage]
    end

    %% Management Connections (SSH)
    Node1 -.->|SSH / Config| Node2
    Node1 -.->|SSH / Config| Node3
    Node1 -.->|SSH / Config| Node4
    Node1 -.->|SSH / Config| Node5

    %% User Traffic Flow
    Client((User Traffic)) -->|HTTP Port 80| Node2
    Node2 -->|Round Robin| Node3
    Node2 -->|Round Robin| Node4

    %% Database Queries
    Node3 -->|Port 3306| Node5
    Node4 -->|Port 3306| Node5

    %% Styling
    style Node1 fill:#f9f,stroke:#333,stroke-width:2px
    style Node2 fill:#bbf,stroke:#333,stroke-width:2px
    style Node5 fill:#fbb,stroke:#333,stroke-width:2px
