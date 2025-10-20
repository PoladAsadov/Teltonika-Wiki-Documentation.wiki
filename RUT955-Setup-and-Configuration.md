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

   _Screenshot: <img width="1137" height="387" alt="firstlogin" src="https://github.com/user-attachments/assets/b20f6cf0-f091-4eab-83b6-a93860be92a1" />



## 2) Internet Connectivity
### 2.1 Mobile (SIM)
- **Network → Mobile**  
  - APN: `<your-APN>`  
  - Authentication: PAP/CHAP as required  
  - Save & Apply  
  _Screenshot: <img width="1366" height="442" alt="APNdatabaseentryconfiguration" src="https://github.com/user-attachments/assets/b5fc02d1-d4cb-4889-8745-3290ee18a0a9" />

### 2.2 WAN (Ethernet)
- **Network → WAN**  
  - Type: DHCP (or Static if given)  
  - Save & Apply  
  _Screenshot: 
<img width="1417" height="215" alt="image" src="https://github.com/user-attachments/assets/6bf699c9-347e-47e3-9f4a-d044586c1113" />


## 3) Failover
- **Network → Failover**  
  - Primary: WAN  
  - Backup: Mobile  
  - Health check: Ping `8.8.8.8` every 5s, 3 fails → switch  
  - Save & Apply  
  _Screenshot: 
<img width="1117" height="777" alt="image" src="https://github.com/user-attachments/assets/4cf3549e-e68d-4e45-80ab-379907001dbf" />


## 4) Time & NTP
- **System → Administration → Time**  
  - Timezone: Europe/Vilnius  
  - NTP servers: pool.ntp.org  
  - Save  
  _Screenshot: 
<img width="1147" height="652" alt="image" src="https://github.com/user-attachments/assets/f9fb5786-e54e-4a9c-be9a-51af03ebe4d6" />


## 5) Secure Management
- **System → Administration → Access Control**  
  - Disable HTTP; enable HTTPS  
  - Change WebUI port (optional)  
  - Create a non-default user  
  - Save  
  _Screenshot: <img width="1070" height="648" alt="image" src="https://github.com/user-attachments/assets/8d2b141d-12e7-4754-b23b-91b69a4d0735" />

## 6) Verify
- Ping from **Status → Troubleshoot → Ping** to `8.8.8.8`.
- Disconnect WAN cable → confirm LTE takes over (Status shows Mobile as active).

## Notes
- Firmware info: **System → Firmware** → check for updates before configuring.
- Back up config: **System → Backup**.

## References
- My lab observations + vendor public docs (rewritten).
