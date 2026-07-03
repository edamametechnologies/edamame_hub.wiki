
Set up conditional access
=========================

---

![Workflow](https://img.shields.io/badge/Workflow-setup_conditional_access-purple)

# 📚 Set up conditional access


> **Overview**
> Two-part flow: first CREATE a conditional access integration (choose the integration type and enter its credentials), then LINK that integration to a policy from the policy's menu. Once linked, non-compliant devices are blocked from that integration (GitHub, GitLab, Azure, Google, Fortigate, NetBird, Tailscale, or Custom). This walkthrough stops before saving in both modals, so it is safe to run against the live demo workspace. Credentials for each integration are documented in the Access control wiki: https://github.com/edamametechnologies/integrations/wiki/Access-control-Documentation

➡️ [View the related feature](https://github.com/edamametechnologies/edamame_hub/wiki/feature-policies)

## 🪜 Steps


### 1. Open the Conditional access tab


On the Policies page, switch to the 'Conditional access' tab. It lists your existing integration triggers. To add one, click 'Link conditional access' (highlighted) - despite the name, this button opens a modal that CREATES a new integration.


---

<div align="center">

![Open the Conditional access tab](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_setup_conditional_access_01_open_conditional_access.png)

*Step 1: Open the Conditional access tab*

</div>

---

### 2. Create the integration: pick a type and enter credentials


The 'Create conditional access' modal opens. First pick a 'Conditional access type' - available types are Github, Gitlab, Azure, Google, Fortigate, Netbird, Tailscale, and Custom (shown here with Github selected). Each type then reveals the credential fields it needs (for Github: an access token and organization name). Give it a name, fill the required secrets/variables, then submit ('Test and create conditional access', or 'Create conditional access' for Fortigate/Custom). The exact credentials for every integration are documented in the Access control wiki.


---

<div align="center">

![Create the integration: pick a type and enter credentials](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_setup_conditional_access_02_create_conditional_access.png)

*Step 2: Create the integration: pick a type and enter credentials*

</div>

---

### 3. Open a policy to link the integration to


Creating the integration does not attach it to anything yet - you link it from a policy. Go back to the 'Policies' tab and click a policy to open its detail page. On the top-right of the policy card, open the menu (the vertical three-dot / burger button, highlighted).


---

<div align="center">

![Open a policy to link the integration to](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_setup_conditional_access_03_open_policy.png)

*Step 3: Open a policy to link the integration to*

</div>

---

### 4. Open the policy menu and choose Edit


Click the top-right burger menu to open it. It offers 'Add exception', 'Edit', notification toggles, and 'Delete policy'. Choose 'Edit' (highlighted) to open the policy's update form.


---

<div align="center">

![Open the policy menu and choose Edit](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_setup_conditional_access_04_open_policy_menu.png)

*Step 4: Open the policy menu and choose Edit*

</div>

---

### 5. Link the conditional access to the policy


The 'Update policy' modal opens. In the 'Selection conditional access(es)' field (highlighted), search for and select the integration you created, then click 'Update policy' to confirm. Non-compliant devices will then be denied access through that integration. Note: a conditional access can currently be linked to a single policy only.


---

<div align="center">

![Link the conditional access to the policy](https://github.com/edamametechnologies/edamame_hub/wiki/images/wf_setup_conditional_access_05_link_conditional_access.png)

*Step 5: Link the conditional access to the policy*

</div>

---

---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_hub/wiki)

---
*This page was automatically generated from workflow definitions.*
