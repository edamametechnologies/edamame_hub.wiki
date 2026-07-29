
Policies
========




* [🔐 Policies](#-policies)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Policies List](#1--policies-list)
		* [2. 🔧 Conditional Access Rules](#2--conditional-access-rules)
		* [3. 🔧 Device Policy Compliance](#3--device-policy-compliance)
	* [📚 Workflows](#-workflows)
	* [📋 Contents](#-contents)

---

![Feature: policies](https://img.shields.io/badge/Feature%3A%20policies-blue)

# 🔐 Policies


> **Overview**
> Define and manage access control policies with conditional access rules, integration triggers, and a device-centric compliance view. Policies can be based on minimum scores, security checks, compliance tags, or group membership.

## ⚙️ Sub-Features


### 1. 🔧 Policies List


**Description:**
Three-tab view (Policies, Conditional Access, Devices). The Policies tab lists policies as cards with compliant and non-compliant device counts and the bound integration; the header offers Create Policy and Link Conditional Access, plus a link to the Access Control wiki.


---

<div align="center">

![Policies List](https://github.com/edamametechnologies/edamame_hub/wiki/images/08_policies_list.png)

*Screenshot of Policies List*

</div>

---


---

### 2. 🔧 Conditional Access Rules


**Description:**
Tab showing conditional access rules with associated triggers for integration enforcement (GitHub, Azure, Google, GitLab, Fortigate, NetBird, Tailscale, Netskope, Custom). For Netskope, EDAMAME applies or removes a device tag from the device's policy result; the customer's Netskope Device Classification and Real-time Policy enforce access.


---

<div align="center">

![Conditional Access Rules](https://github.com/edamametechnologies/edamame_hub/wiki/images/08_policies_conditional_access.png)

*Screenshot of Conditional Access Rules*

</div>

---


---

### 3. 🔧 Device Policy Compliance


**Description:**
Device-centric view showing all devices with one dynamic column per policy displaying Compliant/Non-compliant badges. Offline device rows are subtly highlighted, non-compliant badges show violation reasons on hover, and CI/CD devices are excluded.


---

<div align="center">

![Device Policy Compliance](https://github.com/edamametechnologies/edamame_hub/wiki/images/08_policies_devices.png)

*Screenshot of Device Policy Compliance*

</div>

---

## 📚 Workflows


- [Create a policy](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-create_policy)
- [Set up conditional access](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-setup_conditional_access)

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
