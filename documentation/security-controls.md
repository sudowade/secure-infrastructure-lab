# Security Controls

## 1. Overview

This document describes the security controls implemented or planned for the multi-server infrastructure lab.

The primary objective is to restrict network access between systems according to their operational roles and minimize unnecessary exposure.

## 2. Network Segmentation

The environment separates external connectivity from internal laboratory communication.

- NAT interfaces provide outbound connectivity.
- Host-only interfaces provide private communication between laboratory systems.
- Administrative and service traffic is intended to use the Host-only network.

## 3. Firewall Policy

The Database Server uses nftables to control inbound traffic.

The current input chain has a default DROP policy.

The configured rules include:

| Traffic | Policy | Purpose |
|---|---|---|
| Loopback | Allow | Local system communication |
| Established/related | Allow | Permit existing connections |
| Kali (`192.168.56.7`) → TCP/22 | Allow | Administrative SSH |
| App Server (`192.168.56.10`) → TCP/5432 | Allow | PostgreSQL access |
| IPv4 ICMP | Allow | Network diagnostics |
| IPv6 ICMP | Allow | IPv6 network diagnostics |
| Other inbound traffic | Drop | Reduce unsolicited access |

### Current nftables Configuration

The following rules represent the observed Database Server input policy:

```nft
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;

        iifname "lo" accept
        ct state established,related accept

        ip saddr 192.168.56.7 tcp dport 22 accept
        ip saddr 192.168.56.10 tcp dport 5432 accept

        ip protocol icmp accept
        meta l4proto ipv6-icmp accept
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

## 4. SSH Access Control

SSH administrative access is restricted through the Database Server firewall.

The intended administrative source is the Kali Linux management machine (`192.168.56.7`).

The administration key is an ED25519 key stored separately from the server's authorized public key.

SSH access is validated using key-based authentication.

## 5. Database Access Control

PostgreSQL listens on the Database Server's internal address.

Remote database access is intended to be limited to the Application Server (`192.168.56.10`).

The firewall permits TCP port `5432` from this source.

PostgreSQL authentication is configured separately through `pg_hba.conf`.

## 6. Least Privilege

The lab follows the principle of least privilege:

- Administrative access is restricted to the designated management host.
- Database access is restricted to the application layer.
- Unnecessary inbound traffic is denied by default.

## 7. Validation

Configured controls must be verified through practical testing.

Planned validation includes:

- SSH connectivity from the authorized management host.
- SSH connectivity attempts from unauthorized hosts.
- PostgreSQL connectivity from the Application Server.
- PostgreSQL connectivity attempts from unauthorized hosts.
- Inspection of firewall rules and listening services.

## 8. Status

This document records the observed Database Server firewall policy and the intended access-control design.

Additional validation results will be documented as testing is completed.
