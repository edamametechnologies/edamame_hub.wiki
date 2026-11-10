
Edit or delete a managed configuration
======================================

---

![Workflow](https://img.shields.io/badge/Workflow-edit_managed_configuration-purple)

# 📚 Edit or delete a managed configuration


> **Overview**
> Step-by-step guide to editing and deleting a managed configuration. Workspace owners and admins can do both. This walkthrough stops before saving or confirming the deletion so it is safe to run against the live demo workspace.

➡️ [View the related feature](https://github.com/edamametechnologies/edamame_hub/wiki/feature-managedconfig)

## 🪜 Steps


### 1. Find the configuration


'All configurations' (highlighted) lists the configurations in the order a device combines them: each one overrides the ones above it that also apply to the device. Each row shows who it applies to, its priority, organization name, acceptance, managed settings and last change, with a pencil and a bin icon at the end.


---

<div align="center">

![Find the configuration](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_edit_managed_configuration_01_all_configurations.png)

*Step 1: Find the configuration*

</div>

---

### 2. Edit it


Click the pencil icon. 'Edit the configuration' shows who it is for, its settings and what users see. Who it is for, the app and the operating system identify the configuration and cannot be changed: to change them, create a new configuration and delete this one. Click 'Save': a new revision is made only when something changed, and the devices whose resulting configuration changed are asked to accept it again. If someone else saved it meanwhile, the form asks you to reload first.


---

<div align="center">

![Edit it](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_edit_managed_configuration_02_edit_configuration.png)

*Step 2: Edit it*

</div>

---

### 3. Delete it


Click the bin icon. 'Delete this configuration?' explains what happens: the devices it applies to get what the other configurations give them, and are asked again if that changes their configuration. Where nothing remains, their settings stay as they are and their users own them again. Click 'Confirm' to delete it.


---

<div align="center">

![Delete it](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_edit_managed_configuration_03_delete_configuration.png)

*Step 3: Delete it*

</div>

---

---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from workflow definitions.*
