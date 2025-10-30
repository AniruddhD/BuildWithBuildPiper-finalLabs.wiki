## Objective
In this lab, we’ll explore the **Environment Overview** section of the BuildPiper platform.  
You’ll learn how to navigate to the environment dashboard, monitor CPU & memory utilization, and view environment-level metrics for better observability and management.

---

## Step 1: Navigate to Environment Overview

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/a9f127a1-3f61-4785-8906-4054e3dba11c" />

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

---

## Step 2: Select Your Environment

- In this section, locate your environment card — for example, **`dev`**.
- Click on the **`dev`** environment to open its detailed view.

---

## 🧠 Step 3: View Environment Dashboard

Once you click on `dev`, the **Environment Dashboard** opens up.  
This dashboard provides visual insights into resource utilization.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/d98244f0-b0bc-49e3-aeb6-0923cf32cee6" />

### You can observe:
- **CPU Utilization of Namespace**
  - Displays total allocated vs utilized CPU cores.
  - Helps identify resource-heavy services.
- **Memory Utilization of Namespace**
  - Shows memory consumption across services.
  - Enables capacity planning and optimization.

Below the charts, you’ll find:
- **Top 3 Services with Highest CPU Utilization**
- **Top 3 Services with Highest Memory Utilization**

These insights help you monitor which microservices are consuming more resources.

---

## Step 4: Associated Tabs Overview

On the top navigation bar within the environment dashboard, you’ll see:
- **Environment Dashboard** — overall utilization & metrics  

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/948ee360-c822-4973-8ef9-6a0bd4b773a7" />

.

- **Associated Services** — lists all services linked to this environment  

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b24a5a3e-f242-4480-b64f-1f71690bab72" />

.

- **Config Maps** — view environment-specific configurations  

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/96284138-f335-479f-9611-2acca77aef6d" />

.

- **Secrets** — manage credentials securely  

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/77e57234-4174-42df-b73e-0c3d0e13a355" />

.

- **Downtime Scheduler** — plan controlled downtime for maintenance  

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/660e95f8-5af4-4333-8b67-4fa1e1b1cd8e" />

.

Each tab provides a unique layer of visibility and control over your deployment ecosystem.

---

## Summary
The **Environment Overview** in BuildPiper gives you a centralized, visual, and data-driven snapshot of all your environments.  
From here, DevOps engineers can quickly assess system health, manage configurations, and track performance metrics at a namespace level — all without jumping between tools.

---

> **Pro Tip:**  
> Make it a habit to check the **Environment Dashboard** before and after each deployment.  
> It’s a quick sanity check to confirm your services are performing optimally and your environment is stable.

---