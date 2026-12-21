# Database Server - nftables example configuration
#
# Purpose:
# Restrict inbound traffic to explicitly authorized sources.
#
# Host-only network:
# Kali:        192.168.56.7
# App Server:  192.168.56.10
# DB Server:   192.168.56.20

table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;

        # Allow loopback traffic
        iifname "lo" accept

        # Allow established and related connections
        ct state established,related accept

        # Allow SSH from Kali management host
        ip saddr 192.168.56.7 tcp dport 22 accept

        # Allow PostgreSQL from Application Server
        ip saddr 192.168.56.10 tcp dport 5432 accept

        # Allow IPv4 ICMP
        ip protocol icmp accept

        # Allow IPv6 ICMP
        meta l4proto ipv6-icmp accept
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
