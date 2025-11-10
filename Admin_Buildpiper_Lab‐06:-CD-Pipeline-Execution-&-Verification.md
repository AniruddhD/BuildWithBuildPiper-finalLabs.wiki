## 🎯 Objective
In this lab, you will learn how to create, configure, and execute a CD pipeline within **Buildpiper**.  
This includes application selection, pipeline setup, stage and job creation, and final workflow validation.

---

## 🚀 Step 1: Add Deploy Stage
![Add Deploy Stage](IMAGE_11)

Click **Add New Stage** to create a second stage for deployment.

In the **Stage Details**, enter:

| Field | Value |
|--------|--------|
| **Stage Name** | `Deploy` |
| **Approval Required** | Yes |
| **Select User Group** | `All` / `Super_Admin` |
| **Send Email** | Enabled |

> **Action:** Click **Add** to finalize.

---

## ⚡ Step 2: Add Deploy Job
![Deploy Job Type](IMAGE_12)
![Deploy Job Configuration](IMAGE_13)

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

---

## 💡 Step 3: Save the Pipeline Workflow
![Save Workflow](IMAGE_14)

Once both `Build` and `Deploy` stages are created and configured, click on:
> **Save Workflow**

Your pipeline is now ready for execution.

---

## ✅ Step 4: Pipeline Verification
![Pipeline Verification](IMAGE_15)

Return to the **Pipeline Overview** screen to see your newly created pipeline.  
You can trigger it manually for execution and monitor each stage and job’s progress from this interface.

---

## 🧾 Summary

You have successfully:
1. Selected an application and created a new pipeline.  
2. Configured **Build** and **Deploy** stages with job definitions.  
3. Saved and verified the pipeline workflow.

Your CI/CD pipeline is now ready for execution and future automation enhancements.

---

*End of Lab 07*
