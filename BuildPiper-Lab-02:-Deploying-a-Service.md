## Overview
In this lab, you'll learn how to **deploy a service** in BuildPiper using the Deployment Dashboard.  
You’ll trigger a deployment, track progress, and verify if the pods are up and healthy — step-by-step with screenshots.

---

## Prerequisites

Before deploying, ensure:
- ✅ You have access to the **BuildPiper Dashboard**  
- ✅ A **build artifact** (image) is available from the previous lab  
- ✅ The correct **environment** (e.g., `dev`, `qa`, or `prod`) is selected  
- ✅ Kubernetes cluster connection is active and healthy  

---

## Step-by-Step: Deploy a Service
---

### **Step 1: Navigate to the Deployment Dashboard**

From the BuildPiper dashboard:
> **Application → Service Overview → Your Project → Application → ENV Deployment Details**

Here, you can view:
- The **list of services** under the selected environment  
- Their **current version** and **deployment status**  
- Icons for triggering **Build** or **Deploy** actions  

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/aef5771b-723b-4223-b63a-a045ca6ed55b" />

💡 *Tip:* Hover over each icon to view what action it performs (Build, Deploy, Edit Config, etc.)

---

### **Step 2: Trigger a Deployment**

Click on the **Deploy Icon** beside your target service.

This opens the **“Trigger a New Deployment”** window.

<img width="900" height="425" alt="Deployment Screenshot" src="https://github.com/user-attachments/assets/d93d7b15-7ea5-4261-bf52-0c68229503ca" />

Here’s what to fill:
1. **Build Tag / Version:** Select the image tag you want to deploy.  
2. **Environment:** Confirm the correct target environment.   
3. Click **Deploy Now** to trigger deployment.

💡 *Pro Tip:* Always verify that the image tag corresponds to a successful build from the previous lab.

---

### **Step 3: Monitor Deployment Progress**

Once triggered, the **Last Deployment Details** section shows real-time updates.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/92aeb682-1d7c-4c15-9777-218b16d70a1e" />

You can monitor:
- **Current Status:** (e.g., *In Progress*, *Successful*, *Failed*)  
- **Deployment ID** — Click it to view logs.  
- **Timestamp** of the last deployment.

---

### **Step 4: View Deployment Logs**

Click the **Deployment ID** to open the logs console.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/ad79fd86-9686-49a2-a763-6b19b6781ed1" />

Here you’ll find:
- Pod creation and scaling details  
- Image pull information  
- ReplicaSet rollout progress  
- Any errors or warnings  

✅ Deployment is **successful** when all stages complete without errors.

---

### **Step 5: Open Monitoring (Quick Health Check)**

After logs look good, open the **Monitoring / Pod Status** view to confirm runtime health and pod readiness.  
This screen gives a cluster-level view (deployment donut + pod matrix) and lets you quickly verify the rollout and pod metrics.

* Click **Monitor Icon** for view detailed monitoring:

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/3e44b07d-e58d-496f-bef2-0151ca1e96ee" />

What to check here:
- **Deployment ring / donut** — number of pods ready vs desired.  
- **Current Deployment** card — shows the active revision and success status.  
- **Deployment Conditions** (Available / Progressing) — green ✅ means deployment has minimum availability and rollout is OK.  
- **Pods Status** tab — view individual pod CPU/memory, labels, and readiness conditions.

*Pro tip:* Use this screen for a quick visual verification before declaring the deployment "done". If anything looks off (e.g., replica count mismatch or pod not ready), jump back to logs immediately.

---

### **Step 6: Verify Deployment in Environment**

When click on monitoring icon this window will appear:

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/62c2d062-dba7-4f53-9dcc-3d3f7ac8cac6" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8eef2787-22dd-4730-ad68-48b3e98c0b48" />

Check:
- All pods are in **Running** or **Ready** state  
- No CrashLoopBackOff or ImagePull errors  
- Application endpoint is reachable  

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

***

`Fantastic Team, We hope everyone has successfully completed the deployment of Backend-DB Service.