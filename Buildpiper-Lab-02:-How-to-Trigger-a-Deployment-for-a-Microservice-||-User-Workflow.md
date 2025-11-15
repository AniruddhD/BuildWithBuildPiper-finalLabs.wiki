This guide explains how to trigger a **deployment** for any microservice in **BuildPiper**, step-by-step.  
Even if you’re completely new, follow each step carefully — screenshots and actions are provided for clarity.

---

## Prerequisites

Before deploying, ensure:
- ✅ You have access to the **BuildPiper Dashboard**  
- ✅ A **build artifact** (image) is available from the previous lab  

---

## Step 1: Navigate to the Service Overview

After successfully logging in to BuildPiper, the user will be redirected to the User Dashboard.

From the left-hand side menu of User dashboard , navigate to:
**Application → Service Overview**

Here you’ll see all microservices under your selected application (for example, `rebit-training`).

![alt](https://github.com/user-attachments/assets/db930c21-6112-4b7d-a4d7-ba7088d7a1cb)

---

## Step 2: Locate Your Microservice

From the list of microservices, locate your team MS i.e. named as **team-name** the one you want to deploy — for example, **ASTRA**.

Click on (^) expand icon to open the Microservice card.

<img width="1363" height="583" alt="image" src="https://github.com/user-attachments/assets/1d0f8d2b-6ffa-4304-8f31-ba2467bb992e" />


The card displays:
- **Build Status** (latest build result)
- **Deploy Status** (latest deployment result)
- **Environment** (e.g., DEV)

➡️  Go to the **bottom right corner** of the microservice card — you’ll see several icons.

📌 **Click on the “Deploy” icon** (📤) to trigger the deployment.

![alt](https://github.com/user-attachments/assets/921d37ef-090f-4214-95b6-e0bc7163d6f6)


---

## Step 3: Open the Trigger Deployment Window

After clicking the deploy icon, a pop-up window titled **“Trigger a New Deploy”** will appear.

In this window:
  
- **Tag:** Choose which image tag or version to deploy.  
- **Provide Custom Tag:** You can also manually type a custom image tag.  
- **Fetch tags from BP:** Keep this toggle set to **Yes** to fetch tags automatically from Buildpiper database.

➡️ After reviewing, click **Trigger Deploy** to start the deployment.

<img width="1366" height="573" alt="image" src="https://github.com/user-attachments/assets/292e1d7e-495a-4975-9fd0-307c6edfd955" />

---

## Step 4: Monitor Deployment Progress

Once the deployment starts, you’ll see live progress in the **Last Deploys Details** section. 

Click on refresh icon as shown in below image. 

It shows the steps being executed in sequence, along with their durations and current status.

<img width="1366" height="573" alt="image" src="https://github.com/user-attachments/assets/cf429f08-0eba-4aab-aa58-a1540367b02b" />

<img width="1365" height="580" alt="image" src="https://github.com/user-attachments/assets/e058da30-c3c1-4cdc-8885-395a88c986e8" />

The typical steps include:
1. Pre Hooks Executing  
2. Deployment Manifest Creation  
3. Pod Shift  
4. Kubernetes Deployment Manifest Apply  
5. K8s Rollout Validation  
6. Post Hook  

If all steps are marked with green checkmarks, the deployment is progressing successfully.

➡️ To view logs, click on **Deploy #<number>** (for example, `Deploy #10`).

![alt](https://github.com/user-attachments/assets/88da26c0-910c-4983-b1ad-1ec432fd9f92)

---

## Step 5: View Deployment Logs

After clicking the deployment number, you’ll be taken to the **Deployment Console View**.

Here you can see:
- Live logs for each deployment step.
- The current deployment phase.
- Overall status and time duration.

✅ Each successful stage will be marked with a **green checkmark** at the top.

When all steps complete and the final status reads **SUCCESS**, your deployment has been completed successfully.


![alt](https://github.com/user-attachments/assets/ac902eb4-17a8-4df8-9b5a-09028dae83a6)

---

## ✅ Final Result

If your deployment status is **SUCCESS**, your microservice has been successfully rolled out in the selected environment.

🎯 **You’ve just completed a successful deployment via BuildPiper!**

---

## Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Go to Service Overview | Access your microservice list |
| 2 | Click Deploy Icon | Open the deploy window |
| 3 | Configure Tag | Select or add image tag |
| 4 | Trigger Deployment | Start the deploy process |
| 5 | Monitor Progress | View logs and activity |
| 6 | Verify Success | Ensure final status is green |

---

## Tips for Students

- Always confirm the **environment** (DEV, QA, or PROD) before triggering.  
- If multiple tags are listed, pick the latest **successful build tag**.  
- You can recheck deployment logs anytime by reopening the service overview and clicking the **Deploy #ID** link.  
- Hover over any icon for a short tooltip explaining its function.

---

**Author:** BuildPiper Training Team