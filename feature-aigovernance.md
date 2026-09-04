
AI Governance
=============




* [🔐 AI Governance](#-ai-governance)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 AI Governance Overview](#1--ai-governance-overview)
		* [2. 🔧 AI Governance Devices](#2--ai-governance-devices)
		* [3. 🔧 AI Governance Inventory](#3--ai-governance-inventory)
		* [4. 🔧 AI Governance Allowlists](#4--ai-governance-allowlists)
	* [📋 Contents](#-contents)

---

![Feature: aigovernance](https://img.shields.io/badge/Feature%3A%20aigovernance-blue)

# 🔐 AI Governance


> **Overview**
> Govern the AI agents running across your fleet from the evidence the devices report: which agents exist, whether a governance harness confines them, which MCP servers they reach, and which conditions keep failing an AI posture check. Exceptions are granted per cause, never per check: accepting a condition on one agent leaves every other cause failing, a new condition on an accepted agent fails the check again, and raw statuses are never rewritten, so score history stays truthful. Allowlists can also restrict what is allowed to exist (agents, MCP servers) and expire.

## ⚙️ Sub-Features


### 1. 🔧 AI Governance Overview


**Description:**
Read the fleet's AI posture and triage it: find the recurring cause behind a check that fails on many devices, accept it once where it is expected, allow the agents and MCP servers you approve, and investigate the rest. The matrix answers, per device and per allowlist, whether the device fits that list -- a device is never marked against a list unrelated to its problem.


---

<div align="center">

![AI Governance Overview](https://github.com/edamametechnologies/edamame_hub/wiki/images/07b_aigovernance_overview.png)

*Screenshot of AI Governance Overview*

</div>

---


---

### 2. 🔧 AI Governance Devices


**Description:**
Read, per device and per allowlist, whether the device fits that list. Each column reports only what its own list says, so a device is never marked against a list unrelated to its problem; 'Needs attention' narrows the table to the devices with an open verdict.


---

<div align="center">

![AI Governance Devices](https://github.com/edamametechnologies/edamame_hub/wiki/images/07b_aigovernance_devices.png)

*Screenshot of AI Governance Devices*

</div>

---


---

### 3. 🔧 AI Governance Inventory


**Description:**
The fleet's AI bill of materials: what each inventoried agent carries (sandbox state, blast-radius amplifiers, MCP endpoints, critical subprocesses, reachable secret classes), which agents are observed versus merely installed, which governance harnesses confine them, and every external MCP service the agents can reach with its authentication state. The row answers what it would cost if this agent went rogue.


---

<div align="center">

![AI Governance Inventory](https://github.com/edamametechnologies/edamame_hub/wiki/images/07b_aigovernance_inventory.png)

*Screenshot of AI Governance Inventory*

</div>

---


---

### 4. 🔧 AI Governance Allowlists


**Description:**
Manage the domain-level AI governance allowlists, separate from the network exceptions in Policies. Write rules ahead of a rollout, scope them to a group or a device, give them an expiry, and tick 'Restrict what is allowed to exist' to turn an audit-only list into one that reports unlisted agents or MCP servers as not permitted.


---

<div align="center">

![AI Governance Allowlists](https://github.com/edamametechnologies/edamame_hub/wiki/images/07b_aigovernance_allowlists.png)

*Screenshot of AI Governance Allowlists*

</div>

---

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
