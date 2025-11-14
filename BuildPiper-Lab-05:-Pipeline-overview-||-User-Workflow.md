This lab helps you understand how to visualize, track, and inspect **Pipelines** in BuildPiper.  
You’ll explore how each stage executes, how to view logs, and how to verify that builds and deployments complete successfully.  
Pipelines provide an end-to-end visual of your CI/CD flow — from code build to environment deployment.

---

## Step 1: Access the Pipeline Overview

From the left-hand menu, navigate to:  
**Application → Pipeline Overview**

Here you’ll see a list of all pipelines configured for your selected application (`rebit-training`).

Each pipeline shows:
- **Pipeline Name**
- **Current Status (SUCCESS / APPROVAL REQUIRED / FAILED)**
- **Trigger Options**

![alt](https://github.com/user-attachments/assets/b3d4d593-7f3d-46d1-bdc1-d7dc92633adc)

---

## Step 2: Review the Pipeline

First click Expand arrow view details.

You can:
- Click **Trigger** to start a manual run. 
- See Pipeline Status (Success/Failed/Abort).
- See Pipeline Stages. 
- Click **View History** to check past executions.

![alt](https://github.com/user-attachments/assets/6bd1a8f4-d88c-43c1-b292-b4f24303f84d)
.
![alt](https://github.com/user-attachments/assets/8dc73092-c782-47a6-b414-4e3288f369c1)
.
![alt](https://github.com/user-attachments/assets/9c1d11b6-5c62-4151-a99f-1dbff5a4c79d)

---

## Step 3: Inspect a Specific Pipeline

Select any pipeline (e.g., `KANTARA-Pipeline`) for a detailed view.  
The pipeline visualization shows:
- Connected **Stages** such as:
  - `Dev-Build`
  - `Dev-Deploy`
  - `Dev-QA-Promote`
  - `QA-Deploy`
- Each stage displays the **number of jobs**, their **duration**, and the **status icon**.

![alt](https://github.com/user-attachments/assets/cd1f77a8-b08a-445a-af98-c982ae6735e8)

---

## Step 4: Analyze Stage Details

Each stage box includes:
- **Stage Name** and **Type (Build/Deploy/Promote)**  
- **Duration of Execution**  
- **Environment** (e.g., dev → qa)  
- **Status Indicator ✅ for Success or ❌ for Failure**

Hovering on a stage gives you a summary of completion time and job count.

![alt](https://github.com/user-attachments/assets/6a28fe34-9ca9-4234-9bc3-576f0cba1350)

---

## Step 5: View Logs for Each Stage

To debug or verify the output:
- Click **View Logs** on any stage (e.g., `Dev-Build`).  
- The log viewer opens a split screen:
  - Left pane → Execution Events timeline  
  - Right pane → Live Stage Logs with timestamps  

Logs show task initiation, completion, and runtime info such as:

```plaintext
[2025-11-07 17:34:01,589][INFO]: [Loading stage of order 1]
[2025-11-07 17:34:02,122][INFO]: [Stage Dev-Build execution started]
[2025-11-07 17:36:07,329][INFO]: [Stage Dev-Build Execution Completed]
```

![alt](https://github.com/user-attachments/assets/9b32e7b1-f879-4390-88b5-1e790bc02252)

---

## Step 6: Understand Status Indicators

BuildPiper uses color-coded indicators to represent the current state of each pipeline stage.

| Status | Color | Description |
|---------|--------|-------------|
| **SUCCESS** | 🟩 Green | Stage completed successfully |
| **APPROVAL REQUIRED** | 🟪 Purple | Stage awaits manual approval |
| **FAILED** | 🟥 Red | Stage or task error, logs available for review |

These statuses provide an instant understanding of the overall **pipeline health** and help identify where intervention might be needed.

---

## Step 7: Verify Execution Summary

At the top of every pipeline’s detailed view, you’ll find the **Execution Summary**, which includes:

- **Triggered By:** Indicates whether the pipeline was started manually or automatically.  
- **Execution Time & Duration:** Total time taken for the complete pipeline run.  
- **Last Run Date & Time:** Timestamp of the most recent execution.  
- **Overall Pipeline Status:** Final state after all stages are executed (Success, Failed, or Approval Required).

This section provides a concise **CI/CD overview** for tracking and auditing pipeline performance.

![alt](https://github.com/user-attachments/assets/6435a085-c7f8-41c9-ac84-6539e152469f)

---

## ✅ Final Result

By the end of this lab, you’ll be able to:
- Navigate to the **Pipeline Overview** dashboard.  
- Understand **stages**, **jobs**, and their **statuses**.  
- Inspect **logs** for build and deploy tasks.  
- Verify successful **pipeline executions** end-to-end.  

📘 You now have complete visibility into how BuildPiper orchestrates and monitors your CI/CD pipelines efficiently.

---

## Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Pipeline Overview | Access list of all pipelines |
| 2 | Review Pipeline Cards | View names, stages, and statuses |
| 3 | Inspect Pipeline | Open detailed visual representation |
| 4 | Analyze Stages | Understand step duration and results |
| 5 | View Logs | Inspect build/deploy logs for debugging |
| 6 | Understand Status Indicators | Identify success, failure, or approval requirements |
| 7 | Verify Execution Summary | Check overall health and execution metadata |

---

## Tips for Students

- **Study the flow:** Understand how each stage feeds into the next.  
- **Logs first:** Always check stage logs for any pipeline failure.  
- **Track approvals:** If a stage halts, confirm whether manual approval is pending.  
- **Monitor time:** Keep an eye on job durations — unusual delays can signal build issues.  
- **Reuse pipelines:** Clone existing pipelines when building new ones for similar services.

---

**Author:** BuildPiper Training Team