
Run a GitHub organization audit
===============================

---

![Workflow](https://img.shields.io/badge/Workflow-run_github_audit-purple)

# 📚 Run a GitHub organization audit


> **Overview**
> Step-by-step guide to running a GitHub organization audit from Settings > Integrations. The audit analyzes GitHub events for security-relevant activity (boundary changes, PAT usage, trust modifications, membership changes, git operations). In the demo workspace the GitHub connection and audit are simulated, so this walkthrough runs the full flow end-to-end safely.

➡️ [View the related feature](https://github.com/edamametechnologies/edamame_hub/wiki/feature-audit)

## 🪜 Steps


### 1. Open Settings > Integrations


Open Settings and select the Integrations tab. You will see a table of available integrations, including GitHub ('Audit your GitHub organization activity and security events.') with a 'Connect' button (highlighted).


---

<div align="center">

![Open Settings > Integrations](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_run_github_audit_01_open_integrations.png)

*Step 1: Open Settings > Integrations*

</div>

---

### 2. Connect GitHub


Click 'Connect' on the GitHub row. In production this opens GitHub's app authorization; in the demo workspace clicking Connect instantly connects GitHub (no GitHub login required). Once connected, an 'Audit' button (highlighted) appears on the GitHub row.


---

<div align="center">

![Connect GitHub](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_run_github_audit_02_connect_github.png)

*Step 2: Connect GitHub*

</div>

---

### 3. Open the Audit menu and start


Click the 'Audit' button on the GitHub row to open the popover, pick a lookback window (7, 30, 90, or 180 days), then click 'Start audit' (highlighted). The audit runs and opens the results page.


---

<div align="center">

![Open the Audit menu and start](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_run_github_audit_03_start_audit.png)

*Step 3: Open the Audit menu and start*

</div>

---

### 4. Review the audit results


The audit results page shows an overall audit score, stat cards (Total/Human/Non-Human events, Unique Actors, Unique IPs), a severity distribution, top actors and IPs, an activity map, category filter pills, and a full events table. You can return to it any time via 'View last audit' on the GitHub row.


---

<div align="center">

![Review the audit results](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_run_github_audit_04_view_audit_results.png)

*Step 4: Review the audit results*

</div>

---

---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from workflow definitions.*
