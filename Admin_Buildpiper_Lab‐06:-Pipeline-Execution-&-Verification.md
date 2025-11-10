## 🎯 Objective
In this lab, you will learn how to create, configure, and execute a CI/CD pipeline within **Buildpiper**.  
This includes application selection, pipeline setup, stage and job creation, and final workflow validation.

---

## 🧭 Step 1: Open the Application Menu

Navigate to the **Application** menu from the left sidebar on the Buildpiper dashboard.  
This menu lists all the applications configured under your project.

> **Action:** Click on **Application** to open the application summary view.

![Application Menu](https://github.com/user-attachments/assets/f6da3530-f246-4535-8bef-cc5de2a474ef)

---

## 🧩 Step 2: Select Your Application

You’ll see a list of applications under your project.

> **Action:** Choose your application, e.g., `astra-application`, and click on it.  
This ensures all following configurations apply to this app.

![Select Application](https://github.com/user-attachments/assets/4927b026-af0e-4880-ab4a-8e5255a58d52)

---

## ⚙️ Step 3: Navigate to Pipeline Overview

Once inside your application, navigate to:
> **astra-application → Pipeline Overview**

This view displays all pipelines associated with the application.

![Pipeline Overview](https://github.com/user-attachments/assets/b5f741dd-217e-465f-b7ac-39ba211a1aac)

---

## ➕ Step 4: Add a New Pipeline

If you haven’t created any pipeline yet, the page will be empty.

> **Action:** Click on **+ Add Pipeline** to begin creating a new one.

![Add Pipeline](https://github.com/user-attachments/assets/8ddad782-051a-4c1c-b65c-9d90aeadb894)

---

## 🏗️ Step 5: Configure Basic Pipeline Details
Fill out the pipeline configuration form with the following details:

| Field | Description | Example |
|--------|--------------|----------|
| **Pipeline Name** | Enter a unique name for your pipeline | `astra-pipeline` |
| **Pipeline Version** | Select version type | `Version 2` |
| **Retention Count** | Number of past runs to retain | `10` |
| **Pipeline Execution Via** | Select how the pipeline should run | `Both` |
| **Trigger Type** | Choose manual or automated trigger | `Manual` |

Keep other settings **disabled** unless required.

![Setup Pipeline](https://github.com/user-attachments/assets/cb24d3a0-bd05-4bed-8d3e-cb6332b90f8f)

---

## 💾 Step 6: Save Pipeline Basic Info
Optionally, add a **Tag** for better identification, e.g., `astra`.

> **Action:** Click **Save Basic Info** to finalize and create your pipeline.

![Save Basic Info](https://github.com/user-attachments/assets/e032ae87-5125-4436-a297-c014974358e7)

---

## 🧱 Step 7: Add Your First Stage
After saving, you’ll be redirected to the **Pipeline Canvas**.

> **Action:** Click on **Add New Stage** to begin defining the first stage of your workflow.

![Add New Stage](https://github.com/user-attachments/assets/fbfe9218-6b94-45ed-bf53-e10818612dfe)

---

## 🧰 Step 8: Configure the Build Stage
In the **Stage Details** form, enter:

| Field | Value |
|--------|--------|
| **Stage Name** | `Build` |
| **Approval Required** | Yes |
| **Select User Group** | `All` (or your assigned user group) |
| **Send Email** | Enabled |

> **Action:** Click **Update** to save the Build stage.

![Stage Details](https://github.com/user-attachments/assets/acb4d8aa-2811-43f9-bb01-2fa8373fffa2)

---

## 🪜 Step 9: Add a Job to the Build Stage

Now that your stage is created:
> **Action:** Click **Add New Job** under the `Build` stage to define your job.

![Add Job in Build Stage](https://github.com/user-attachments/assets/2557f8f8-6448-4a42-bd6b-a47266205806)

---

## 🔧 Step 10: Configure the Build Job

Fill out the job configuration as shown:

| Field | Description | Example |
|--------|--------------|----------|
| **Job Type** | Select job type | `Build` |
| **From Environment** | Choose the environment | `atra-dev` |
| **Services** | Select services | `frontend-app` or `All` |
| **Docker Cache** | Enable | ✅ Enabled |
| **Terminate on Failure** | Ensure pipeline stops if job fails | ✅ Yes |

> **Action:** Click **Add** to save the Build job.

![Build Job Configuration](https://github.com/user-attachments/assets/08ce7418-8bb3-4f46-b0a4-c4170e57e2ee)

---

## Step 11: Create a new Pipeline for Deploy

On Pipeline Dashboard you'll see Add Pipeline button
> **Action:** Click on **+ Add Pipeline** to begin creating a new pipeline for deploy

![step11](https://github.com/user-attachments/assets/3793f720-dd41-4228-a35d-a13eda421315)
.
After creating New Pipeline (Ex. Name - Astra-cd-pipeline) You'll see Pipeline stage canvas.

![alt](https://github.com/user-attachments/assets/5615cb88-778e-4f48-b64c-547ab2a35124)

---

## 🚀 Step 12: Add Deploy Stage

Click **Add New Stage** to create a second stage for deployment.

In the **Stage Details**, enter:

| Field | Value |
|--------|--------|
| **Stage Name** | `Deploy` |
| **Approval Required** | No |

> **Action:** Click **Add** to finalize.

![Add Deploy Stage](https://github.com/user-attachments/assets/057ced20-7fbd-4c52-8177-28987cf6aa09)

---

## ⚡ Step 13: Add Deploy Job

Under the `Deploy` stage, click **Add New Job** and configure the deployment details:

| Field | Description | Example |
|--------|--------------|----------|
| **Job Type** | Type of job | `Deploy` |
| **To Environment** | Target deployment environment | `atra-dev` |
| **Services** | Select services | `frontend-app` |
| **Artifact Source** | Specify source | `Generated` |
| **Deployment Strategy** | Choose rollout method | `Rolling` |
| **Validate Deployment Success** | Enable | ✅ Yes |
| **Terminate on Failure** | Enable | ✅ Yes |

> **Action:** Click **Add** to save this job.

![Deploy Job Type](https://github.com/user-attachments/assets/3a675cee-2ed4-43c6-8ed0-d670ed968192)
.
![Deploy Job Configuration](https://github.com/user-attachments/assets/fd56bb57-f275-4560-8917-803833e9f48d)
.
![alt](https://github.com/user-attachments/assets/c7b87e0a-3c48-4c3d-9c3b-67f41ef76828)
.
![alt](https://github.com/user-attachments/assets/7f2cf9dd-e7e4-4887-a368-356fc0a63329)

---

## 💡 Step 14: Save the Pipeline Workflow

Once `Deploy` stages are created and configured, click on:
> **Save Workflow**

Your pipeline is now ready for execution.

![Save Workflow](https://github.com/user-attachments/assets/36908960-0de1-4528-80c5-8b57bb4f4abb)

---

## ✅ Step 15: Pipeline Verification

Return to the **Pipeline Overview** screen to see your newly created pipeline.  
You can trigger it manually for execution and monitor each stage and job’s progress from this interface.

![Pipeline Verification](https://github.com/user-attachments/assets/07ddc110-5fb5-43e6-9dfb-7def8c754c4b)

---

## 🧾 Summary

You have successfully:
1. Selected an application and created a new pipeline.  
2. Configured **Build** and **Deploy** stages with job definitions.  
3. Saved and verified the pipeline workflow.

Your CI/CD pipeline is now ready for execution and future automation enhancements.

---

**End of Lab-06**
