## Objective
In this lab, we’ll explore the **Environment Overview** section of the BuildPiper platform.  
You’ll learn how to navigate to the environment dashboard, monitor CPU & memory utilization, and view environment-level metrics for better observability and management.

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

![Overview](https://github.com/user-attachments/assets/bd3edb9a-50d5-48a4-8c5f-825e11a0f9a7)

---

## Step 2: Select Your Environment

- In this section, locate your environment card — for example, **`dev`**.
- Click on the **`dev`** environment to open its detailed view.

![Env](https://github.com/user-attachments/assets/27109774-e98f-455a-b6e6-faa86224098b)


---

## 🧠 Step 3: View Environment Dashboard

Once you click on `dev`, the **Environment Dashboard** opens up.  
This dashboard provides visual insights into resource utilization.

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

![Dashboard](https://github.com/user-attachments/assets/5c40fe91-f265-4a4c-857a-ea25d4f823c6)

---

## Step 4: Associated Tabs Overview

On the top navigation bar within the environment dashboard, you’ll see:
- **Environment Dashboard** — overall utilization & metrics  

![Tabs](https://github.com/user-attachments/assets/e3329db1-be1a-4b5e-adc7-19dbf822f356)

.

- **Associated Services** — lists all services linked to this environment  

![Services](https://github.com/user-attachments/assets/b24a5a3e-f242-4480-b64f-1f71690bab72)

.

- **Config Maps** — view environment-specific configurations  

![Maps](https://github.com/user-attachments/assets/e3bfaf43-40ea-4558-82c4-2a3719cdc045)

.

- **Secrets** — manage credentials securely  

![Secrets](https://github.com/user-attachments/assets/2c534570-053f-416a-a25c-be7959fceace)

.

- **Downtime Scheduler** — plan controlled downtime for maintenance  

![Downtime](https://github.com/user-attachments/assets/77dfe634-10fa-4233-9d59-dbe56c4e11ba)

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