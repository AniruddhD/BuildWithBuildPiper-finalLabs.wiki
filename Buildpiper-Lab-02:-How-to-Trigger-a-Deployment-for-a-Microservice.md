This guide explains how to trigger a **deployment** for any microservice in **BuildPiper**, step-by-step.  
Even if you’re completely new, follow each step carefully — screenshots and actions are provided for clarity.

---

## Prerequisites

Before deploying, ensure:
- ✅ You have access to the **BuildPiper Dashboard**  
- ✅ A **build artifact** (image) is available from the previous lab  

---

## Step 1: Navigate to the Service Overview

After logging into the BuildPiper Dashboard, go to the **left-hand side menu** and click on:

**Application → Service Overview**

Here you’ll see all microservices under your selected application (for example, `rebit-training`).

![alt](https://github.com/user-attachments/assets/db930c21-6112-4b7d-a4d7-ba7088d7a1cb)

---

## Step 2: Locate Your Microservice

From the list of microservices, find the one you want to deploy — for example, **ASTRA**.

The card displays:
- **Build Status** (latest build result)
- **Deploy Status** (latest deployment result)
- **Environment** (e.g., DEV)

➡️ Once identified, look at the **bottom right corner** of the microservice card — you’ll see several icons.

📌 **Click on the “Deploy” icon** (📤) to trigger the deployment.

![alt](https://github.com/user-attachments/assets/921d37ef-090f-4214-95b6-e0bc7163d6f6)


---

## Step 3: Open the Trigger Deployment Window

After clicking the deploy icon, a pop-up window titled **“Trigger a New Deploy”** will appear.

In this window:

- **Environment (Env):** Confirms which environment (like `DEV`) you’re deploying to.  
- **Sub Env:** Indicates the sub-environment (if configured).  
- **Tag:** Choose which image tag or version to deploy.  
- **Provide Custom Tag:** You can also manually type a custom image tag.  
- **Fetch tags from BP:** Keep this toggle set to **Yes** to fetch tags automatically.

➡️ After reviewing, click **Trigger Deploy** to start the deployment.

![alt](https://github.com/user-attachments/assets/5bede2fb-49a5-4b86-a2c7-2eb0e8db1c2e)

---

## Step 4: Monitor Deployment Progress

Once the deployment starts, you’ll see live progress in the **Last Deploys Details** section.  
It shows the steps being executed in sequence, along with their durations and current status.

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


--------------------------

--

## Step-by-Step: Deploy a Service

### **Step 1: Navigate to the Deployment Dashboard**

From the BuildPiper dashboard:
> **Application → Service Overview → Your Microservice → ENV Deployment Details**

Here, you can view:
- The **list of services** under the selected environment  
- Their **current version** and **deployment status**  
- Icons for triggering **Build** or **Deploy** actions  

💡 *Tip:* Hover over each icon to view what action it performs (Build, Deploy, Edit Config, etc.)

![Dashboard](https://github.com/user-attachments/assets/ab84aae9-6366-4f09-a847-349a1a99b995)

---

### **Step 2: Trigger a Deployment**

Click on the **Deploy Icon** beside your target service.

This opens the **“Trigger a New Deployment”** window.

Here’s what to fill:
1. **Build Tag / Version:** Select the image tag you want to deploy.  
2. **Environment:** Confirm the correct target environment.   
3. Click **Deploy Now** to trigger deployment.

💡 *Pro Tip:* Always verify that the image tag corresponds to a successful build from the previous lab.

![Trigger](https://github.com/user-attachments/assets/72773d02-44dd-4d32-a2fe-ff2f162ada17)

---

### **Step 3: Monitor Deployment Progress**

Once triggered, the **Last Deployment Details** section shows real-time updates.

You can monitor:
- **Current Status:** (e.g., *In Progress*, *Successful*, *Failed*)  
- **Deployment ID** — Click it to view logs.  
- **Timestamp** of the last deployment.

![Monitor](https://github.com/user-attachments/assets/f7d75367-a317-4d01-94c1-3cac05c6f594)

---

### **Step 4: View Deployment Logs**

Click the **Deployment ID** to open the logs console.

Here you’ll find:
- Pod creation and scaling details  
- Image pull information  
- ReplicaSet rollout progress  
- Any errors or warnings  

✅ Deployment is **successful** when all stages complete without errors.

![Logs](https://github.com/user-attachments/assets/ac0dafb5-c0e7-4a94-8880-265af706c354)

---

### **Step 5: Open Monitoring (Quick Health Check)**

After logs look good, open the **Monitoring / Pod Status** view to confirm runtime health and pod readiness.  
This screen gives a cluster-level view (deployment donut + pod matrix) and lets you quickly verify the rollout and pod metrics.

* Click **Monitor Icon** for view detailed monitoring:

What to check here:
- **Deployment ring / donut** — number of pods ready vs desired.  
- **Current Deployment** card — shows the active revision and success status.  
- **Deployment Conditions** (Available / Progressing) — green ✅ means deployment has minimum availability and rollout is OK.  
- **Pods Status** tab — view individual pod CPU/memory, labels, and readiness conditions.

*Pro tip:* Use this screen for a quick visual verification before declaring the deployment "done". 
If anything looks off (e.g., replica count mismatch or pod not ready), jump back to logs immediately.

![Pods](https://github.com/user-attachments/assets/b8d4f347-7995-492d-b2de-e917b8cb6f6b)

---

### **Step 6: Verify Deployment in Environment**

When click on monitoring icon this window will appear:

Check:
- All pods are in **Running** or **Ready** state  
- No CrashLoopBackOff or ImagePull errors  
- Application endpoint is reachable  

![Verify](https://github.com/user-attachments/assets/5d61c633-e24a-4844-add9-1813494dabc1)

.

![Verify2](https://github.com/user-attachments/assets/91e177ea-97dd-4ac4-833b-825ae3e4fc81)

---

## Deployment Completed Successfully

Once all pods are running and BuildPiper shows a **green success status**, your deployment is live! 🎉

---

## Pro Tips

- 🔹 Always cross-check the **namespace and image tag** before deploying.  
- 🔹 Use **rolling deployments** for production — it minimizes downtime.  
- 🔹 Check **logs immediately** if status changes to *Failed*.  
- 🔹 Maintain consistent **naming conventions** for your builds and environments.

---

`Fantastic Team, We hope everyone has successfully completed the deployment of Service.`