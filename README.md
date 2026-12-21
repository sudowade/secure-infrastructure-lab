# Secure Multi-Server Infrastructure Lab

## Overview

This project documents the design, implementation, and security validation of a multi-server homelab environment built with VirtualBox.

The lab consists of separate application and database servers, managed through a dedicated Kali Linux administration machine. Its primary purpose is to explore practical infrastructure security concepts, including network segmentation, firewall configuration, SSH access restrictions, and database access control.

The project emphasizes understanding and validating security controls rather than simply deploying services.

## Lab Architecture

The environment uses two VirtualBox network types:

- **NAT Network:** Provides external network connectivity.
- **Host-only Network:** Provides isolated communication between laboratory machines.

### Virtual Machines

| Machine | Role | Host-only IP |
|---|---|---|
| Kali Linux | Administration and testing | `192.168.56.7` |
| Application Server | Application services | `192.168.56.10` |
| Database Server | PostgreSQL database | `192.168.56.20` |

## Security Objectives

- Isolate application and database communication from unrelated networks.
- Restrict SSH access to the designated administration machine.
- Limit PostgreSQL access to the application server.
- Apply firewall rules based on the principle of least privilege.
- Validate network exposure and access-control policies.
- Document configuration decisions, testing procedures, and findings.

## Technologies

- VirtualBox
- Kali Linux
- Linux networking
- nftables
- OpenSSH
- PostgreSQL 18
- Bash

## Project Documentation

Documentation and test reports will be maintained in the following directories:

- `documentation/` – Architecture, network configuration, and security design.
- `configuration/` – Relevant configuration examples and sanitized rules.
- `testing/` – Security validation procedures and results.
- `findings/` – Documented observations and security assessment findings.

## Project Status

**In progress**

The initial virtual infrastructure and PostgreSQL connectivity have been established. Firewall policy validation, SSH access testing, and database access-control verification remain part of the ongoing work.

## Scope and Authorization

All testing is performed against infrastructure owned and controlled by the author within an isolated laboratory environment.

No third-party systems are included in the assessment.
