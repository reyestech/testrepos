






----

# BOXS

<table border="1" cellspacing="0" cellpadding="10" width="100%" style="table-layout:fixed;">
  <tr>
    <th align="left" width="50%">🔓 Before — Deliberately Vulnerable</th>
    <th align="left" width="50%">🔒 After — Secured &amp; Automated</th>
  </tr>
  <tr valign="top">
    <td>
      <div style="font-size:14px; line-height:1.25;">
<pre style="margin:0;">
       ┌──────────────────────────┐
       │ Microsoft Sentinel (SIEM)│
       │ + Log Analytics          │
       └───────────┬──────────────┘
                   │
     ┌─────────────┴─────────────┐
     │                           │
┌──────────────┐           ┌──────────────┐
│ NSG Flows    │           │ Defender     │
│ (malicious)  │           │ (posture)    │
└──────┬───────┘           └──────┬───────┘
       │                           │
 ┌─────▼─────┐               ┌─────▼─────┐
 │ Windows   │               │ Linux     │
 │ (RDP/SMB) │               │ (SSH)     │
 └─────┬─────┘               └─────┬─────┘
       │                           │
       ▼                           ▼
┌──────────────────────────────────────┐
│ Sentinel Correlation + Playbooks     │
│ KQL → Alerts → Response → Dashboards │
└──────────────────────────────────────┘
</pre>
      </div>
    </td>
    <td>
      <div style="font-size:14px; line-height:1.25;">
<pre style="margin:0;">
       ┌──────────────────────────┐
       │ Microsoft Sentinel (SIEM)│
       │ + Defender (NIST)        │
       └───────────┬──────────────┘
                   │
     ┌─────────────┴─────────────┐
     │                           │
┌──────────────┐           ┌──────────────┐
│ Azure FW     │           │ NSGs         │
│ (segment)    │           │ allow-list   │
└──────┬───────┘           └──────┬───────┘
       │                           │
 ┌─────▼─────┐               ┌─────▼─────┐
 │ Private   │               │ Sentinel   │
 │ Endpoints │               │ Agents AMA │
 │ (KV/SQL)  │               │ (Win+Linux)│
 └─────┬─────┘               └─────┬─────┘
       │                           │
       ▼                           ▼
┌──────────────────────────────────────┐
│ Sentinel Automation (Logic Apps/SOAR)│
│ Block IPs • Isolate • Notify • Enforce│
└──────────────────────────────────────┘
</pre>
      </div>
    </td>
  </tr>
</table>








---
---


---
---

### 🧠 Summary
| Phase | Objective | Key Outcome |
|:------|:-----------|:-------------|
| **Before** | Observe & baseline attacks | Captured brute-force and scanning activity from global IPs |
| **After** | Harden & automate | Achieved **100% reduction** in Sentinel incidents within 24h |


---

# 🧪 Methodology

> A structured **six-phase lifecycle** evolves the lab from *vulnerable → monitored → hardened*, ensuring measurable improvements in posture and detection accuracy.

| 🧭 **Phase** | 🎯 **Objective** | ⚙️ **Key Actions** |
|--------------|------------------|--------------------|
| **1️⃣ Exposure & Baseline** | Attract live attacks | Deploy public VMs and permissive NSGs to collect baseline telemetry. |
| **2️⃣ Integration & Logging** | Centralize visibility | Connect data sources (VMs, NSGs, Defender) to **Log Analytics** & **Sentinel**. |
| **3️⃣ Threat Monitoring (24h)** | Establish metrics | Capture failed logins, malicious flows, and scanning behavior. |
| **4️⃣ Detection & Response** | Automate containment | Build Sentinel rules & playbooks aligned with **NIST SP 800-61**. |
| **5️⃣ Security Hardening** | Reduce attack surface | Apply NSG lockdowns, patching, and private endpoints. |
| **6️⃣ Post-Hardening Validation** | Verify improvement | Re-run KQL queries and visualize "Before vs After" metrics. |


