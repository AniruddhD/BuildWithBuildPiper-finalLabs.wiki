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

## Step 2: Trigger a Pipeline:

* Click on **Trigger** button of your respective team pipeline to start execution of pipeline 

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/7562bfff-f36c-4c95-b078-7fc6e5530c2b" />

* Click refresh icon to fecth  the latest execution of pipeline:

<img width="1366" height="588" alt="image" src="https://github.com/user-attachments/assets/d8da3653-fca9-4318-a08c-4825867ff6bd" />

* The **Queue** status changes to **Running**, indicating that the pipeline execution has started.

<img width="1366" height="585" alt="image" src="https://github.com/user-attachments/assets/58584b68-f8c4-4b07-8caa-ec28ed318936" />

## Step 3: View detail execution of your pipeline:

* Click on  your respective team pipeline name (e.g., `KANTARA-Pipeline`) for a detailed view.  

![alt](https://github.com/user-attachments/assets/5f5108a5-f1a8-4f26-a505-71729acc6b8c)

* It shows execution of each stage:

<img width="1366" height="566" alt="image" src="https://github.com/user-attachments/assets/b20baa18-8fec-49b5-a1d1-6b1ee109447a" />

* Click on expand to check the all stages performed in your job:

<img width="1366" height="568" alt="image" src="https://github.com/user-attachments/assets/06a4914e-4372-4aed-a1cd-adfc271392d4" />

<img width="1365" height="579" alt="image" src="https://github.com/user-attachments/assets/b5a0106f-4f9e-4a75-9e7b-9fb89a4929a1" />

---

## Step 4: View Logs for Each Stage

* Click on page icon to see the detailed log of each task

<img width="1366" height="576" alt="image" src="https://github.com/user-attachments/assets/c452fb95-fdd9-4a06-8925-10f3925b7aae" />

---

In next tab Logs page will open where we can check logs of each page

<img width="1366" height="558" alt="image" src="https://github.com/user-attachments/assets/2b7712c0-665c-4427-a5ea-f4412b165858" />

---

## Step 5: After execution of each stage the pipeline will be succssful as shown below.

<img width="1366" height="577" alt="image" src="https://github.com/user-attachments/assets/7e11c28c-78f8-4e6f-83f9-bb8448eecdc4" />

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
| 3 | Trigger Pipeline  |
| 4 | Inspect Pipeline | Open detailed visual representation |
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