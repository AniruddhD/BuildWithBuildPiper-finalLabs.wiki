## Overview
This guide explains how to **trigger a new build** for the service in **BuildPiper**.  
Follow the step-by-step instructions below to build, monitor, and verify your service image successfully.

---

## Before You Begin
Make sure you have the following prerequisites ready:

- ✅ Access to **BuildPiper Dashboard**
- ✅ Correct **Project and Service permissions**
- ✅ Configured **Git Repository**
- ✅ Valid **Dockerfile path** defined in environment configuration

---

## Step-by-Step: Trigger a New Build

![application](https://github.com/user-attachments/assets/fbc5481e-8000-4acb-a5be-baed40c0efb3)

- ** first go to Application Menu **
- ** Then select Service Overview **
- ** Then select your service **

### Step 1: Navigate to the Dashboard

When you open the application, you’ll land on the **main dashboard** — this is your central control panel where you can view system health, recent activities, and quick-access shortcuts.

You’ll typically see:
- **Top navigation bar** – includes menu items like *Home*, *Projects*, *Settings*, etc.  
- **Left sidebar** – contains categorized sections such as *Resources*, *Services*, or *Monitoring*.  
- **Central view area** – displays the currently selected page or resource.  
- **User profile section** – usually at the top right, where you can manage account preferences or sign out.

![Dashboard](https://github.com/user-attachments/assets/9e7f451a-dbc2-429e-b17e-d2a116f0009f)

---

### **Step 2: Trigger a Build**

Once the “Trigger a new Build” window opens:

![Trigger](https://github.com/user-attachments/assets/f3dd6159-4a12-4a72-815c-2d1518ef6648)

Perform the following:
1. Select the **Branch Name** you want to build.
2. Enter a **Tag Name** (optional).
3. Click **Trigger Build** to start the process.

*Tip:* If unsure, leave tag/branch fields default — BuildPiper auto-selects the latest configuration.

---

### **Step 3: Monitor Build Status**

After triggering, scroll to **Last Build Details** to monitor progress.

![Monitor](https://github.com/user-attachments/assets/9e83195e-907e-4fb9-812b-1701b4be20e8)

- Click on the **Build #** link to open the console log view.
- Watch for the **SUCCESS** or **FAILED** status in the build summary.

---

### **Step 4: View Build Logs**

Click the Build Number to open the **Build Logs** window.

![Logs](https://github.com/user-attachments/assets/5d06674c-13cd-4d9e-ab45-3e16788dfd82)

Here you can:
- View each build step (✅ Workspace Cleanup, ✅ Clone Repo, ✅ Build Image, ✅ Push Image)
- Check command outputs and Docker build stages
- Confirm completion when all steps are green

---

## Build Job Completed

If the final status shows **SUCCESS**, your build job has executed successfully!

---

## Pro Tips

- 🔹 Double-check **branch** and **tag** before triggering a new build.
- 🔹 Use **console logs** to debug failed builds.
- 🔹 For repeat builds, reuse the **same environment** configuration for consistency.

---
