# SSH Hardening

## Objective

Document the SSH security configuration used for administrative access to the lab servers.

The goal is to restrict administrative access to trusted management systems and use SSH public key authentication.

## SSH Access Design

- SSH administrative access is intended to originate from the Kali management machine.
- The management machine uses the host-only network.
- SSH access uses a dedicated Ed25519 key pair.
- The private key remains on the Kali management machine.
- The corresponding public key is stored in the server user's `authorized_keys` file.

## Key-Based Authentication

The administrative SSH key is stored on Kali:

```text
~/.ssh/startup_infra_ed25519
```

The public key is installed on the DB Server for the `infraadmin` account.

SSH access was successfully tested with:

```bash
ssh -i ~/.ssh/startup_infra_ed25519 infraadmin@192.168.56.20
```

## SSH Configuration Notes

The DB Server SSH service was observed to be active.

The SSH daemon was listening on all interfaces:

```text
0.0.0.0:22
[::]:22
```

Network-level access restrictions are intended to be enforced through nftables.

Listening on all interfaces does not automatically mean that every source can establish an SSH connection. Firewall rules determine which incoming connections are permitted.

## Verification Status

| Check | Status |
|---|---|
| SSH service active on DB Server | Verified |
| SSH public key authentication | Verified |
| Dedicated administrative key | Verified |
| SSH restricted to management IP | Not yet validated |
| Password authentication disabled | Not yet validated |
| SSH configuration persistence | Not yet validated |

## Important Notes

This document records the observed configuration and verification status.

Unverified hardening settings must not be considered successfully implemented.
