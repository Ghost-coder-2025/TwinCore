# TwinCore - Linux System Administration & Automation

TwinCore is a hands-on Linux system administration project that simulates the deployment, management, security, automation, and maintenance of a multi-server enterprise environment.

The project follows the operational lifecycle of Linux servers, from initial provisioning to monitoring, troubleshooting, high availability, and disaster recovery.

**Project Status:** In Progress - Phase 1

## Business Problem

Summit Retail is a fictional e-commerce company that relies on its web services to support business operations.

As the company grows, its existing IT environment faces several operational challenges:

- Service outages caused by individual server failures.
- Repetitive and time-consuming administrative tasks.
- Inconsistent server configurations and security updates.
- Limited visibility into system health and performance.
- Storage capacity issues and unexpected resource exhaustion.
- Inadequate backup and disaster recovery procedures.
- Insufficient documentation of system changes and incidents.

TwinCore addresses these challenges by building a standerized, secure, and automated Linux server environment.


## Project Objectives

- Provision and administer Red Hat Enterprise Linux servers.
- Configure private networking and secure remote administration.
- Secure Linux systems using SELinux and firewalld.
- Automate administrative tasks using Bash and Python.
- Standardize server configurations using Ansible.
- Improve service availability through load balancing and redundancy.
- Implement centralized monitoring, logging, and alerting.
- Establish and test backup and recovery procedures.
- Document operational changes and troubleshooting incidents.

## Proposed Architecture

The target environment consists of redundant web servers,
a load balancer, a management server, and a monitoring server
running within a private VirtualBox environment.

```mermaid
flowchart TD
    A[Administrator and Test Client]
    B[lb-01 - HAProxy]
    C[web-01 - Nginx]
    D[web-02 - Nginx]
    E[mgmt-01 - Ansible]
    F[mon-01 - Monitoring]
    G[Backup Storage]

    A -->|HTTP| B
    B --> C
    B --> D
    A -->|SSH| E
    E -.->|Automation| B
    E -.->|Automation| C
    E -.->|Automation| D
    F -.->|Monitoring| B
    F -.->|Monitoring| C
    F -.->|Monitoring| D
    C --> G
    D --> G
```

See the [Architecture Overview](docs/architecture/overview.md)
for the detailed system and network design.

## Technology Stack

| Category | Technologies | Status |
|----------|--------------|--------|
| Virtualization | VirtualBox | Implemented |
| Operating System | RHEL 9.9 ARM64 | Implemented |
| Networking | NAT, Host-only Networking | Implemented |
| Remote Administration | SSH, NetworkManager | In Progress |
| Web Services | Nginx | Planned |
| Storage | LVM, XFS, NFS | Planned |
| Security | SELinux, firewalld, ACLs, sudo | Planned |
| Scripting | Bash, Python | Planned |
| Automation | Ansible, cron, systemd timers | Planned |
| Load Balancing | HAProxy | Planned |
| Monitoring | Prometheus, Grafana, Alertmanager | Planned |
| Logging | journald, rsyslog | Planned |
| Backup and Recovery | Restic | Planned |
| Version Control | Git, GitHub | Implemented |

## Implementation Roadmap

| Phase | Description | Status |
|-------|-------------|--------|
| 01 | Linux Server Administration | In Progress |
| 02 | Storage and Filesystem Management | Planned |
| 03 | Linux Security and Access Management | Planned |
| 04 | Bash and Python Scripting | Planned |
| 05 | Multi-Server Networking | Planned |
| 06 | Ansible Automation | Planned |
| 07 | Load Balancing and High Availability | Planned |
| 08 | Centralized Monitoring and Logging | Planned |
| 09 | Backup and Disaster Recovery | Planned |
| 10 | Incident Response and Troubleshooting | Planned |

## Implementation Progress

### Phase 1 — Linux Server Administration

- [x] Initialize GitHub repository
- [x] Provision virtual machine
- [x] Configure virtual network adapters
- [x] Install RHEL 9.9
- [x] Perform post-installation verification
- [ ] Configure static IP addressing
- [ ] Establish SSH remote administration
- [ ] Configure users, groups, and permissions
- [ ] Deploy Nginx
- [ ] Configure firewall rules
- [ ] Investigate system logs and service failures
- [ ] Develop a Bash server health-check script
- [ ] Complete Phase 1 documentation

## Testing and Validation

The following acceptance criteria will be evaluated as the
project progresses.

| Test | Expected Outcome |
|------|------------------|
| Remote administration | Authorized SSH access succeeds |
| Network persistence | Static IP survives a reboot |
| Service persistence | Nginx starts automatically after reboot |
| Access control | Unauthorized connections are blocked |
| Web server failure | New requests reach the healthy server |
| Configuration automation | Repeated execution produces no unintended changes |
| Monitoring | Service failure generates an alert |
| Backup recovery | Deleted test files are successfully restored |
| Rolling maintenance | Web service remains accessible during planned updates |

## Documentation

- [System Architecture](docs/architecture/overview.md)
- [Server Provisioning](docs/implementation/01-server-provisioning.md)

Additional implementation guides and incident reports will
be published as each milestone is completed.

## Project Scope

This project focuses on Linux systems administration,
networking, automation, security, and operational reliability.

The web application serves as a workload for testing and
managing the underlying systems.

Application development, public cloud deployment, and
container orchestration are outside the current scope.

## Lab Limitations

All virtual machines operate on a single physical host.
The environment can simulate individual server failures,
but cannot provide physical hardware redundancy.

The initial load balancer also represents a single point
of failure.

## Author

Mohamed Roble