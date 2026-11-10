
Settings
========




* [🔐 Settings](#-settings)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Members Management](#1--members-management)
		* [2. 🔧 Billing & Plans](#2--billing--plans)
		* [3. 🔧 Integrations](#3--integrations)
		* [4. 🔧 Notification Preferences](#4--notification-preferences)
	* [📚 Workflows](#-workflows)
	* [📋 Contents](#-contents)

---

![Feature: settings](https://img.shields.io/badge/Feature%3A%20settings-blue)

# 🔐 Settings


> **Overview**
> Workspace administration across four tabs: Members (invite, manage roles, remove), Billing and plans (subscription, upgrade/downgrade), Integrations (connect Vanta and GitHub), and Notifications (configure alert channels and thresholds). Netskope is a shipped conditional-access trigger configured from Policies rather than this Integrations tab.

## ⚙️ Sub-Features


### 1. 🔧 Members Management


**Description:**
Invite members by email (with a role dropdown), manage Team Members and Pending Invitations in sub-tabs, start a guided tutorial, and delete the workspace from the Danger Zone. Invitations currently require the invitee to already have an account.


---

<div align="center">

![Members Management](https://github.com/edamametechnologies/edamame_hub/wiki/images/12_settings_members.png)

*Screenshot of Members Management*

</div>

---


---

### 2. 🔧 Billing & Plans


**Description:**
Shows the current plan with a manage action, a monthly/yearly billing toggle (yearly saves 20%), and Free, Business, and Enterprise plan cards with pricing, user/device limits, history retention, and support tiers. On the Enterprise plan, it also shows the AI Assistant usage per person: each member who joined with their PIN and whose managed configuration turns Protection on gets an EDAMAME Portal account once their EDAMAME app accepts it; devices enrolled from an MDM do not get one. Usage is counted in tokens; what people ask the AI is never shown.


---

<div align="center">

![Billing & Plans](https://github.com/edamametechnologies/edamame_hub/wiki/images/12_settings_billing.png)

*Screenshot of Billing & Plans*

</div>

---


---

### 3. 🔧 Integrations


**Description:**
A table of Settings integrations (Vanta, GitHub) with description and a Connected/Not Connected status, plus a Connect action. Once GitHub is connected, audit actions (with a lookback selector) become available. Netskope is configured separately as a conditional-access trigger under Policies: EDAMAME manages the device tag, while the customer's Netskope policy enforces access.


---

<div align="center">

![Integrations](https://github.com/edamametechnologies/edamame_hub/wiki/images/12_settings_integrations.png)

*Screenshot of Integrations*

</div>

---


---

### 4. 🔧 Notification Preferences


**Description:**
Two notification groups - Identity and Licensing (New user, New device, Workspace user limit, Conditional access error) and Score and Compliance (security score spikes, compliance ratio spikes, engagement events). Each row toggles the notification center, adds email and phone recipients, and sets thresholds; a Save button persists all changes.


---

<div align="center">

![Notification Preferences](https://github.com/edamametechnologies/edamame_hub/wiki/images/12_settings_notifications.png)

*Screenshot of Notification Preferences*

</div>

---

## 📚 Workflows


- [Manage dashboard team members](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-manage_team_members)
- [Connect an integration](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-connect_integration)
- [Review billing and plans](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-manage_billing)
- [Configure notification preferences](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-configure_notifications)

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
