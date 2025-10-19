# RUT955 Setup and Configuration

**Goal:** Bring a RUT955 online with WAN failover (Mobile backup), secure admin, and time sync.

## Prerequisites
- RUT955 (factory reset), SIM with data, Ethernet to PC
- Default login (printed on device label)
- Access to router WebUI (192.168.1.1 by default)

## 1) First Login & Password Change
1. Connect PC → LAN.
2. Open `http://192.168.1.1`.
3. Login with default credentials.
4. On first screen, set a strong admin password.  
   _Screenshot: first-login page_

## 2) Internet Connectivity
### 2.1 Mobile (SIM)
- **Network → Mobile**  
  - APN: `<your-APN>`  
  - Authentication: PAP/CHAP as required  
  - Save & Apply  
  _Screenshot: Mobile APN settings_

### 2.2 WAN (Ethernet)
- **Network → WAN**  
  - Type: DHCP (or Static if given)  
  - Save & Apply  
  _Screenshot: WAN settings_

## 3) Failover
- **Network → Failover**  
  - Primary: WAN  
  - Backup: Mobile  
  - Health check: Ping `8.8.8.8` every 5s, 3 fails → switch  
  - Save & Apply  
  _Screenshot: Failover table_

## 4) Time & NTP
- **System → Administration → Time**  
  - Timezone: Europe/Vilnius  
  - NTP servers: pool.ntp.org  
  - Save  
  _Screenshot: Time settings_

## 5) Secure Management
- **System → Administration → Access Control**  
  - Disable HTTP; enable HTTPS  
  - Change WebUI port (optional)  
  - Create a non-default user  
  - Save  
  _Screenshot: Access control_

## 6) Verify
- Ping from **Status → Troubleshoot → Ping** to `8.8.8.8`.
- Disconnect WAN cable → confirm LTE takes over (Status shows Mobile as active).

## Notes
- Firmware info: **System → Firmware** → check for updates before configuring.
- Back up config: **System → Backup**.

## References
- My lab observations + vendor public docs (rewritten).
