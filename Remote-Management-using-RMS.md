# Remote Management using RMS

**Goal:** Register router to RMS, enable secure remote access without public IP.

## Steps
1. Create RMS account (vendor portal).
2. **Services → RMS** on router  
   - Toggle: **Enable**  
   - Enter RMS credentials / device code  
   - Save & Apply  
   _Screenshot: 
<img width="566" height="301" alt="image" src="https://github.com/user-attachments/assets/03114fb6-dfbb-4652-9062-f4b34cf4abf9" />


3. In RMS dashboard: verify device online.
4. Use **Remote HTTP/SSH** features to open WebUI/CLI tunnels from RMS.

## Security
- Keep strong router password + 2FA in RMS.
- Remove device from RMS when decommissioned.

## Troubleshooting
- If not connecting, check system time and outbound firewall.
