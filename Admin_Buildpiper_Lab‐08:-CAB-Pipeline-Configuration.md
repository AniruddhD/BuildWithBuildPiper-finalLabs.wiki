## 🎯 Objective

In this lab, we’ll configure a **CAB (Change Advisory Board) Pipeline** in BuildPiper.  
This pipeline is designed **after CI/CD** and focuses on introducing **approval-based stages** that ensure governance and controlled deployments.

You’ll learn how to:
- Edit or create a new pipeline
- Add approval stages
- Configure promote and deploy jobs
- Save and validate workflow

---

## Step 1: Navigate to Pipeline Overview

Head to **Application → Pipeline Overview**.  
Here, you can see all existing pipelines under your selected application.

Click on the **three-dot menu (⋮)** beside your pipeline name and choose **Edit Pipeline**.

> 💡 *Tip:* You can also use **Add Pipeline** to create a brand-new workflow if required.

![step1](https://github.com/user-attachments/assets/0f630055-d8ac-44eb-9eb9-5de467d47a01)

---

## Step 2: Open Pipeline Workflow Editor

Inside the **pipeline editor**, you’ll see existing stages — for example, **Build** and **Deploy**.  
Each stage currently shows `Approval: No`, meaning no manual approvals are required.

To create a CAB workflow, click **“Add New Stage”** on the right.

![step2](https://github.com/user-attachments/assets/5cdf1567-cf6e-46f9-8a28-0443ea20a921)

---

## Step 3: Create a New Approval Stage

In the **Stage Details** window:

1. Enter **Stage Name** → e.g., `dev-qa-promote`  
2. Toggle **Approval Required** → set to `Yes`
3. Select your **User Group** → `All`, `Super_Admin`, etc.  
4. Choose specific **Users** authorized to approve  
5. Optionally, enable **Send Email** to notify approvers  
6. Click **Add** to save

> 🧠 *CAB Tip:* This stage introduces manual checkpoints before changes move between environments.

![step3](https://github.com/user-attachments/assets/5ff9d504-af6f-42ba-8185-a78703b7ff32)

---

## Step 4: Verify Approval Stage

Once added, your new stage appears in the workflow — for example:
dev-qa-promote (Approval: Yes)

You can now add a job under this stage by clicking **“Add New Job.”**

![step4](https://github.com/user-attachments/assets/d0ca112b-eae0-433f-964c-43cb95454e24)

---

## Step 5: Configure Promote Job

In the **Job Form**:

| Field | Description |
|--------|-------------|
| **Job Type** | Select `Promote` |
| **From Environment** | e.g., `astra-dev` |
| **Target Environment** | e.g., `astra-qa` |
| **Services** | Choose relevant services or select “All” |
| **Artifact Source** | Use `Generated` (from previous pipeline) |

Once filled, click **Add** to save.

> 🚀 *Outcome:* You’ve created a promotion job that transfers an artifact from Dev → QA with approval gating.

![step5](https://github.com/user-attachments/assets/f315ffea-0873-4ba3-abb7-0d2fba806f47)

---

## Step 6: Add Another Approval Stage

Next, click **“Add New Stage”** again to create a **QA-Deploy** stage.

This will represent the controlled deployment process after promotion.

![step6](https://github.com/user-attachments/assets/f684e3f5-960c-48b7-b100-a5e0c34145a0)

---

## Step 7: Configure QA-Deploy Stage

In the **Stage Details** popup:

1. Enter **Stage Name** → `QA-Deploy`
2. Toggle **Approval Required** → `Yes`
3. Select **User Group** and **User**  
4. Optionally enable **Email Notification**
5. Click **Add** to save

![step7](https://github.com/user-attachments/assets/862426e6-c315-405d-a118-c8e9a088d479)

---

## Step 8: Add Deploy Job to QA Stage

Click **Add New Job** under the QA-Deploy stage.  
This defines how and where the approved artifact will be deployed.

![step8](https://github.com/user-attachments/assets/06d9e3a2-2153-4916-a190-048eeadc76ec)

---

## Step 9: Configure Deployment Job

Fill out the **Job Form**:

| Field | Description |
|--------|-------------|
| **Job Type** | `Deploy` |
| **To Environment** | Select your target environment (e.g., `astra-qa`) |
| **Services** | Choose specific services or “All” |
| **Artifact Source** | `Generated` |
| **Deployment Strategy** | Choose `Rolling` or `Canary` |

Click **Add** to save the job.

> 🧩 *Hint:* Rolling deployments ensure smooth transition; Canary helps validate changes on a subset of instances first.

![step9](https://github.com/user-attachments/assets/171a14f3-9965-4d9e-b0ce-e38fd58d31e8)

---

## Step 10: Save Workflow

Once both stages and jobs are configured, click **Save Workflow** (top-right corner).

This commits your CAB pipeline design, enabling you to run change-controlled promotions and deployments.

![step10](https://github.com/user-attachments/assets/889dbcf4-14a4-4e36-befa-8c8d590a69b4)

---

# ✅ Final Result

You now have a CAB-controlled pipeline with two approval stages:

| Stage | Type | Approval | Description |
|--------|------|-----------|--------------|
| Build | CI | No | Standard build job |
| Deploy | CD | No | Auto deployment to Dev |
| dev-qa-promote | Promote | ✅ Yes | Requires approval before QA |
| QA-Deploy | Deploy | ✅ Yes | Requires final approval before deployment |

This structure ensures every critical deployment step passes through **manual validation and authorization**, aligning with enterprise CAB processes.

---

# 📘 Quick Summary

| Step | Action | Key Outcome |
|------|---------|-------------|
| 1 | Open Pipeline Overview | Access existing pipelines |
| 2 | Edit Pipeline | Open workflow editor |
| 3 | Add Approval Stage | Define CAB-controlled stage |
| 4 | Add Promote Job | Setup artifact movement from Dev → QA |
| 5 | Add QA Deploy Stage | Enable final approval before deploy |
| 6 | Configure Deployment Job | Define strategy and service mapping |
| 7 | Save Workflow | Finalize and store configuration |

---

# 💡 Tips for Students

- 🧠 **Understand CAB Logic:** CAB stages are designed to enforce accountability and governance in production change flow.  
- 🧾 **Approval Visibility:** Use the **Approval: Yes** tag to identify controlled stages at a glance.  
- 📬 **Enable Notifications:** Always toggle **Send Email** to alert approvers of pending requests.  
- 🔐 **Select Appropriate Roles:** Restrict approvals to authorized users like `Super_Admin` or specific team leads.  
- 🧱 **Promote → Deploy Discipline:** Always promote from Dev → QA before deploying — never skip CAB approval stages.  
- 🚦 **Change Control Ready:** Integrate with JIRA or ServiceNow using provided toggles for audit compliance.  
- ⚙️ **Rolling vs Canary:** Choose based on risk appetite — Canary for cautious testing, Rolling for faster rollout.  
- 🧩 **Reusability:** Once created, this CAB pipeline can serve as a master pattern for future controlled releases.

---

**Author:** BuildPiper Training Team  
**Lab Title:** CAB Pipeline Configuration  
**Lab Type:** Admin Lab  
**Focus Area:** Governance & Approval Workflow  

---
