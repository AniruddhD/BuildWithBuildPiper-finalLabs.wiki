## Objective
In this lab, we’ll explore **how to monitor, debug, and analyze deployments in BuildPiper**.  
You’ll learn to:
- Check application **logs**
- Analyze **deployment performance and health**
- Use **reporting insights** to troubleshoot faster

This ensures you have complete visibility into your application lifecycle.

---

## Step 1: Navigate to the Deployment Monitoring Dashboard

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b8c4ddd9-dbe6-4118-854d-ccdbd016e95c" />

1. Go to the **Manage Application** section.  
2. Select the application you’ve deployed (for example, `team-a-frontend-app`).
3. Navigate back to the **Monitoring Icon** in the top-right panel.
- Here, BuildPiper provides analytics on:
  - Deployment performance
  - Auto-scaling behavior
  - Resource utilization
  - Failure events and trends

> **Tip:** Use these insights to identify recurring issues or performance degradation across deployments.

> **Pro Tip:** The Monitoring Dashboard gives you real-time insights into pod scheduling, container readiness, and rollout status — your one-stop observability center.

---

## Step 2: Analyze Deployment Status

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/e332105a-7a42-4cbe-8daf-d9b533727c89" />

- The **Deployment Status** tab shows the overall rollout summary.
- You can view:
  - **Pods Ready Count**
  - **Deployment Conditions**
  - **Replication Status**
  - **Namespace** and **Deployment Time**

.

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/4bf281a4-01aa-46ba-99e2-005a5b59bc8c" />

- The **Container Status** tab shows the overall Insights.
- You can view:
  - **Container Name**
  - **Status (Running / Waiting / Terminated)**
  - **Restart Count**
  - **Last State Message**

* When the deployment shows **Success**, it means your MS (Microservice) is up and healthy.
---

## Step 3: Inspect Pods Status

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/65420db5-1ef8-4019-b364-95e36d537229" />

1. Switch to the **Pods Status** tab.
2. Here, you can view detailed pod information such as:
   - **Pod Name**
   - **CPU & Memory Utilization**
   - **Pod Conditions** (Initialized, Ready, ContainersReady, PodScheduled)
3. All conditions marked as ✅ True indicate a healthy pod.

> **Observation:** If a pod fails, check which condition is False — it usually points to configuration or image issues.

---

## 🧾 Step 4: View and Analyze Logs

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/783f48ec-d06d-4e85-908f-4905a8b0cd5c" />

- Click on the **Logs** tab within the Pod details view.
- This displays container logs directly from the Kubernetes layer.
- You can use this view to:
  - Trace errors and exceptions
  - Monitor app startup events
  - Validate successful configuration loads

> **Best Practice:** Always review logs after every deployment — it’s your first line of defense when debugging.

---

## Step 5: Summary

By the end of this lab, you should be able to:
- Access and interpret **deployment and pod statuses**
- Retrieve and analyze **application logs**
- Leverage **BuildPiper’s analytics** to make informed debugging decisions

> “Monitor proactively, debug intelligently, and deploy confidently.” – Your future self, after mastering BuildPiper Debugging 😉

---

## Outcome

You’ve successfully:
- Monitored deployment rollout progress  
- Analyzed pod readiness and performance  
- Retrieved logs for debugging and validation  

