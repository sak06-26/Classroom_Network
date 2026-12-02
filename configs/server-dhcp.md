# Server1 (Server-PT) settings

Configured in the Packet Tracer GUI, not the CLI.

## IP configuration (Desktop → IP Configuration → Static)

| Field           | Value          |
|-----------------|----------------|
| IPv4 address    | 192.168.30.10  |
| Subnet mask     | 255.255.255.0  |
| Default gateway | 192.168.30.1   |

## DHCP (Services → DHCP → Service: On)

| Pool name | Default gateway | DNS server    | Start IP      | Subnet mask   | Max users |
|-----------|-----------------|---------------|---------------|---------------|-----------|
| Students  | 192.168.10.1    | 192.168.30.10 | 192.168.10.10 | 255.255.255.0 | 50        |
| Teacher   | 192.168.20.1    | —             | 192.168.20.10 | 255.255.255.0 | default   |

The server is in a different VLAN from the clients, so DHCP broadcasts can't
reach it on their own. The router forwards them with `ip helper-address
192.168.30.10` on subinterfaces `.10` and `.20`.

The server picks the pool whose gateway matches the address the router puts in
the relayed request, so each pool's gateway must be the router's IP in that VLAN.
