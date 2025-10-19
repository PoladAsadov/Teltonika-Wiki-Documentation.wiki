# Static IP Configuration Guide

**Goal:** Assign a static WAN IP and a fixed LAN IP for a server.

## Static WAN
1. **Network → WAN → Edit**
2. Protocol: **Static**
3. IP / Mask / Gateway / DNS: enter from ISP
4. Save & Apply  
_Screenshot: Static WAN form_

## Static DHCP Lease (Server on LAN)
1. **Network → LAN → DHCP Static Leases → Add**
2. MAC Address: `AA:BB:CC:DD:EE:FF`
3. IP: `192.168.1.50`
4. Hostname: `local-server`
5. Save & Apply  
_Screenshot: Static lease dialog_

## Port Forward (optional)
1. **Firewall → Port Forwarding → Add**
2. WAN Port: `443` → LAN IP `192.168.1.50`, Port `443`, TCP
3. Save & Apply  
_Screenshot: Port forward rule_

## Test
- From outside network: `curl -I https://<your-wan-ip>` (or use canyouseeme.org).
