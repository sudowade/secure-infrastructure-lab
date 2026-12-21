# Infrastructure Architecture

## 1. Overview

The lab consists of three virtual machines running in VirtualBox:

- Kali Linux – Administration and security testing.
- Application Server – Hosts the application layer.
- Database Server – Hosts PostgreSQL.

The environment uses two separate virtual network interfaces to distinguish external connectivity from internal laboratory communication.

## 2. Network Design

Two network types are used:

### NAT Network

Provides outbound connectivity for system updates and package installation.

### Host-only Network

Provides an isolated communication network between the virtual machines.

Internal server communication and administrative access use the Host-only network.

## 3. Network Topology

```mermaid
flowchart TB
    Internet((Internet))
    NAT[NAT Network<br/>10.0.2.0/24]
    HOST[Host-only Network<br/>192.168.56.0/24]

    K[Kali Linux<br/>192.168.56.7]
    APP[Application Server<br/>192.168.56.10]
    DB[Database Server<br/>192.168.56.20]

    Internet --- NAT
    NAT --- K
    NAT --- APP
    NAT --- DB

    K --- HOST
    APP --- HOST
    DB --- HOST

    APP -->|PostgreSQL TCP/5432| DB
    K -->|Administrative SSH| APP
    K -->|Administrative SSH| DB
```

*Note: The diagram represents the intended logical architecture. Firewall policies determine which connections are actually permitted.*

## 4. IP Address Allocation

| Machine | Network | IP Address |
|---|---|---|
| Kali Linux | Host-only | `192.168.56.7` |
| Application Server | Host-only | `192.168.56.10` |
| Database Server | Host-only | `192.168.56.20` |

The NAT interfaces use addresses assigned by VirtualBox DHCP.

## 5. Interface Naming

Linux interface names are not guaranteed to be identical across virtual machines.

Current interface mapping:

| Machine | `eth0` | `eth1` |
|---|---|---|
| Kali Linux | Host-only | NAT |
| Application Server | NAT | Host-only |
| Database Server | NAT | Host-only |

Network identification should be based on IP addresses, routing information, and VirtualBox adapter configuration rather than interface names alone.

## 6. Intended Security Boundaries

The architecture follows these access-control principles:

- Administrative SSH access should originate from the Kali management machine.
- PostgreSQL should accept remote connections only from the Application Server.
- The Database Server should not expose PostgreSQL to unrelated network hosts.
- Firewall policies should explicitly permit required traffic and deny other unsolicited inbound connections.

These policies must be validated through connectivity and firewall tests.

## 7. Design Rationale

Separating NAT and Host-only connectivity provides a distinction between external connectivity and internal server communication.

Separating the application and database roles also creates an opportunity to enforce network-level access restrictions between service layers.

This design provides a small-scale environment for studying infrastructure hardening, network segmentation, and access-control validation.
