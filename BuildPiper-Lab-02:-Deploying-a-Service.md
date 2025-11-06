## Overview
In this lab, you'll learn how to **deploy a service** in BuildPiper using the Deployment Dashboard.  
You’ll trigger a deployment, track progress, and verify if the pods are up and healthy — step-by-step with screenshots.

---

## Prerequisites

Before deploying, ensure:
- ✅ You have access to the **BuildPiper Dashboard**  
- ✅ A **build artifact** (image) is available from the previous lab  

---

## Step-by-Step: Deploy a Service

### **Step 1: Navigate to the Deployment Dashboard**

From the BuildPiper dashboard:
> **Application → Service Overview → Your Project → Application → ENV Deployment Details**

Here, you can view:
- The **list of services** under the selected environment  
- Their **current version** and **deployment status**  
- Icons for triggering **Build** or **Deploy** actions  

💡 *Tip:* Hover over each icon to view what action it performs (Build, Deploy, Edit Config, etc.)

![Dashboard](https://github.com/user-attachments/assets/bda36a7f-4dcb-45a4-98b5-0915d2ca0a7f)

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

`Fantastic Team, We hope everyone has successfully completed the deployment of Backend-DB Service.`