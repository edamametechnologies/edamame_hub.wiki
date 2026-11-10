
Give a group its own configuration
==================================

---

![Workflow](https://img.shields.io/badge/Workflow-managed_configuration_for_group-purple)

# 📚 Give a group its own configuration


> **Overview**
> Step-by-step guide to a configuration for one user group, here from the Developers template: what a group's configuration sets wins over the configuration for everyone. This walkthrough stops before saving the configuration so it is safe to run against the live demo workspace.

➡️ [View the related feature](https://github.com/edamametechnologies/edamame_hub/wiki/feature-managedconfig)

## 🪜 Steps


### 1. Open the wizard


On the Managed configuration page, click 'New configuration'. Pick the 'Developers' template (highlighted): Protection, the Assistant in Review mode and all the monitoring, for people who write code or use AI agents such as Cursor or Claude Code.


---

<div align="center">

![Open the wizard](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_managed_configuration_for_group_01_open_wizard.png)

*Step 1: Open the wizard*

</div>

---

### 2. Confirm the AI key


On the Enterprise plan, a template that turns Protection on first asks 'Give these people an AI key?'. Each person whose configuration turns Protection on gets an EDAMAME Portal key once they accept it, counted in the plan's allowance, and network capture, the file monitor and LAN auto-scan are turned on with it. Click 'Confirm' to keep the template. On other plans, the template applies at once.


---

<div align="center">

![Confirm the AI key](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_managed_configuration_for_group_02_confirm_ai_key.png)

*Step 2: Confirm the AI key*

</div>

---

### 3. Choose 'A specific group'


Click 'Next', then 'A specific group' (highlighted). Choose the group in the list, which shows each group's member count. A workspace without groups links to the Groups page to create one.


---

<div align="center">

![Choose 'A specific group'](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_managed_configuration_for_group_03_choose_group.png)

*Step 3: Choose 'A specific group'*

</div>

---

### 4. Narrow it down with More options


With a group chosen, 'More options' narrows the configuration to one app (All targets, EDAMAME app, CI/CD runners, EDAMAME Posture) and one operating system, and sets its priority, a whole number between -1000 and 1000. Priority only decides between configurations of the same kinds, such as two groups a person belongs to: the higher wins. A group has one configuration per app and operating system: to add another for the same people, narrow it to one operating system, as here. Who the configuration is for, the app and the operating system cannot be changed after saving.

### 5. Lock the group's settings


Click 'Next'. The settings come from the template, and you can change any of them. 'Lock the protection settings' (highlighted) stops the group's members from turning Protection off in their EDAMAME app once they accept. Click 'Save' to create the configuration: the members' EDAMAME app asks them to accept it.

---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from workflow definitions.*
