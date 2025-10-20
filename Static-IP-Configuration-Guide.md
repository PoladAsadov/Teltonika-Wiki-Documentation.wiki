# Static IP Configuration Guide

**Goal:** Assign a static WAN IP and a fixed LAN IP for a server.

## Static WAN
1. **Network → WAN → Edit**
2. Protocol: **Static**
3. IP / Mask / Gateway / DNS: enter from ISP
4. Save & Apply  
_Screenshot: 
<img width="1290" height="462" alt="image" src="https://github.com/user-attachments/assets/b1c59b33-9fc1-4828-b1fb-be871e07b058" />


## Static DHCP Lease (Server on LAN)
1. **Network → LAN → DHCP Static Leases → Add**
2. MAC Address: `AA:BB:CC:DD:EE:FF`
3. IP: `192.168.1.50`
4. Hostname: `local-server`
5. Save & Apply  
_Screenshot: 
<img width="620" height="655" alt="image" src="https://github.com/user-attachments/assets/1f45f045-ada7-4687-8335-c11bc1a00789" />


## Port Forward (optional)
1. **Firewall → Port Forwarding → Add**
2. WAN Port: `443` → LAN IP `192.168.1.50`, Port `443`, TCP
3. Save & Apply  
_Screenshot: 
<img width="488" height="302" alt="image" src="https://github.com/user-attachments/assets/5935f9f8-5371-4a11-88a3-67d58152b502" />


## Test
- From outside network: `curl -I https://<your-wan-ip>` (or use canyouseeme.org).
