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

### **Step 1: Open the Service Build Details**

Navigate to:
> **Application → Service Overview → Your Project → Application → ENV Build Details**

![Step 1 - Build Details](./images/BuildPiper_Lab01_Step1.png)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9e7f451a-dbc2-429e-b17e-d2a116f0009f" />

---

### **Step 2: Trigger a Build**

Once the “Trigger a new Build” window opens:

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f3dd6159-4a12-4a72-815c-2d1518ef6648" />

Perform the following:
1. Select the **Branch Name** you want to build.
2. Enter a **Tag Name** (optional).
3. Click **Trigger Build** to start the process.

*Tip:* If unsure, leave tag/branch fields default — BuildPiper auto-selects the latest configuration.

---

### **Step 3: Monitor Build Status**

After triggering, scroll to **Last Build Details** to monitor progress.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9e83195e-907e-4fb9-812b-1701b4be20e8" />

- Click on the **Build #** link to open the console log view.
- Watch for the **SUCCESS** or **FAILED** status in the build summary.

---

### **Step 4: View Build Logs**

Click the Build Number to open the **Build Logs** window.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/5d06674c-13cd-4d9e-ab45-3e16788dfd82" />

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
