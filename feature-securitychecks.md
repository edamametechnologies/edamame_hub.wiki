
Security Checks
===============




* [🔐 Security Checks](#-security-checks)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Security Checks Catalog](#1--security-checks-catalog)
		* [2. 🔧 Security Check Detail](#2--security-check-detail)
	* [📋 Contents](#-contents)

---

![Feature: securitychecks](https://img.shields.io/badge/Feature%3A%20securitychecks-blue)

# 🔐 Security Checks


> **Overview**
> Browse the catalog of security checks and benchmarks evaluated across all devices. Filter by OS type, view pass rates, severity levels, and compliance framework tags. Drill into individual checks to see which devices pass or fail.

## ⚙️ Sub-Features


### 1. 🔧 Security Checks Catalog


**Description:**
OS type filter (macOS, Windows, Linux, iOS, Android) with a DataTableV2 showing Metric name, Compatible OS types (icons), Severity (color-coded badge), Pass Rate (horizontal bar: green >=80%, orange 50-79%, red <50%), Dimension, and Tags. Server-side pagination, search, and sorting.


---

<div align="center">

![Security Checks Catalog](https://github.com/edamametechnologies/edamame_hub/wiki/images/09_securitychecks_list.png)

*Screenshot of Security Checks Catalog*

</div>

---


---

### 2. 🔧 Security Check Detail


**Description:**
Check info card with description, severity badge, and pass rate bar. Two MetricListCards side by side: Failed Devices (red accent, showing OS icon, username, device ID, score) and Passed Devices (green accent). Click any device row to navigate to device detail.

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
