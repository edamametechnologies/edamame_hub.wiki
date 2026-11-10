
Endpoints
=========




* [🔐 Endpoints](#-endpoints)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Workstations Inventory](#1--workstations-inventory)
		* [2. 🔧 Device Detail](#2--device-detail)
		* [3. 🔧 CI/CD Inventory](#3--cicd-inventory)
	* [📚 Workflows](#-workflows)
	* [📋 Contents](#-contents)

---

![Feature: inventory](https://img.shields.io/badge/Feature%3A%20inventory-blue)

# 🔐 Endpoints


> **Overview**
> Browse and manage all monitored endpoints. Workstations and CI/CD runners each have their own view with an evolution chart, OS filters, an all/live toggle, search, and sorting. Drill into a device for its security score, threat analysis, and policy compliance.

## ⚙️ Sub-Features


### 1. 🔧 Workstations Inventory


**Description:**
The Workstations endpoint table: an evolution chart and a paginated, searchable, sortable device table with an All/Live toggle. Columns include online indicator, OS, username, score, device ID, IP, IPv6, and last seen.


---

<div align="center">

![Workstations Inventory](https://github.com/edamametechnologies/edamame_hub/wiki/images/05_inventory_list.png)

*Screenshot of Workstations Inventory*

</div>

---


---

### 2. 🔧 Device Detail


**Description:**
Comprehensive device view: header (OS, IP, version, city, country, 5-dimension score breakdown), failed and passed security checks as scrollable lists, policy compliance with violation reasons, an event timeline, a security score line chart, and an event score scatter plot. The AI posture card is where an administrator reads one device's agents and accepts a specific cause without leaving the device. The Managed configuration card tells whether the device's EDAMAME app answered the current version of its configuration and follows it.

#### 📝 UI Elements & Data


- **5-Dimension Security Score**
  - Security score broken down into Credentials, Network, System Services, System Integrity, and Applications dimensions.

- **Security Checks - Passed and Failed**
  - Two scrollable cards showing failed checks (active threats, red) and passed checks (green) with click-to-navigate to security check details.


---

### 3. 🔧 CI/CD Inventory


**Description:**
Same layout as the Workstations inventory but filtered for CI/CD pipeline runners, with a CI/CD evolution chart and an All CI/CD / Live CI/CD toggle.


---

<div align="center">

![CI/CD Inventory](https://github.com/edamametechnologies/edamame_hub/wiki/images/05_inventory_cicd.png)

*Screenshot of CI/CD Inventory*

</div>

---

## 📚 Workflows


- [Investigate an endpoint](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-investigate_device)

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
