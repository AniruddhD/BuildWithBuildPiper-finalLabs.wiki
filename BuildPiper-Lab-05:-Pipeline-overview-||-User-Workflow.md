This lab helps you understand how to trigger, visualize, track, and inspect **Pipelines** in BuildPiper.  
You’ll explore how each stage executes, how to view logs, and how to verify that builds and deployments complete successfully.  
Pipelines provide an end-to-end visual of your CI/CD flow — from code build to environment deployment.

---

## Step 1: Access the Pipeline Overview

* After successfully logging in to the BuildPiper **User Dashboard**:

* In the left-hand navigation menu, go to **Application → Pipeline Overview**.

* Here you’ll see a list of all pipelines configured for your selected application (`rebit-training`).

 <img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/54c52cc1-c8cf-4b39-8451-f3839d5f4578" />

---

## Each pipeline shows:
- **Pipeline Name**
- **Current Status (SUCCESS / APPROVAL REQUIRED / FAILED)**
- **Trigger Options**

![alt](https://github.com/user-attachments/assets/b3d4d593-7f3d-46d1-bdc1-d7dc92633adc)

---

Click on expand arrow of your team Pipeline named as  **teamName-pipeline** like **Kanatara-pipeline** to view pipeline details.

![alt](https://github.com/user-attachments/assets/6bd1a8f4-d88c-43c1-b292-b4f24303f84d)

## ON the Pipeline Card, we can:

* Click on **Trigger** button to manually start a pipeline run.

* View the current pipeline status (Success / Failed / Aborted).

* Review all pipeline stages and their progress.

* Click **View History**  button to see details of previous executions history.

![alt](https://github.com/user-attachments/assets/8dc73092-c782-47a6-b414-4e3288f369c1)
.
---

## Step 3: Trigger a Pipeline:

* Click on **Trigger** button of your respective team pipeline to start execution of pipeline 

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/7562bfff-f36c-4c95-b078-7fc6e5530c2b" />

* Click refresh icon to fecth  the latest execution of pipeline:

<img width="1366" height="588" alt="image" src="https://github.com/user-attachments/assets/d8da3653-fca9-4318-a08c-4825867ff6bd" />

*The **Queue** status changes to **Running**, indicating that the pipeline execution has started.

<img width="1366" height="585" alt="image" src="https://github.com/user-attachments/assets/58584b68-f8c4-4b07-8caa-ec28ed318936" />


## Step 3: View detail execution of your pipeline:

* Click on  your respective team pipeline name (e.g., `KANTARA-Pipeline`) for a detailed view.  

![alt](https://github.com/user-attachments/assets/5f5108a5-f1a8-4f26-a505-71729acc6b8c)

* It shows execution of each stage:

<img width="1366" height="566" alt="image" src="https://github.com/user-attachments/assets/b20baa18-8fec-49b5-a1d1-6b1ee109447a" />

* Click on expand to check the all stages performed in Your job:

<img width="1366" height="568" alt="image" src="https://github.com/user-attachments/assets/06a4914e-4372-4aed-a1cd-adfc271392d4" />


The pipeline visualization shows:
- Connected **Stages** such as:
  - `Dev-Build`
  - `Dev-Deploy`
  - `Dev-QA-Promote`
  - `QA-Deploy`
- Each stage displays the **number of jobs**, their **duration**, and the **status icon**.

![alt](https://github.com/user-attachments/assets/88e27aca-8e8d-4435-b0e0-af769c63ba25)

---

## Step 4: View Logs for Each Stage

![alt](https://github.com/user-attachments/assets/6a28fe34-9ca9-4234-9bc3-576f0cba1350)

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

## Step 5: Understand Status Indicators

BuildPiper uses color-coded indicators to represent the current state of each pipeline stage.

| Status | Color | Description |
|---------|--------|-------------|
| **SUCCESS** | 🟩 Green | Stage completed successfully |
| **APPROVAL REQUIRED** | 🟪 Purple | Stage awaits manual approval |
| **FAILED** | 🟥 Red | Stage or task error, logs available for review |

These statuses provide an instant understanding of the overall **pipeline health** and help identify where intervention might be needed.

---

## Step 6: Verify Execution Summary

At the top of every pipeline’s detailed view, you’ll find the **Execution Summary**, which includes:

- **Triggered By:** Indicates whether the pipeline was started manually or automatically.  
- **Execution Time & Duration:** Total time taken for the complete pipeline run.  
- **Last Run Date & Time:** Timestamp of the most recent execution.  
- **Overall Pipeline Status:** Final state after all stages are executed (Success, Failed, or Approval Required).

This section provides a concise **CI/CD overview** for tracking and auditing pipeline performance.

![alt](https://github.com/user-attachments/assets/a462ad5a-0bf5-4bf3-b350-1cefc26ae998)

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
| 4 | View Logs | Inspect build/deploy logs for debugging |
| 5 | Understand Status Indicators | Identify success, failure, or approval requirements |
| 6 | Verify Execution Summary | Check overall health and execution metadata |

---

## Tips for Students

- **Study the flow:** Understand how each stage feeds into the next.  
- **Logs first:** Always check stage logs for any pipeline failure.  
- **Track approvals:** If a stage halts, confirm whether manual approval is pending.  
- **Monitor time:** Keep an eye on job durations — unusual delays can signal build issues.  
- **Reuse pipelines:** Clone existing pipelines when building new ones for similar services.

---

**Author:** BuildPiper Training Team