## 🎯 Objective
This lab demonstrates how to create a new microservice in BuildPiper and configure its build setup, including repository details, environment configuration, and CI setup.

---

## Step 1: Select Application Menu
From the left navigation panel, select **Application** to view the list of existing applications.

📸 **Screenshot Reference:**
![Step1](./images/select-application-menu.png)

---

## Step 2: View Application Summary
Under **Apps Summary**, locate your application — in this example, `rebit-training`.  
You can expand it to check detailed information such as associated services and environments.

📸 **Screenshot Reference:**
![Step2](./images/application-summary.png)

---

## Step 3: Add a New Service
Navigate to **Service Overview** and click on **+ Add Service** to create a new microservice.

📸 **Screenshot Reference:**
![Step3](./images/add-service.png)

---

## Step 4: Enter Service Details
Provide a meaningful name for your service (e.g., `backend-app`).  
Choose the appropriate build strategy:
- **Build once and promote**
- **Build for every environment** (recommended for isolated setups)

Click **Save & Continue** to proceed.

📸 **Screenshot Reference:**
![Step4](./images/service-name.png)

---

## Step 5: Configure Environment Details
Select or create an environment (e.g., `dev`, `qa`, `prod`).  
If needed, click **+ Add Environment** to define a new one.

📸 **Screenshot Reference:**
![Step5](./images/select-environment.png)

---

## Step 6: Add Registry and Job Template
- Select your **Push Registry** (e.g., `bp-nexus`)
- Define **Image Name** (or keep the default)
- Allow or disallow manual build/deploy
- Choose **Job Template Version** and **Job Template** (e.g., `BUILDWITHBUILDPIPER-OT-MS-V2`)
Then click **Save & Continue**.

📸 **Screenshot Reference:**
![Step6](./images/select-job-template.png)

---

## Step 7: Configure Build
Under the **ENV BUILD DETAILS** tab, click on **Configure Build** to define your build pipeline.

📸 **Screenshot Reference:**
![Step7](./images/configure-build.png)

---

## Step 8: Add Source Details
Fill in the required fields:
1. Select your **Git Repository URL**
2. Click **Load Branches**
3. Choose the **Branch Name**
4. Enter **Build Context** (usually `.`)
5. Enter **Dockerfile Path** (e.g., `backend/Dockerfile`)
6. Click **Continue** to proceed.

📸 **Screenshot Reference:**
![Step8](./images/source-details.png)

---

## Step 9: Add Build Environment Variables
You can define any **Build Environment Variables** or choose to skip if not required.  
Once reviewed, click **Continue**.

📸 **Screenshot Reference:**
![Step9](./images/build-env-variables.png)

---

## Step 10: Configure Build Hooks
If you have **Pre Hooks** or **Post Hooks**, configure them here.  
Otherwise, leave them as **No** and click **Submit** to finalize the build configuration.

📸 **Screenshot Reference:**
![Step10](./images/hooks-details.png)

---

## Step 11: Review Build Configuration
After submission, your newly created service will display a **Stable Configuration** status.  
Click on the **Details Icon** to open the configuration summary.

📸 **Screenshot Reference:**
![Step11](./images/stable-configuration.png)

---

## Step 12: Trigger Build
Click on the **Build Icon** to start the build process for your microservice.  
This triggers the CI pipeline and initiates the Docker image build process.

📸 **Screenshot Reference:**
![Step12](./images/trigger-build.png)

---

## ✅ Final Result
By the end of this lab, you’ll have:
- Successfully created a new microservice in BuildPiper.
- Configured build setup including Git repository, Dockerfile path, and environment variables.
- Triggered your first CI build directly from the BuildPiper UI.

---

## 📘 Quick Summary
| Step | Action | Description |
|------|---------|-------------|
| 1 | Select Application Menu | Access the main project view |
| 2 | View Application Summary | Review apps, services, and environments |
| 3 | Add Service | Create a new microservice |
| 4 | Enter Service Details | Define service name and build type |
| 5 | Configure Environment | Select or create environment |
| 6 | Add Registry & Job Template | Choose build registry and job configuration |
| 7 | Configure Build | Open build configuration wizard |
| 8 | Add Source Details | Define Git repo, branch, and Dockerfile |
| 9 | Add Environment Variables | Add or skip build-time variables |
| 10 | Configure Hooks | Set pre/post build scripts (optional) |
| 11 | Review Configuration | Validate Stable Configuration |
| 12 | Trigger Build | Run the microservice build |

---

## 💡 Tips for Students
- Always verify the correct **Git branch** before triggering a build.  
- Keep your **Dockerfile path** accurate to avoid build failures.  
- Use **build hooks** for tasks like dependency installation or cleanup.  
- If the build fails, recheck the **context path** and **registry permissions**.  
- Prefer **Build for every environment** for multi-env CI/CD pipelines.

---

**Author:** BuildPiper Training Team
