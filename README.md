# Rocky Linux 9 Automated 3-Tier Architecture Lab

![OS](https://img.shields.io/badge/OS-Rocky_Linux_9-green)
![Automation](https://img.shields.io/badge/Automation-Ansible-blue)
![Virtualization](https://img.shields.io/badge/Virtualization-Vagrant_%7C_VirtualBox-orange)

## 📖 1. Overview (Abstract)

This repository serves as an Infrastructure as Code (IaC) laboratory. The primary objective is to automatically provision, configure, and manage a secure, enterprise-grade 3-Tier Web Architecture from scratch using Vagrant and Ansible. 

Rather than just deploying services, this lab heavily focuses on the **"Why"** behind the architecture—addressing resource management, subnet isolation, dynamic storage scaling, and sustainable operational logging.

---

## 🖥️ 2. Node Specifications (The Actors)

Before diving into the architecture, these are the 5 instances that make up our environment. All nodes run on Rocky Linux 9 and operate within an isolated private network (`192.168.56.0/24`).

| Node Name | IP Address | Role | Key Technologies |
| :--- | :--- | :--- | :--- |
| **Node 1** | `192.168.56.10` | Control Center | Ansible Controller, Logrotate |
| **Node 2** | `192.168.56.11` | Load Balancer | HAProxy (Entry Point) |
| **Node 3** | `192.168.56.12` | Web Server 01 | Apache (httpd), MariaDB Client |
| **Node 4** | `192.168.56.13` | Web Server 02 | Apache (httpd), MariaDB Client |
| **Node 5** | `192.168.56.14` | Database Core | MariaDB, LVM, Firewalld |

---

## 🏗️ 3. Architecture Design (The Blueprint)

How do these nodes interact? We utilize a standard 3-Tier approach to decouple traffic handling, application logic, and data storage.

```mermaid
graph TD
    %% Management Layer
    subgraph Management
        Node1[Node 1: Ansible Controller]
    end

    %% Load Balancing Layer
    subgraph Entry
        Node2[Node 2: HAProxy]
    end

    %% Application Layer
    subgraph Application
        Node3[Node 3: Web Server 01]
        Node4[Node 4: Web Server 02]
    end

    %% Database Layer
    subgraph Database
        Node5[Node 5: MariaDB & LVM]
    end

    %% SSH Management Path
    Node1 -.->|SSH Configuration| Node2
    Node1 -.->|SSH Configuration| Node3
    Node1 -.->|SSH Configuration| Node4
    Node1 -.->|SSH Configuration| Node5

    %% Traffic Path
    Client((External Traffic)) -->|HTTP 80| Node2
    Node2 -->|Load Balancing| Node3
    Node2 -->|Load Balancing| Node4
    Node3 -->|SQL 3306| Node5
    Node4 -->|SQL 3306| Node5

    style Node1 fill:#f9f,stroke:#333
    style Node2 fill:#bbf,stroke:#333
    style Node5 fill:#fbb,stroke:#333



```

---
## 🛡️ 4. Security & Engineering Practices (Methodology & Motives)

This section explains the design choices and the specific problems they solve in a production-like environment.

### Motive A: Host Machine Stability (Preventing OOM)
* **The Problem:** Running 5 VMs locally easily exhausts system RAM, causing the host OS to freeze or kill processes (Out of Memory).
* **The Solution:** We strictly enforce `vb.gui = false` (Headless mode) to eliminate GUI rendering overhead. Furthermore, we hard-limit each VM to `1024MB` RAM. This keeps the total footprint under 5GB, guaranteeing host stability without sacrificing cluster functionality.

### Motive B: Database Fortification (Network Isolation)
* **The Problem:** Databases exposed to the public internet or broad networks are prime targets for SQL injection and brute-force attacks.
* **The Solution:** Node 5 acts as a secure vault. We configure `firewalld` to only allow Port 3306. More importantly, MariaDB user grants (`web_user`) are explicitly restricted to the `192.168.56.%` subnet. Even if the Load Balancer is compromised, the attacker cannot easily pivot into the database with external IP addresses.

### Motive C: Data Persistence & Scalability
* **The Problem:** Storing database files on the root OS partition makes it difficult to expand storage later and risks data loss during OS corruption.
* **The Solution:** We implement Logical Volume Management (LVM). Node 5 is attached with a secondary 10GB virtual disk. This disk is partitioned, formatted as `xfs`, and securely mounted to `/var/lib/mysql` via `/etc/fstab`. This ensures data survives reboots and allows for dynamic volume expansion in the future.

### Motive D: Sustainable Operations (Log Management)
* **The Problem:** Continuous Ansible deployments generate massive execution logs. Left unchecked, they will consume Node 1's disk space entirely.
* **The Solution:** We centralize Ansible logs in `/var/log/ansible/` and deploy a `logrotate` policy. Logs are automatically rotated daily, compressed into `.gz` to save space, and purged after 90 days.

---

## 📁 5. Repository Structure (The Materials)

Here is a breakdown of the codebase driving this architecture:

```text
.
├── Vagrantfile             # The hypervisor script. Defines IPs, RAM limits, and extra disks.
├── inventory.ini           # Ansible's map. Groups nodes into [webservers], [database], etc.
├── setup_mariadb.yml       # Infrastructure play: Installs DB, sets up Firewalld, starts services.
├── db_init.yml             # Security play: Hardens root password, creates webapp_db and users.
└── README.md               # This documentation.
