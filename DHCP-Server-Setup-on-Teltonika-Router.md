# DHCP Server Setup on Teltonika Router

**Goal:** Provide IPs to LAN clients with proper DNS and lease time.

## Enable DHCP
- **Network → LAN → DHCP Server**  
  - Start: `192.168.1.100`  
  - Limit: `100` (gives .100–.199)  
  - Lease time: `12h`  
  - DNS servers: `1.1.1.1, 8.8.8.8`  
  - Save  
  _Screenshot: DHCP server block_

## Reservations
- Add static leases for printers/servers as in the static guide.

## Verify
- On a client: `ipconfig /renew` (Windows) or `sudo dhclient -r && sudo dhclient` (Linux).
- Check **Status → DHCP Leases**.
