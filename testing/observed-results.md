# Security Validation - Observed Results

## 1. Assessment Information

| Field | Value |
|---|---|
| Environment | VirtualBox Homelab |
| Management Host | Kali Linux |
| Application Server | Linux |
| Database Server | Linux |
| Assessment Type | Infrastructure Security Validation |
| Status | In Progress |

## 2. Network Validation

### TEST-NET-01: Route Verification

**Objective:** Verify that Kali uses the Host-only interface to reach the Database Server.

Command:

```bash
ip route get 192.168.56.20
```

Observed output:

```text
192.168.56.20 dev eth0 src 192.168.56.7 uid 1000
```

**Result:** PASS

The kernel selects `eth0` and source address `192.168.56.7` for communication with the Database Server.

## 3. SSH Service Validation

### TEST-SSH-01: Service Status

**Objective:** Verify that the SSH daemon is running.

Command:

```bash
sudo systemctl status ssh
```

**Observed result:** `active (running)`

**Result:** PASS

### TEST-SSH-02: Listening Interfaces

**Objective:** Inspect the SSH listening sockets.

Command:

```bash
sudo ss -lntp | grep ':22'
```

Observed output:

```text
LISTEN 0 128 0.0.0.0:22 0.0.0.0:*
LISTEN 0 128 [::]:22 [::]:*
```

**Result:** PASS

The SSH daemon listens on all IPv4 and IPv6 interfaces.

Note: This confirms service binding, not successful authentication or firewall enforcement.

### TEST-SSH-03: Authorized Key Authentication

**Objective:** Verify SSH access using the designated ED25519 private key.

Command:

```bash
ssh -i ~/.ssh/startup_infra_ed25519 infraadmin@192.168.56.20
```

**Observed result:** An authenticated SSH session was successfully established.

**Result:** PASS

The initial connection attempt without specifying the identity file failed with public-key authentication denial. Specifying the correct private key resolved the issue.

## 4. Firewall Inspection

### TEST-FW-01: nftables Ruleset Inspection

**Objective:** Inspect the active Database Server firewall rules.

Command:

```bash
sudo nft list ruleset
```

**Observed configuration:**

- Input chain default policy: DROP
- Loopback traffic: ACCEPT
- Established and related connections: ACCEPT
- SSH from `192.168.56.7`: ACCEPT
- PostgreSQL from `192.168.56.10`: ACCEPT
- IPv4 ICMP: ACCEPT
- IPv6 ICMP: ACCEPT

**Result:** CONFIGURATION OBSERVED

Note: Unauthorized-source blocking has not yet been independently validated.

## 5. TCP Connectivity Validation

### TEST-NET-02: SSH TCP Handshake

**Objective:** Verify TCP connectivity from Kali to the Database Server SSH service.

Command:

```bash
nc -vz -w 3 192.168.56.20 22
```

Packet capture was performed on the Database Server:

```bash
sudo tcpdump -ni eth1 'tcp port 22'
```

**Observed evidence:**

- Kali sent a TCP SYN packet.
- The Database Server replied with SYN-ACK.
- Kali completed the handshake with ACK.
- The Database Server returned an OpenSSH protocol banner.

**Result:** PASS

TCP connectivity and SSH service responsiveness were confirmed.

## 6. Pending Tests

The following tests have not yet been completed:

- Unauthorized SSH access from another controlled host.
- PostgreSQL access from the Application Server.
- PostgreSQL access from an unauthorized host.
- Verification of PostgreSQL authentication rules.
- App Server firewall validation.
- Firewall persistence after reboot.

## 7. Conclusion

Initial validation confirms that the Kali management host can reach the Database Server through the Host-only network and establish an authenticated SSH session using the designated ED25519 key.

The Database Server firewall configuration has also been inspected.

Further testing is required to verify unauthorized access restrictions and PostgreSQL access controls.
