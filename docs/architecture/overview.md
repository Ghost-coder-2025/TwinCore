# TwinCore — System Architecture

## 1. Architecture Overview

TwinCore uses a virtualized Linux environment to simulate
enterprise server administration and operational support.

The architecture progressively introduces additional servers
and services to address availability, security, automation,
monitoring, and recovery requirements.

## 2. Physical Host

| Component | Specification |
|-----------|---------------|
| Host Device | Apple Silicon MacBook |
| Host Operating System | macOS |
| Physical Memory | 18 GB |
| Hypervisor | Oracle VirtualBox |
| Guest Architecture | ARM64 |

The MacBook serves as both the virtualization host and
the administrative workstation.

## 3. Current Architecture — Phase 1

The initial environment consists of a single RHEL virtual
machine with two virtual network adapters.

```mermaid
flowchart TD
    I[Internet]

    subgraph HOST["Physical MacBook"]
        A[macOS Administration Workstation]
        N[VirtualBox NAT]
        H[Host-only Network]

        subgraph VM["web-01 - RHEL 9.9"]
            NIC1[Adapter 1 - NAT]
            NIC2[Adapter 2 - Host-only]
        end

        A <--> H
        H <--> NIC2
        NIC1 <--> N
    end

    N <--> I
```

### Current Server Specifications

| Resource | Configuration |
|----------|---------------|
| Hostname | web-01 |
| Operating System | RHEL 9.9 |
| Installation | Minimal Install |
| CPU | 2 vCPUs |
| Memory | 4 GB |
| Storage | 20 GB VDI |
| Firmware | UEFI |
| Adapter 1 | NAT |
| Adapter 2 | Host-only Network |

## 4. Target Architecture

The completed environment will introduce redundant web
servers, centralized administration, load balancing,
monitoring, and backup capabilities.

```mermaid
flowchart TD
    A[Administrator and Test Client]

    subgraph LAB["TwinCore Virtual Environment"]

        subgraph TRAFFIC["Traffic Management"]
            LB[lb-01 - HAProxy]
        end

        subgraph WEB["Web Services"]
            W1[web-01 - Nginx]
            W2[web-02 - Nginx]
        end

        subgraph MANAGEMENT["Systems Management"]
            M[mgmt-01 - Ansible]
            P[mon-01 - Prometheus and Grafana]
        end

        B[Backup Storage]

        LB -->|HTTP| W1
        LB -->|HTTP| W2

        M -.->|SSH| W1
        M -.->|SSH| W2
        M -.->|SSH| LB

        P -.->|Metrics| W1
        P -.->|Metrics| W2
        P -.->|Metrics| LB

        W1 -->|Backup| B
        W2 -->|Backup| B
    end

    A -->|HTTP| LB
    A -->|SSH| M
    A -->|Dashboard| P
```

This diagram represents the proposed logical architecture.
Individual network adapters and outbound internet connections
are omitted for readability.

## 5. Server Inventory

| Hostname | Role | Primary Software | Status |
|----------|------|------------------|--------|
| web-01 | Web Server | Nginx | Provisioned |
| web-02 | Web Server | Nginx | Planned |
| lb-01 | Load Balancer | HAProxy | Planned |
| mgmt-01 | Management Server | Ansible | Planned |
| mon-01 | Monitoring Server | Prometheus, Grafana | Planned |

The management and monitoring roles may share a virtual
machine depending on available host resources.

## 6. Network Architecture

Each Linux server will use two virtual network interfaces.

### Adapter 1 — NAT

Provides outbound connectivity for:

- Operating system installation and registration.
- Package downloads.
- Security updates.
- External software repositories.

Network configuration is obtained automatically through DHCP.

### Adapter 2 — Host-only Network

Provides private connectivity for:

- Remote administration through SSH.
- Communication between virtual machines.
- Configuration management.
- Internal web traffic.
- Monitoring and logging.
- Backup operations.

Static IP addresses will be configured for server interfaces
to maintain predictable connectivity.

### Proposed IP Addressing Plan

| Property | Value |
|----------|-------|
| Network Address | 192.168.56.0 |
| Subnet Mask | 255.255.255.0 |
| CIDR | /24 |
| Broadcast Address | 192.168.56.255 |
| Default Gateway | None on host-only interfaces |

| Device | Proposed IP Address |
|--------|---------------------|
| Administration Workstation | 192.168.56.1 |
| lb-01 | 192.168.56.10 |
| web-01 | 192.168.56.11 |
| web-02 | 192.168.56.12 |
| mgmt-01 | 192.168.56.20 |
| mon-01 | 192.168.56.30 |

The DHCP allocation range must be reviewed before static
addresses are assigned to prevent address conflicts.

## 7. Network Communication Requirements

| Source | Destination | Protocol | Purpose |
|--------|-------------|----------|---------|
| Administrator | Managed Servers | TCP 22 | SSH administration |
| Test Client | Load Balancer | TCP 80/443 | HTTP and HTTPS |
| Load Balancer | Web Servers | TCP 80 | Request forwarding |
| Management Server | Managed Servers | TCP 22 | Ansible automation |
| Monitoring Server | Managed Servers | TCP 9100 | Node Exporter |
| Administrator | Monitoring Server | TCP 3000 | Grafana dashboard |
| Linux Servers | Software Repositories | TCP 443 | Package updates |

These are planned service communication requirements.
Additional rules for DNS, time synchronization, logging,
and backup services will be documented during implementation.

## 8. Architecture Decisions

| Decision | Justification |
|----------|---------------|
| RHEL | Enterprise Linux administration experience |
| Minimal Install | Reduce unnecessary packages and resource consumption |
| VirtualBox | Provide an isolated and reproducible learning environment |
| Dual Network Adapters | Separate outbound connectivity from private lab communication |
| Static Private IPs | Maintain predictable server connectivity |
| Nginx | Provide a lightweight web service |
| HAProxy | Distribute requests and detect unhealthy backends |
| Ansible | Standardize server configuration |
| Bash and Python | Automate administrative operations |
| Prometheus and Grafana | Centralize performance monitoring |
| Restic | Support scheduled backups and recovery testing |

## 9. Failure Scenarios

The following operational scenarios will be simulated
throughout the project.

| Failure Scenario | Expected Response |
|------------------|-------------------|
| Web server failure | Redirect new requests to healthy backend |
| Disk capacity exhaustion | Identify root cause and expand storage |
| Service failure | Investigate logs and restore service |
| Incorrect firewall rule | Diagnose and restore authorized connectivity |
| Configuration drift | Restore desired configuration through Ansible |
| High CPU utilization | Identify resource-intensive processes |
| Accidental file deletion | Recover files from backup |
| Failed software update | Execute documented recovery procedure |

## 10. Architectural Limitations

- All virtual machines share a single physical host.
- The initial load balancer is a single point of failure.
- The private network does not simulate complete enterprise
  network segmentation.
- Resource allocation is limited by the physical host.
- Locally stored backups do not protect against complete
  physical host failure.
- High availability testing is limited to simulated
  service and virtual machine failures.

## 11. Related Documentation

- [Project README](../../README.md)
- [Server Provisioning](../implementation/01-server-provisioning.md)