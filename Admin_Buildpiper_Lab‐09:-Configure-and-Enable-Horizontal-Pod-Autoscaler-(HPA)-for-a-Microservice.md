## 🎯 Objective
This lab demonstrates how to configure and enable the **Horizontal Pod Autoscaler (HPA)** for a microservice within BuildPiper.  
You’ll learn how to set scaling rules, monitor pod replication status, and configure **time-based HPA policies** for optimized resource utilization.

By the end of this lab, you will:
- Configure and enable HPA for a specific environment.
- Understand autoscaling thresholds and resource limits.
- Validate scaling behavior in real-time.
- Implement and verify time-based HPA scheduling.

---

## 🧭 Step 1: Navigate to Application Menu

From the BuildPiper dashboard sidebar, go to **Application → Service Overview**.  
This section lists all available microservices under your selected application.

> **Action:** Select the desired service (e.g., `astra-service`) to configure autoscaling.

![Step 1 - Application Menu](https://github.com/user-attachments/assets/0a4b86fe-4da1-47f4-a546-e4de3cdcdd49)
.
![alt](https://github.com/user-attachments/assets/230e7fb7-fb78-46a3-bd57-b658f2951107)

---

## 🧩 Step 2: Open Environment Deploy Details

After selecting your service, open the **Environment Deploy Details** tab.  
This view provides complete deployment information for the selected environment (e.g., `dev`, `qa`, or `prod`).

> Here you’ll find the **HPA Configuration** section that controls pod scaling.

![alt](https://github.com/user-attachments/assets/d39c298e-f7a5-4f4d-922a-6e3c513d9752)
.
![alt](https://github.com/user-attachments/assets/69b10267-5504-4673-94e7-b3759f62547d)

---

## ⚙️ Step 3: Access HPA Configuration

Scroll down and locate the **Horizontal Pod Autoscaler (HPA)** section.  
Click **Edit Configuration** to define scaling parameters.

![Step 3 - HPA Configuration](https://github.com/user-attachments/assets/9a976127-8244-4dfb-a1db-caf178492427)

---

## 🧱 Step 4: Configure HPA Parameters

In the configuration form, define the following values:

| Parameter | Description | Example |
|------------|--------------|----------|
| **Minimum Pods** | Minimum number of replicas | `1` |
| **Maximum Pods** | Maximum number of replicas allowed | `3` |
| **Target CPU Utilization** | CPU threshold to trigger scaling | `70%` |
| **Target Memory Utilization** | Memory threshold to trigger scaling | `75%` |

> **Action:** Click **Save Configuration** to apply HPA rules.

![Step 4 - Configure HPA Parameters](https://github.com/user-attachments/assets/759d8972-8197-45d4-875d-5e483a5167af)

---

## 🧩 Step 5: Enable HPA

After saving, toggle **Enable HPA** to activate it for your selected microservice.  
The toggle ensures that scaling operations are now managed automatically by Kubernetes.

> Once enabled, BuildPiper begins monitoring pod metrics in real time.

![Step 5 - Enable HPA](https://github.com/user-attachments/assets/2fd8d1e7-cb8f-4fb4-9bb6-29023652194d)

---

## 🔍 Step 6: Verify HPA Activation

You’ll now see a confirmation message such as:  
✅ *“HPA configuration enabled successfully.”*

Additionally, the HPA status changes from **Disabled → Enabled**, confirming that your autoscaler is active.

![alt](https://github.com/user-attachments/assets/9106bbe7-ab63-4be6-ab9d-c093d069675e)
.
![alt](https://github.com/user-attachments/assets/00d30a19-2522-452f-9ae5-873b4a33fecb)
.
![alt](https://github.com/user-attachments/assets/c0613dd7-c17b-4473-a693-20a38b1ec140)

---

## 🧾 Step 7: Monitor Scaling Behavior

Go back to the **Environment Overview** and observe the **Pod Summary** section.  
When load increases, the pod count will automatically scale up.

> Example: From **1 Pod → 2 Pods**, depending on the threshold values you set earlier.

> 💡 *Note:* Scaling back down occurs automatically once resource usage drops below the threshold.

![Step 7 - Monitor Scaling Behavior](https://github.com/user-attachments/assets/a527919b-a7db-44d6-952a-9c0f57132022)

---

## 📊 Step 8: View HPA Metrics

Under the **Monitoring** tab, you can view CPU and Memory usage graphs.  
These help verify when and why autoscaling events are triggered.

- Green line → Current CPU utilization  
- Blue line → Target utilization threshold

This provides insight into how effectively the HPA manages scaling operations.

![Step 8 - View Metrics](https://github.com/user-attachments/assets/5881cacc-8bae-40a5-9348-4a1e956d30f4)

---

## ⏰ Step 9: Configure Time-Based HPA

In some environments, scaling can be automated based on **specific time ranges**.  
To configure it:

1. Enable **Time-Based HPA**
2. Specify **Start Time** and **End Time**  
   Example: *Start: 09:00 | End: 19:00*
3. Define desired **Replica Count** for that period  
4. Click **Save Configuration**

> This ensures predictable scaling behavior during peak business hours or nightly workloads.

![Step 9 - Time-Based HPA](https://github.com/user-attachments/assets/92a2c49b-61dd-4266-87ba-9b79d1d156e4)
.
![alt](https://github.com/user-attachments/assets/d6073298-cb8a-4720-bbed-1e7f20b3e81e)

---

## 📈 Step 10: Verify Default HPA Scaling

Return to your **Deployment Dashboard** and check pod scaling activity during the configured time slot.

> You’ll see status like:  
> “Current Replicas: 2 | Desired Replicas: 2”  
> confirming that **HPA** are functioning correctly.

![Step 10 - Verify Time-Based Scaling](10.png)

---

# ✅ Final Result

You’ve successfully configured and validated the **Horizontal Pod Autoscaler (HPA)** for your BuildPiper microservice.  
Your deployment now scales intelligently based on both **real-time resource metrics** and **scheduled policies**.

### 🎯 Key Achievements:
- Configured standard and time-based HPA policies  
- Verified automatic pod scaling  
- Observed real-time CPU/Memory thresholds  
- Ensured service stability under variable load conditions  

---

# 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Application | Access service overview |
| 2 | Open Deploy Details | View HPA configuration area |
| 3 | Configure HPA | Set scaling parameters |
| 4 | Enable HPA | Activate autoscaler |
| 5 | Monitor Scaling | Observe pod count changes |
| 6 | View Metrics | Track CPU/Memory performance |
| 7 | Configure Time-Based HPA | Automate scaling by schedule |
| 8 | Validate | Confirm active replicas |

---

# 💡 Tips for Students

- ⚙️ **Start small:** Begin with a min=1 and max=3 replica range for testing environments.  
- 🧠 **Understand metrics:** Monitor CPU/Memory trends before setting thresholds.  
- 🧾 **Avoid frequent scaling:** Set appropriate cooldowns to prevent rapid up/down pod changes.  
- 🕒 **Use time-based HPA** for predictable workloads like business hours.  
- 🚀 **Combine with monitoring:** Always validate HPA impact using metrics dashboards.  
- 🔍 **Debug scaling issues:** Check pod events under Kubernetes logs if scaling doesn’t trigger.  
- 💬 **Communicate with Dev teams:** Align thresholds with application performance requirements.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Autoscaling Configuration Workflow  

---