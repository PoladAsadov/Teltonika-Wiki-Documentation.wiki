# Troubleshooting LTE Connectivity

## Checklist
- SIM inserted, PIN disabled or entered
- APN correct; network type Auto/4G
- Antennas firmly connected; signal ≥ -90 dBm is ideal

## Status & Logs
- **Status → Mobile** (RSRP/RSRQ/SINR) — _Screenshot_
- **Status → System Logs** — filter for `mobile` — _Screenshot_

## Common Fixes
- Reboot modem module (**Services → Mobile → Restart Modem**)
- Force band/technology, test different bands
- Move router for better signal; try external antenna
- Confirm plan active with ISP

## Escalation Data to Collect
- Screenshot of Mobile status
- Operator, APN, SIM ICCID (mask last digits)
- RSRP/RSRQ/SINR values, bands, cell ID
