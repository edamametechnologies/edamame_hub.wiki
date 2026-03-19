
Endpoints
=========




* [🔐 Endpoints](#-endpoints)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Device Inventory](#1--device-inventory)
		* [2. 🔧 Device Detail](#2--device-detail)
		* [3. 🔧 CI/CD Inventory](#3--cicd-inventory)
	* [📋 Contents](#-contents)

---

![Feature: inventory](https://img.shields.io/badge/Feature%3A%20inventory-blue)

# 🔐 Endpoints


> **Overview**
> Browse and manage all monitored endpoints (workstations and CI/CD runners). View device evolution over time, filter by OS, toggle between all and live devices, and drill into individual device details with security scores, threat analysis, and policy compliance.

## ⚙️ Sub-Features


### 1. 🔧 Device Inventory


**Description:**
An endpoint evolution line chart followed by a paginated device table with toggle (All Endpoints / Live Endpoints), search, OS filters, and sorting. Columns include online indicator, username, device ID, OS icon, score, IP, last seen, country, and city.


---

<div align="center">

![Device Inventory](https://github.com/edamametechnologies/edamame_hub/wiki/images/05_inventory_list.png)

*Screenshot of Device Inventory*

</div>

---


---

### 2. 🔧 Device Detail


**Description:**
Comprehensive device view with header (OS, IP, version, city, country, score breakdown across 5 dimensions), failed and passed security checks as scrollable lists, policy compliance status with violation reasons, event history timeline, security score line chart, and event score scatter plot.

#### 📝 UI Elements & Data


- **5-Dimension Security Score**
  - Security score broken down into Credentials, Network, System Services, System Integrity, and Applications dimensions.

- **Security Checks – Passed and Failed**
  - Two scrollable MetricListCards showing failed checks (active threats in red) and passed checks (inactive threats in green) with click-to-navigate to security check details.


---

### 3. 🔧 CI/CD Inventory


**Description:**
Same layout as the workstation inventory but filtered for CI/CD pipeline runners. Shows CI/CD device evolution chart and a device table with All CI/CD / Live CI/CD toggle.


---

<div align="center">

![CI/CD Inventory](https://github.com/edamametechnologies/edamame_hub/wiki/images/05_inventory_cicd.png)

*Screenshot of CI/CD Inventory*

</div>

---

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
