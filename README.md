# VMware Workstation to Microsoft Azure Web Workload Migration Lab

## Overview & Goal
This repository documents a hands-on, one-day cloud migration lab simulating the migration of an on-premises Linux web workload from a local **VMware Workstation** virtual machine to **Microsoft Azure**.

> **Scope Note:** This lab demonstrates a **manual website workload migration and redeployment** using SCP and SSH. It is not an automated lift-and-shift replication using Azure Migrate (which requires a supported VMware vSphere/vCenter environment).

---

## Architecture

![Architecture Diagram](architecture/architecture-diagram.png)

```text
+-----------------------------------+       SCP (TCP 22)       +-----------------------------------+
|   On-Premises Simulation (Local)  | -----------------------> |      Host Workstation (Windows)   |
|   VMware Workstation (NAT)        |   1. Pull index.html     |      Staging Directory            |
|   - Ubuntu Server 26.04.1 LTS     |                          +-----------------------------------+
|   - Hostname: ubuntu-cloud-lab    |                                            |
|   - Nginx Web Server (Port 80)    |                                            | 2. Push index.html
+-----------------------------------+                                            |    SCP (TCP 22)
                                                                                 v
                                                               +-----------------------------------+
                                                               |      Microsoft Azure (East Asia)  |
                                                               |      RG: rg-cloud-migration-lab   |
                                                               |      VNet: vnet-eastasia-1        |
                                                               |      NSG: vm-web-migration-nsg    |
                                                               |        - TCP 22: Restricted IP    |
                                                               |        - TCP 80: Public HTTP      |
                                                               |      VM: vm-web-migration         |
                                                               |        - Ubuntu 24.04 LTS         |
                                                               |        - Standard B2ats v2        |
                                                               |        - Nginx Web Server         |
                                                               +-----------------------------------+
```

---

## Environment & Tools Used

| Component | Local Source Environment | Target Cloud Environment |
| :--- | :--- | :--- |
| **Platform / Hypervisor** | VMware Workstation (NAT networking) | Microsoft Azure (`East Asia` region) |
| **Operating System** | Ubuntu Server 26.04.1 LTS | Ubuntu Server 24.04 LTS |
| **Compute Sizing** | 1 vCPU (2 cores), 2 GB RAM, 25 GB Disk | `Standard B2ats v2` (2 vCPUs, 1 GiB RAM) |
| **Web Server** | Nginx | Nginx |
| **Transfer & Access** | OpenSSH Server, `scp` | SSH Key Pair Auth, `scp`, Azure NSG |

---

## Migration Summary
1. **Local Source Setup:** Provisioned an Ubuntu Server VM (`ubuntu-cloud-lab`) in VMware Workstation, enabled OpenSSH and Nginx, and deployed a custom HTML application (`Northstar Demo Company`) to `/var/www/html/index.html`.
2. **Azure Infrastructure Provisioning:** Created resource group `rg-cloud-migration-lab` and deployed `vm-web-migration` inside `vnet-eastasia-1/snet-eastasia-1` using SSH public-key authentication.
3. **Network Security Hardening:** Configured `vm-web-migration-nsg` to allow inbound **TCP 22 (SSH)** strictly from a single trusted public IP address and **TCP 80 (HTTP)** for public web verification.
4. **Workload Migration:** Used `scp` to extract `index.html` from the local VMware guest to the host workstation, then uploaded it to the Azure VM, set ownership to `www-data:www-data`, and reloaded Nginx.
5. **Validation & Cleanup:** Verified service health, HTTP `200 OK` responses, and public browser access, followed by deleting the resource group to prevent ongoing charges.

*See [`docs/migration-steps.md`](docs/migration-steps.md) for full commands and [`docs/validation-results.md`](docs/validation-results.md) for test evidence.*

---

## Security Controls Implemented
- **Key-Based Authentication:** Disabled password login on the Azure VM in favor of an SSH public/private key pair.
- **Least-Privilege Firewall Rules (NSG):** Inbound SSH (`TCP 22`, Priority `320`) was locked to a single source IP (`175.x.x.x`), while all other unapproved inbound traffic is blocked by the default `DenyAllInBound` rule.
- **Credential & PII Hygiene:** All private keys, subscription IDs, and full IP addresses were excluded or redacted from repository documentation and screenshots.

---

## Evidence Screenshots

### 1. Local VMware Nginx Workload
![Local Nginx Site](screenshots/local-nginx.png)

### 2. Local Nginx Service Status
![Local Nginx Service Status](screenshots/local-nginx-status.png)

### 3. Azure VM Deployment Overview
![Azure VM Overview](screenshots/azure-vm-overview-redacted.png)

### 4. Network Security Group (NSG) Inbound Rules
![NSG Inbound Rules](screenshots/nsg-rules-redacted.png)

### 5. Migrated Website Live on Azure
![Migrated Website](screenshots/migrated-website.png)

---

## Limitations & Lessons Learned
- **Manual vs. Automated Migration:** Copying static web files via SCP works well for simple stateless web servers, whereas multi-tier applications or databases require replication tools (such as Azure Migrate or database dump/restore workflows).
- **Default Web Root Behavior:** Installing Nginx on a fresh Azure VM serves the default `Welcome to nginx!` page until `/var/www/html/index.html` is overwritten and the Nginx service is reloaded.
- **Cost Governance:** Deleting the entire resource group (`rg-cloud-migration-lab`) ensures associated NICs, public IPs, and managed disks are removed cleanly after testing.