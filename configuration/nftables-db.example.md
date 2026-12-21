# Database Server - nftables example configuration
#
# Purpose:
# Restrict inbound traffic to explicitly authorized sources.
#
# Host-only network:
# Kali:        192.168.56.7
# App Server:  192.168.56.10
# DB Server:   192.168.56.20

### Database Server - nftables Ruleset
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
