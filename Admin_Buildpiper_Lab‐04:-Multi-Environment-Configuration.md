## 🎯 Objective
This lab walks you through configuring **multiple environments (DEV, QA, STAGING, PROD)** for a single microservice in BuildPiper.  
You’ll learn how to:
- Attach multiple environments to a single service  
- Clone configurations from existing environments  
- Customize Git branches for each environment  
- Verify independent CI/CD readiness for all environments  

By the end of this session, you’ll have one service configured and build-ready across multiple environments.

---

# 🧱 Step-by-Step Process

---

## Step 1: Navigate to Service Overview

From the BuildPiper sidebar, go to **Application → Service Overview**.  
This dashboard lists all the available microservices within the selected project.

---

## Step 2: Select the Service

Locate and click on the service you wish to configure for multiple environments.  
For this lab, we are using **BAHUBALI** as the example service.

![step2](https://github.com/user-attachments/assets/e9c0b471-8757-453d-b86e-95706ca9499c)

---

## Step 3: Access the Service Build Configuration

Once inside the service, you’ll land on the **ENV BUILD DETAILS** tab.  
This section lists existing build configurations linked to different environments.  
Here, you can view or create environment-specific configurations.

---

## Step 4: Click “Add Environment”

Click on the **“+ Add Environment”** button to start adding a new environment for your service.

You’ll see a pop-up window titled **Environment Basic Details**.

![step4](https://github.com/user-attachments/assets/ab42f398-5987-478a-bd0c-8eef27795954)

---

## Step 5: Select the Environment

In the **Environment Basic Details** window:
- Click on the **Select Environment** dropdown.
- Choose an existing environment (e.g., QA) or create a new one.

![step5](https://github.com/user-attachments/assets/a1d7e8e2-26bc-4996-a28a-5dcabfb263ea)

---

## Step 6: Fill Environment Basic Details

After selecting your environment, additional configuration fields appear automatically.  
Provide the following details:

- **Select Push Registry:** Choose your preferred registry (e.g., `bp-nexus`)  
- **Image Name:** Auto-populated based on environment (or modify if required)  
- **Allow Manual Build / Deploy:** Set both to “Yes” for initial testing  
- **Select Job Template:** Choose the relevant pre-configured job template (e.g., `BUILDWITHBUILDPIPER-OT-MS-V2`)  

Once complete, click **Save & Continue**.

![step6](https://github.com/user-attachments/assets/f166b2ab-805f-4710-9dd4-13a670239498)

---

## Step 7: Verify Environment Selection

After saving, you can switch between different environments (e.g., DEV, QA, STAGING) using the **Env dropdown** at the top of the service screen.  
Each environment will load its respective configuration.

![step7](https://github.com/user-attachments/assets/b7dcdd8d-9343-4501-ac20-02a30aaa10ee)

---

## Step 8: Configure Build for the New Environment

When a new environment (like QA) is selected, you’ll see a message —  
**“Build Details Not Configured.”**

Click on **“CONFIGURE BUILD”** to begin defining build details for this environment.

![step8](https://github.com/user-attachments/assets/da6431da-0ecb-4875-ab57-e8de49bea4af)

---

## Step 9: Clone Configuration from an Existing Environment

You’ll now see the **Clone Environment Configuration** window.

If you already have a build setup for another environment (e.g., DEV),  
you can choose to **clone all build settings** into your new environment.  

Steps:
1. Select an existing environment (e.g., DEV) from the dropdown.  
2. Click **Next** to proceed.

> 💡 **Tip:** Cloning saves time by duplicating all configurations from an existing environment, reducing manual setup.

![step9](https://github.com/user-attachments/assets/390cc7d0-35d6-4557-8a5a-833293caf693)

---

## Step 10: Update Git Source Details

Since the configuration was cloned, most settings are already filled.  
You only need to update the **Git branch** if your environments track separate branches.

Steps:
1. Click **Load Branches**  
2. Choose the target branch (e.g., `qa` or `staging`)  
3. Verify the **Build Context** and **Dockerfile Path** (usually remain unchanged)  
4. Click **Continue**

> 💬 **Note:** This ensures QA builds deploy from the correct branch, maintaining isolation from DEV or PROD changes.

![step10](https://github.com/user-attachments/assets/f1a232b3-4cc7-4ea3-a522-8402da3ce87e)

---

## Step 11: Verify Cloned Configuration

All cloned details — environment variables, hooks, and Sonar integration settings — remain identical to the source environment.  
No additional edits are required unless you want to override a setting specific to the new environment.

![step11](https://github.com/user-attachments/assets/6e337e5c-b038-4852-b245-19b7e43e0998)

---

## Step 12: Review Build Status

Once completed, the new environment (e.g., QA) will display a **Stable Configuration** under the **ENV BUILD DETAILS** section.

This confirms:
- The configuration has been successfully cloned  
- The environment is ready for CI execution  

![step12](https://github.com/user-attachments/assets/25acfe08-7153-483f-ad4d-7f602ccf1cf6)

---

# ✅ Final Result

By following these steps, your service is now configured for **multiple environments** (e.g., DEV, QA, STAGING, PROD).  
Each environment maintains its own:
- Build and deploy pipeline  
- Git branch linkage  
- Image registry reference  

🎯 **Outcome:**  
You’ve enabled parallel testing and deployment environments under one microservice, supporting multi-stage CI/CD flow.

---

# 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1–2 | Open Service | Navigate to the service overview and select target service |
| 3–4 | Add Environment | Begin environment-specific configuration |
| 5–6 | Define Environment | Set registry, job template, and basic info |
| 7–9 | Clone Setup | Copy build details from existing environment |
| 10 | Update Branch | Change Git branch for new environment |
| 11–12 | Verify | Confirm cloned config and build readiness |

---

# 💡 Tips for Students

- Always clone from a **working environment (like DEV)** to ensure consistency.  
- Maintain **separate Git branches** per environment for better CI/CD isolation.  
- Keep **registry names consistent** across environments to avoid image conflicts.  
- Use **Manual Build and Deploy** until automation is verified.  
- After QA setup, replicate the same process for **STAGING** and **PROD** environments.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Multi-Environment Setup Workflow  
