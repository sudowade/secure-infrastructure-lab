# Network Configuration

## 1. Overview

The lab uses two VirtualBox network adapter types:

- **NAT:** Provides outbound connectivity for individual virtual machines.
- **Host-only:** Provides private communication between the laboratory machines.

These networks serve different purposes and are treated as separate network interfaces.

## 2. Interface Mapping

Interface names differ between the Kali administration machine and the server machines.

| Machine | Interface | Network Type | Purpose |
|---|---|---|---|
| Kali Linux | eth0 | Host-only | Internal management and testing |
| Kali Linux | eth1 | NAT | Outbound connectivity |
| Application Server | eth0 | NAT | Outbound connectivity |
| Application Server | eth1 | Host-only | Internal communication |
| Database Server | eth0 | NAT | Outbound connectivity |
| Database Server | eth1 | Host-only | Internal communication |

## 3. Host-only IP Address Allocation

| Machine | Host-only IP |
|---|---|
| Kali Linux | `192.168.56.7` |
| Application Server | `192.168.56.10` |
| Database Server | `192.168.56.20` |

Subnet: `192.168.56.0/24`

The Host-only network is used for administrative access and application-to-database communication.

## 4. Network Verification

The following commands are used to inspect interface configuration and routing.

### Display interface addresses

```bash
ip -br addr
```

### Display routing table

```bash
ip route
```

### Check the route to the database server

```bash
ip route get 192.168.56.20
```

The expected route should use the Host-only interface.

### Test internal connectivity

From Kali Linux:

```bash
ping -c 4 192.168.56.10
ping -c 4 192.168.56.20
```

## 5. Security Considerations

- Internal administrative traffic should use the Host-only network.
- NAT connectivity should not be confused with internal service authorization.
- Interface names must be verified on each machine.
- Routing and firewall rules must be reviewed together.
- Network reachability alone does not prove that a service is authorized or securely exposed.

## 6. Validation Status

Network configuration and connectivity should be verified against the current state of each virtual machine.

Actual command output and test results will be added as evidence.
