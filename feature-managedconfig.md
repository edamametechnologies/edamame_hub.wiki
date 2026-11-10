
Managed Configuration
=====================




* [🔐 Managed Configuration](#-managed-configuration)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Configurations](#1--configurations)
		* [2. 🔧 Settings a Configuration Manages](#2--settings-a-configuration-manages)
		* [3. 🔧 Configuration per Device](#3--configuration-per-device)
	* [📚 Workflows](#-workflows)
	* [📋 Contents](#-contents)

---

![Feature: managedconfig](https://img.shields.io/badge/Feature%3A%20managedconfig-blue)

# 🔐 Managed Configuration


> **Overview**
> Manage the settings of the EDAMAME app and EDAMAME Posture from the Hub: Protection (the Assistant, attack pattern detection and intent divergence detection), the Assistant level (Review or Auto), network capture, the file monitor, LAN auto-scan and sharing AI failure details with the Hub. The Hub manages the EDAMAME software's own settings, never the device itself, and each person accepts the configuration in their EDAMAME app. Each configuration is a layer that selects a target (All targets, EDAMAME app, CI/CD runners, EDAMAME Posture), an operating system and a user group. For each device, the Hub combines every layer that applies to it, setting by setting, and the more specific layer wins. People accept a configuration as a whole and can still change a setting that is not locked; the Devices tab shows, per device and per setting, what the EDAMAME app really runs. Start from a template (Office staff, Developers, Locked down) or from scratch. Only members who joined the workspace with their PIN are managed this way. Every role can read the page; owners and admins create, edit and delete configurations.

## ⚙️ Sub-Features


### 1. 🔧 Configurations


**Description:**
Layers are combined from the most general to the most specific: a user group outweighs an operating system, which outweighs a target, which outweighs 'All targets'. Priority only decides between layers of the same kinds, such as two groups a user belongs to. Locks add up across layers, and a configuration is required as soon as one matching layer requires it: refusing it then means leaving the workspace. On the Enterprise plan, a configuration that turns Protection on gives each person an EDAMAME Portal AI key once they accept it. Owners and admins edit a configuration with its pencil icon and delete it with its bin icon. Who it is for, the app and the operating system cannot be changed afterwards: create a new configuration and delete the old one. When a configuration is deleted, its devices get what the other configurations give them, and are asked again if that changes their configuration; where nothing applies any more, the settings stay as they are and their users own them again. Other roles see the page read-only.


---

<div align="center">

![Configurations](https://github.com/edamametechnologies/edamame_hub/wiki/images/08b_managedconfig_configurations.png)

*Screenshot of Configurations*

</div>

---


---

### 2. 🔧 Settings a Configuration Manages


**Description:**
What each setting does in the EDAMAME app. Protection turns the Assistant, attack pattern detection and intent divergence detection on or off together; they use AI. Assistant level: in Review, the Assistant proposes each fix and the person confirms it before anything changes; in Auto, it applies the safe fixes by itself and leaves the risky ones for the person to review, every fix can be undone, and the app asks the person to confirm Auto when they accept. Network capture captures the device's network sessions to detect threats. File monitor watches file events to detect tampering. LAN auto-scan scans the local networks the device joins. AI failure details adds the device's AI setup and its failing AI checks to the reports the Hub receives, never prompts, file contents or secrets. 'Not managed' leaves a setting to each person, unless another configuration that applies to them sets it. Locking Protection or Monitoring stops people from changing those settings in the app once they accept; a lock needs at least one setting of its section managed. The Organization name is shown when people are asked to accept; left empty, it comes from a more general configuration, otherwise from the workspace name. A Required configuration must be accepted to stay in the workspace; otherwise people may decline it and keep their own settings. On the Enterprise plan, turning Protection on first asks 'Give these people an AI key?': each person whose configuration turns Protection on gets an EDAMAME Portal key once they accept it, counted in the plan's allowance, and the monitoring detection relies on is turned on with it, without being locked.


---

<div align="center">

![Settings a Configuration Manages](https://github.com/edamametechnologies/edamame_hub/wiki/images/08b_managedconfig_settings.png)

*Screenshot of Settings a Configuration Manages*

</div>

---


---

### 3. 🔧 Configuration per Device


**Description:**
What each EDAMAME app answered (Pending, Accepted, Declined) and what it runs now, setting by setting: Applied, Changed by user (an unlocked setting changed after accepting), Not running (set, but the service is not running, or the Portal account is not set up yet), Set by the device (an administrator policy on the device keeps its own value) or Not measured. 'Current version' tells whether the answer is for the configuration the Hub resolves for that device now; after a change, the app asks again. Click a row to open the device page, which shows the same detail. The per-setting detail needs EDAMAME 2.2.4 or later; devices enrolled from an MDM with an enrollment token are not managed.


---

<div align="center">

![Configuration per Device](https://github.com/edamametechnologies/edamame_hub/wiki/images/08b_managedconfig_devices.png)

*Screenshot of Configuration per Device*

</div>

---

## 📚 Workflows


- [Create a managed configuration](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-create_managed_configuration)
- [Give a group its own configuration](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-managed_configuration_for_group)
- [Check what people and devices run](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-check_managed_configuration)
- [Edit or delete a managed configuration](https://github.com/edamametechnologies/edamame_hub/wiki/workflow-edit_managed_configuration)

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from feature definitions.*
