This guide walks you step-by-step through the **BuildPiper UI** to trigger a new build for a microservice.  
It’s written for complete beginners, so every step is clearly explained.

---

## Before You Begin
Make sure you have the following prerequisites ready:

- ✅ Access to **BuildPiper Dashboard**
- ✅ Correct **Project and Service permissions**

---

## Step 1: Open the BuildPiper Dashboard

After logging in, you'll land on the **Dashboard** screen showing a summary of:
- Applications
- Services
- Clusters
- Pipelines

### Left Sidebar Navigation

On the **left-hand side**, you’ll see the vertical navigation bar with several menu options:

- **Home** – Takes you back to the main dashboard.  
- **Application** – Displays applications and related services.  
- **Step Catalog**, **Webhook Event**, **Velocity Insight**, **Integration** – Used for advanced configurations.

➡️ **Click on the `Application` menu** to begin.

![img1](https://github.com/user-attachments/assets/9b38e9fe-b5e5-472b-91b4-91a574625c05)

---

## Step 2: View Applications Summary

After clicking **Application**, you’ll reach the **Apps Summary** page.

Here you can see:
- Total number of **Applications**, **Services**, **Clusters**, and **Pipelines**.
- A list of your existing applications (for example, `rebit-training`).

🟦 **Click on your application name** (e.g., `rebit-training`) to open it.

![alt](https://github.com/user-attachments/assets/15d18506-16f6-4fae-83ad-0569a55642e9)

---

## Step 3: Open Service Overview

Once you’ve opened your application, look at the left sidebar again —  
under **Application**, you’ll now see new options like:

- Service Overview  
- Pipeline Overview  
- Environment Overview  

➡️ Click **Service Overview** to display all associated microservices.

You’ll see:
- Microservice names (e.g., `ASTRA`)  
- Build and Deploy status  
- Environment (e.g., `DEV`)
- Build Icon on Bottom - click here for trigger build  

📌 **Tip:** Click the small **arrow icon (˅)** beside the microservice to expand and check its current status.

![alt](https://github.com/user-attachments/assets/7ba10145-a4ea-407e-8277-a9eade0b8324)

---

## Optional

## Step 4: Access the Microservice Details Page

Click on the **microservice name** (e.g., `ASTRA`) to open its details page.

You’ll find three tabs:
- **ENV BUILD DETAILS** – Configuration and build options  
- **ENV DEPLOY DETAILS** – Deployment-related options  
- **DATABASE MANAGEMENT** – If applicable  

Stay in the **ENV BUILD DETAILS** tab.

![alt](https://github.com/user-attachments/assets/22a47447-bd9f-4899-9129-87cc533ec1b0)

---

## Optional

## Step 5: Trigger a Build

On the top-right corner, locate the **⚡ Build Icon**.

➡️ **Click this icon** to trigger a new build for the microservice.

This opens a pop-up window titled **Trigger a New Build**.

![alt](https://github.com/user-attachments/assets/212b589d-38f3-4a48-a638-f637b3b5342e)

---

## Step 6: Configure and Start the Build

Inside the build window, fill in these fields:

- **Enter Tag:** (Optional) – Provide a tag name for your build.  
- **Branch Name:** Select the branch from your Git repository.  
- **Docker Cache:** Keep this enabled (default: Yes).  

When ready, click **Trigger Build** to start building your microservice.

![alt](https://github.com/user-attachments/assets/f8af9b3e-e794-4a14-8ddc-4765a1edcb23)

---

## Step 7: Monitor the Build Progress

Once triggered, you’ll see **Last Build Details** showing live progress.

The build includes these steps:

1. Cloning Repository  
2. Pre Hooks Executing  
3. Build Docker Image  
4. Push Docker Image  
5. Image Cleanup Step  
6. Post Hook  

➡️ Click on **Build #<number>** (for example, `Build #`) to open the console logs.

![alt](https://github.com/user-attachments/assets/0db30ca9-70e9-47ce-90b1-69cc68c8d411)

---

## Step 8: View Build Logs

After clicking the build number, you’ll see detailed build logs.

Here’s what a successful sequence looks like:

✅ `clone_repo` – Repository cloned successfully  
✅ `pre hook` – Pre-build steps executed  
✅ `build_image` – Docker image built successfully  
✅ `push_image` – Image pushed to registry  
✅ `Image Cleanup Step` – Cleaned up temporary images  
✅ `post hook` – Post-build steps completed  

When all steps are green and the final status shows **SUCCESS**,  
your build has completed successfully.

![alt](https://github.com/user-attachments/assets/dd1f61ef-2df1-4b12-afad-f0e9d9fe9222)

---

## ✅ Final Result

Once the build status shows **SUCCESS**, your Docker image is built, pushed,  
and ready for deployment.

🎉 Congratulations — you’ve successfully triggered and verified a microservice build in BuildPiper!

---

## Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Dashboard | View application summary |
| 2 | Click Application | Navigate to list of applications |
| 3 | Open Service Overview | See all microservices |
| 4 | Click Microservice | Open its configuration |
| 5 | Click ⚡ Icon | Trigger build |
| 6 | Fill Build Details | Add branch/tag and start build |
| 7 | View Build Details | Monitor progress and logs |
| 8 | Build Success | Verify all steps passed |

---

## Tips for Students

- Always check the **environment** (DEV, QA, PROD) before triggering a build.  
- Hover over icons — BuildPiper displays tooltips describing each one.  
- Double-check your **Git branch** and **Docker registry** before triggering.  

---

**Author:** BuildPiper Training Team
