
AI Governance
=============




* [🔐 AI Governance](#-ai-governance)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 AI Governance Overview](#1--ai-governance-overview)
		* [2. 🔧 AI Governance Allowlists](#2--ai-governance-allowlists)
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

### 2. 🔧 AI Governance Allowlists


**Description:**
Manage the domain-level AI governance allowlists, separate from the network exceptions in Policies. Write rules ahead of a rollout, scope them to a group or a device, give them an expiry, and tick 'Restrict what is allowed to exist' to turn an audit-only list into one that reports unlisted agents or MCP servers as not permitted.

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
