# homelab-resolver

Self-hosted recursive DNS resolver for the gingersoft homelab.

- Runs Unbound in a Docker container
- Lives on VLAN 70 with static IP 192.168.70.54
- Serves as the external recursion target for dnsdist
- No forwarders: full recursion to root DNS servers
- DNSSEC enabled, QNAME minimization enabled

