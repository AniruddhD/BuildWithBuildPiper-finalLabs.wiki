## Overview
This guide explains how to **trigger a new build** for the service in **BuildPiper**.  
Follow the step-by-step instructions below to build, monitor, and verify your service image successfully.

---

## Before You Begin
Make sure you have the following prerequisites ready:

- ✅ Access to **BuildPiper Dashboard**
- ✅ Correct **Project and Service permissions**

---

## Step-by-Step: Trigger a New Build

- **first go to Application Menu**
- **Then select Service Overview**
- **Then select your service**
- **here you will see Build and Deploy status**

![application](https://github.com/user-attachments/assets/04fc991a-1827-41c4-a900-229fba6ba8f9)
---
### Step 1: Navigate to the Dashboard

When you open the application, you’ll land on the **main dashboard** — this is your central control panel where you can view system health, recent activities, and quick-access shortcuts.

You’ll typically see:
- **Top navigation bar** – includes menu items like *Home*, *Projects*, *Settings*, etc.  
- **Left sidebar** – contains categorized sections such as *Resources*, *Services*, or *Monitoring*.  
- **Central view area** – displays the currently selected page or resource.  
- **User profile section** – usually at the top right, where you can manage account preferences or sign out.

![Dashboard](https://github.com/user-attachments/assets/a452ebce-84ff-46ff-a5ff-fe1f314eafc4)


---

### **Step 2: Trigger a Build**

Once the “Trigger a new Build” window opens:

Perform the following:
1. Select the **Branch Name** you want to build.
2. Enter a **Tag Name** (optional).
3. Click **Trigger Build** to start the process.

*Tip:* If unsure, leave tag/branch fields default — BuildPiper auto-selects the latest configuration.


![Trigger](https://github.com/user-attachments/assets/f3dd6159-4a12-4a72-815c-2d1518ef6648)

---

### **Step 3: Monitor Build Status**

After triggering, scroll to **Last Build Details** to monitor progress.

- Click on the **Build #** link to open the console log view.
- Watch for the **SUCCESS** or **FAILED** status in the build summary.


![Monitor](https://github.com/user-attachments/assets/101f8a0b-2c2e-4e22-8c46-c3ff4fa6eee0)


---

### **Step 4: View Build Logs**

Click the Build Number to open the **Build Logs** window.

Here you can:
- View each build step (✅ Workspace Cleanup, ✅ Clone Repo, ✅ Build Image, ✅ Push Image)
- Check command outputs and Docker build stages
- Confirm completion when all steps are green


![Logs](https://github.com/user-attachments/assets/1ddfebd5-16ad-4639-bd8d-c13df673d1cb)

---

## Build Job Completed

If the final status shows **SUCCESS**, your build job has executed successfully!

---

## Pro Tips

- 🔹 Double-check **branch** and **tag** before triggering a new build.
- 🔹 Use **console logs** to debug failed builds.
- 🔹 For repeat builds, reuse the **same environment** configuration for consistency.

---
