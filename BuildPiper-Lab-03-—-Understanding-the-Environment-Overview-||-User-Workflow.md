## Objective
This guide explains how to use the **Environment Overview** section in **BuildPiper**.  
You’ll learn how to explore environments (DEV, QA, STAGING, PROD), view resource utilization, check deployed services, and inspect related configuration data.

---

## Step 1: Navigate to Environment Overview

- From the **left sidebar**, go to  
  `Application → Environment Overview`.

  Here, you can see a list of all environments configured under your project.  
  Each environment card displays:
  - **Cluster Name**
  - **Namespace**
  - **Type (e.g., DEV, STAGE, PROD)**
  - **Vault Token & Sonar status**
  - **Associated Service**
  - **Registry details**

![Overview](https://github.com/user-attachments/assets/96cac788-4f2a-4aeb-b131-40e5b3beeadb)

---

## Step 2: Select Your Environment

➡️ To explore an environment in detail, click on the **environment name** (for example, `dev`).

![Env](https://github.com/user-attachments/assets/e4207ce8-9d96-4673-a658-130c973271d7)

---

## Step 3: Open the Environment Dashboard

After selecting an environment (e.g., `dev`), you’ll see an **Environment Dashboard** view.  
This page visualizes **resource utilization** and high-level environment health metrics.

### The Dashboard Includes:
- **CPU Utilization of Namespace**
- **Memory Utilization of Namespace**
- **Top 3 Services with Highest CPU Usage**
- **Top 3 Services with Highest Memory Usage**

![alt](https://github.com/user-attachments/assets/e9933578-ab42-4a92-a009-bfdd6a2d7fbf)

Scroll down to see the **Top 3 Services with Highest CPU/Memory Usage** and other details

<img width="1364" height="567" alt="image" src="https://github.com/user-attachments/assets/6e47ef8e-7f4e-47bf-b476-b4361b9e618b" />


---

## Step 4: Check Associated Services

Next, click on the **Associated Services** tab.  
This tab lists all microservices deployed in the selected environment.

You can view:
- **Service Name / Status** (e.g., `astra` → Running, `bahubali` → Down)
- **Deployment Name**
- **Artifact or Branch**
- **Deployed By**
- **Action Buttons** (to stop/restart deployments)

✅ A green dot beside the service name means **Running**, while ⚠️ indicates **Down** or **Not Deployed**.

![alt](https://github.com/user-attachments/assets/09d64f67-1c6d-4e7c-a828-ea8f6dedf56f)

---

## Step 5: View Config Maps

Click on the **Config Maps** tab to view all Kubernetes config maps linked to this environment.

This tab shows:
- ConfigMap Names  
- ConfigMap Key Names  
- Buttons to **View Associated Services** or **Edit Configs**

You can switch between:
- **Grid View** – Friendly list format  
- **YAML View** – Raw YAML configuration view  

![alt](https://github.com/user-attachments/assets/8d2bc11e-5e05-4a22-b484-ee3ecf18ecaa)

---

## Step 6: View Secrets

Click on the **Secrets** tab to manage environment secrets.

This section lists all Kubernetes secrets related to this environment, showing:
- **Secret Name**
- **Secret Key Name**
- **Associated Services**

You can also:
- Add a new secret via **Add Secret** button.
- Switch to **BuildPiper managed secrets** for easier rotation and management.

![alt](https://github.com/user-attachments/assets/984b1539-851e-438a-a516-f5f17bf93ec0)

---

## Step 7: Use Downtime Scheduler

Click on the **Downtime Scheduler** tab to configure scheduled downtime for an environment.

This is useful for maintenance windows or non-peak hours.

**Options include:**
- Add a scheduler  
- Define start/end time  
- Automate environment stop/start  

![alt](https://github.com/user-attachments/assets/6c570f8d-a0b6-4d44-9f5c-dc18980e4e0b)

---

## ✅ Final Overview

You’ve now explored the complete **Environment Overview** workflow.  
From here, you can monitor service health, check resource metrics, view configs, and manage secrets — all from a single dashboard.

---

## Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Environment Overview | Access all environments for the project |
| 2 | Click Environment | Open detailed environment dashboard |
| 3 | View Dashboard | Check CPU & Memory utilization |
| 4 | Associated Services | See all running/deployed microservices |
| 5 | Config Maps | Review and manage environment config data |
| 6 | Secrets | Manage sensitive environment variables |
| 7 | Downtime Scheduler | Configure maintenance windows |

---

## Tips for Students

- **DEV** is typically used for internal testing — you’ll deploy here first.  
- Monitor **CPU/Memory** charts regularly to identify performance issues.  
- Always confirm config maps and secrets before triggering deployments.  
- For production environments, review the **Downtime Scheduler** before applying any changes.

---

**Author:** BuildPiper Training Team