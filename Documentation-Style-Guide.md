# Documentation Style Guide

This page defines how all Teltonika Wiki demo pages should be written and formatted to keep a consistent, professional look.

---

##  Writing Rules

- **Tone:** Clear, step-by-step, imperative voice (e.g., *Click*, *Select*, *Save*).
- **Structure:** Each page must include  
  1. **Goal** – short purpose of the procedure.  
  2. **Prerequisites** – devices, software, login info.  
  3. **Steps** – with bold UI paths (e.g., **Network → WAN → Edit**).  
  4. **Verification** – how to confirm success.  
  5. **Troubleshooting** – what to check if it fails.
- **Length:** Prefer concise bullet points. Avoid long paragraphs.
- **Visuals:**  
  - Include 2–4 relevant screenshots per guide.  
  - Mask serial numbers, SSIDs, or passwords before uploading.
- **Formatting:**  
  - Use `code blocks` for commands and `>` for tips or notes.  
  - Write IPs or UI terms in backticks: `192.168.1.1`, `LAN`, `WAN`.

---

##  Markdown Style

| Element | Example | Usage |
|----------|----------|-------|
| Heading | `## Step 1: Connect` | Break long procedures |
| Bold text | `**Network → WAN → Edit**` | UI paths |
| Inline code | `` `ping 8.8.8.8` `` | Commands |
| Tip block | `> Tip:` | Optional advice |

---

##  Privacy & Attribution

- All content rewritten from public Teltonika documentation in my own words.
- Screenshots come from personal lab or public examples.
- No confidential data included.

---

##  Commit Convention

Use descriptive commit messages when editing Wiki pages:


## 🧩 Commit Convention
Use descriptive commit messages when editing Wiki pages:

docs(RUT955): add APN and failover section
docs(LTE): update troubleshooting table
docs(style): update visual standards



---

_Maintained by: **Polad Asadov**_  
_Version: 1.0 (October 2025)_

