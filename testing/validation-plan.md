# Security Validation Plan

## 1. Objective

This document defines the procedures used to validate the security controls implemented in the multi-server infrastructure lab.

The objective is to verify that authorized communication is permitted while unauthorized access is restricted.

## 2. Testing Scope

The validation covers:

- Network connectivity and routing
- SSH service exposure
- SSH key-based authentication
- Firewall access-control policies
- PostgreSQL network accessibility
- Database authentication and authorization

All tests are performed against systems owned and controlled by the author.

## 3. SSH Access Validation

### Test 1: SSH Service Availability

**Objective:** Verify that the SSH service is running and listening.

Command:

```bash
sudo systemctl status ssh
sudo ss -lntp | grep ':22'
```

Expected result:

- SSH service is active.
- SSH listens on the intended network interfaces.

### Test 2: Authorized SSH Access

**Objective:** Verify administrative access from the Kali management machine.

Command:

```bash
ssh -i ~/.ssh/startup_infra_ed25519 infraadmin@192.168.56.20
```

Expected result:

- TCP connection succeeds.
- Public-key authentication succeeds.
- An authenticated SSH session is established.

### Test 3: Unauthorized SSH Access

**Objective:** Verify that SSH access from an unauthorized source is blocked.

The test should originate from a controlled machine other than the designated Kali management host.

Expected result:

- The firewall blocks unauthorized inbound SSH connections.

## 4. Firewall Validation

**Objective:** Verify that the active nftables rules enforce the intended inbound access policy.

Command:

```bash
sudo nft list ruleset
```

Validation points:

- Input chain uses a default DROP policy.
- Established and related connections are accepted.
- SSH is permitted from the designated management IP.
- PostgreSQL is permitted from the application server IP.
- Other unsolicited inbound traffic is denied.

## 5. PostgreSQL Access Validation

### Test 1: Authorized Application Server Access

**Objective:** Verify that the Application Server can connect to PostgreSQL.

Command:

```bash
nc -vz -w 3 192.168.56.20 5432
```

Expected result:

- TCP connectivity to PostgreSQL succeeds from the Application Server.

### Test 2: Unauthorized Database Access

**Objective:** Verify that other hosts cannot establish unauthorized PostgreSQL connections.

Expected result:

- Connections from unauthorized source addresses are blocked by the firewall.

## 6. Evidence Collection

For each test, record:

- Test identifier
- Source machine
- Destination machine
- Command executed
- Actual output
- Expected result
- Observed result
- Final status

Sensitive information, private keys, credentials, and unrelated network details must not be included in published evidence.

## 7. Reporting

Test results will be documented separately from the test procedures.

A test must not be marked as passed until its actual result has been observed and recorded.
