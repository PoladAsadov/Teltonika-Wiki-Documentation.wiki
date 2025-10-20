# Troubleshooting LTE Connectivity

## Checklist
- SIM inserted, PIN disabled or entered
- APN correct; network type Auto/4G
- Antennas firmly connected; signal ≥ -90 dBm is ideal

## Status & Logs
- **Status → Mobile** (RSRP/RSRQ/SINR) — 
<img width="861" height="223" alt="image" src="https://github.com/user-attachments/assets/435dbae9-9e00-499a-946a-7e5f90a7e99d" />

- **Status → System Logs** — filter for `mobile` — 
<img width="1143" height="542" alt="image" src="https://github.com/user-attachments/assets/9527a928-5e12-47e9-b0d3-b540ab7eb9b0" />


## Common Fixes
- Reboot modem module (**Services → Mobile → Restart Modem**)
- Force band/technology, test different bands
- Move router for better signal; try external antenna
- Confirm plan active with ISP

## Escalation Data to Collect
- Screenshot of Mobile status
- Operator, APN, SIM ICCID (mask last digits)
- RSRP/RSRQ/SINR values, bands, cell ID
