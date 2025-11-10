## 🎯 Objective
In this lab, you will learn how to create, configure, and execute a CD pipeline within **Buildpiper**.  
This includes application selection, pipeline setup, stage and job creation, and final workflow validation.

---

## 🚀 Step 1: Add Deploy Stage

Click **Add New Stage** to create a second stage for deployment.

In the **Stage Details**, enter:

| Field | Value |
|--------|--------|
| **Stage Name** | `Deploy` |
| **Approval Required** | No |

> **Action:** Click **Add** to finalize.

![Add Deploy Stage](https://github.com/user-attachments/assets/dfb59444-6438-4b79-8c5a-d02f36071134)
.
![alt](https://github.com/user-attachments/assets/0118a5d5-8ce2-4825-bf02-f4140836c7c2)

---

## ⚡ Step 2: Add Deploy Job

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

![Deploy Job Type](https://github.com/user-attachments/assets/916ff2cd-20b8-4697-ab2b-1f4ebb75e28c)
.
![Deploy Job Configuration](https://github.com/user-attachments/assets/3fd674d8-fd7c-474d-842d-1b066cec2135)
.
![alt](https://github.com/user-attachments/assets/9559cff4-4457-4d13-89a8-368d8a4f8d38)
.
![alt](https://github.com/user-attachments/assets/801dd634-6368-416e-a85f-c5fb7ffd9891)

---

## 💡 Step 3: Save the Pipeline Workflow

Once both `Build` and `Deploy` stages are created and configured, click on:
> **Save Workflow**

Your pipeline is now ready for execution.

![Save Workflow](https://github.com/user-attachments/assets/ea0c0588-aa2f-4c43-a756-94394286d77d)

---

## ✅ Step 4: Pipeline Verification

Return to the **Pipeline Overview** screen to see your newly created pipeline.  
You can trigger it manually for execution and monitor each stage and job’s progress from this interface.

![Pipeline Verification](https://github.com/user-attachments/assets/59ee96ac-dfd0-4bb3-9cbb-dfa806a76153)

---

## 🧾 Summary

You have successfully:
1. Selected an application and created a new pipeline.  
2. Configured **Build** and **Deploy** stages with job definitions.  
3. Saved and verified the pipeline workflow.

Your CI/CD pipeline is now ready for execution and future automation enhancements.

---

*End of Lab 07*
