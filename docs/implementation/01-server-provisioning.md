# 01 — Linux Server Provisioning

## 1. Objective

Provision a Red Hat Enterprise Linux (RHEL) virtual machine
to serve as the first web server in the TwinCore environment.
This server will eventually host Nginx and participate in a
highly available web service architecture.

## 2. Environment Specifications

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Host Operating System | macOS |
| Guest Operating System | RHEL 9.9 |
| Architecture | ARM64 |
| VM Name | Web-01 |
| Hostname | web-01 |
| CPU | 2 vCPUs |
| Memory | 4 GB |
| Storage | 20 GB |
| Disk Format | VDI |
| Installation Type | Minimal Install |
| Network Adapter 1 | NAT |
| Network Adapter 2 | Host-only Network |

## 3. Virtual Machine Configuration

### Hardware Configuration

- Allocated 2 virtual CPUs and 4 GB of memory.
- Created a 20 GB dynamically allocated virtual disk.
- Enabled UEFI.

### Network Adapter Configuration

- Adapter 1 (NAT): Provides outbound internet connectivity
  for package installation and system updates.
- Adapter 2 (Host-only): Provides private communication
  between the host workstation and virtual machines.

![Virtual Machine Configuration](../images/screenshots/phase-01/vm-configuration.png)

## 4. Operating System Installation

- Installed RHEL 9.9 using the ARM64 Boot ISO.
- Selected Minimal Install.
- Configured automatic disk partitioning.
- Created a local administrative account.
- Disabled direct root login through account locking.

## 5. Technical Decisions

| Decision | Reason |
|----------|--------|
| Minimal Install | Reduce resource consumption and unnecessary software |
| ARM64 architecture | Match the Apple Silicon host architecture |
| Dynamic disk allocation | Conserve physical storage space |
| NAT networking | Provide outbound internet connectivity |
| Host-only networking | Establish private administrative connectivity |
| Administrative user | Support privilege elevation through sudo |

## 6. Post-Installation Verification

The following commands were used to verify the server
configuration.

| Command | Purpose |
|---------|---------|
| hostname | Verify server identity |
| cat /etc/redhat-release | Verify operating system version |
| nproc | Verify available processors |
| free -h | Verify memory allocation |
| lsblk | Verify disk layout and partitions |

![Operating System Verification](../images/screenshots/phase-01/os-verification.png)

## 7. Issues Encountered

### VirtualBox Console Display

**Issue:** The Linux console displayed small text and did
not utilize the available screen space.

**Resolution:** Enabled Scaled Mode in VirtualBox to improve
console readability.

## 8. Next Steps

- Configure a static private IP address.
- Verify network connectivity and routing.
- Configure SSH remote administration.