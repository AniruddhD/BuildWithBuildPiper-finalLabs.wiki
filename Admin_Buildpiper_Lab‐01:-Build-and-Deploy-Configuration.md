## 🎯 Objective
This lab provides an end-to-end walkthrough of how to **create a microservice**, **configure its Build setup (CI)**, and **define the Deployment pipeline (CD)** within **BuildPiper**.  
By the end of this session, you’ll have a service ready for both automated building and seamless deployment.

---

# 🧱 Part 1: Build Configuration (CI)

---

## Step 1: Navigate to Your Application

After logging into BuildPiper, go to the **left-hand side menu** and click on **Application**.  
You’ll see all the available applications listed under your account.

📸 *Screenshot Reference: Application Menu – Overview of all applications*

---

## Step 2: Open Service Overview

Select your target application (for example, `rebit-training`) to view its **Service Overview**.  
This section lists all microservices currently attached to that application.  
Click on **Service Overview** to continue.

📸 *Screenshot Reference: Application Detail Screen*

---

## Step 3: Add or Select a Service

If you’re creating a new service, click **+ Add Service** and fill out required details such as **Service Name** and **Build Type**.  
Otherwise, select an existing service (like `backend-app`) and continue with configuration.

📸 *Screenshot Reference: Service Creation Screen*

---

## Step 4: Access Build Configuration

Once the service is visible in the list, click on it.  
You’ll be taken to the **ENV BUILD DETAILS** tab, which holds all configuration options related to your build setup.

Here, you can:
- Connect your **repository**
- Specify **Dockerfile** path
- Add **Build Environment Variables**
- Define **Hooks** if needed

📸 *Screenshot Reference: Build Tab – Initial Overview*

---

## Step 5: Configure Repository and Source Details

Click on **Configure Build**.  
In the repository configuration window:
1. Select your **Git Repository URL**  
2. Click **Load Branches** and choose the appropriate branch (e.g., `main` or `develop`)  
3. Enter **Build Context Path** – usually `.` for root or a specific directory  
4. Define **Dockerfile Path** – e.g., `backend/Dockerfile`  
5. Click **Continue**

This ensures that BuildPiper knows exactly where your Dockerfile and source code reside.

📸 *Screenshot Reference: Configure Build – Git and Dockerfile Path*

---

## Step 6: Add Environment Variables (Optional)

If your build requires environment variables (for versioning, credentials, etc.), define them here.  
Each key-value pair is passed into the build container at runtime.  
You can skip this step if your build doesn’t need any additional parameters.

📸 *Screenshot Reference: Build Environment Variables Screen*

---

## Step 7: Configure Build Hooks (Optional)

Hooks allow you to execute custom commands before or after the build.  
For example:
- **Pre-hook** → install dependencies or perform cleanup tasks  
- **Post-hook** → push image to an external repository or trigger external automation

If you don’t need hooks, simply choose **No** and click **Submit**.

📸 *Screenshot Reference: Hooks Configuration Window*

---

## Step 8: Review Build Setup

After submission, you’ll return to the main **ENV BUILD DETAILS** screen.  
Your configuration now shows a **Stable Configuration** status, confirming that the build setup is valid.

📸 *Screenshot Reference: Stable Configuration Confirmation*

---

## Step 9: Trigger a Build

Click on the **Build Icon (⚡)** to start your first build.  
A pop-up window will appear where you can:
- Choose the **branch**
- Optionally define a **tag name**
- Confirm the Docker cache settings

Click **Trigger Build** to start the process.

📸 *Screenshot Reference: Trigger Build Window*

Once initiated, BuildPiper will clone the repository, execute the build, and push the image to the defined registry.

---

# 🚀 Part 2: Deployment Configuration (CD)

---

## Step 10: Access Deployment Tab

After a successful build, switch to the **ENV DEPLOY DETAILS** tab.  
This section manages how your service is deployed within the Kubernetes environment.

📸 *Screenshot Reference: ENV Deploy Details – Overview Screen*

---

## Step 11: Configure Deployment Details

Fill in the following:
- **Service Name**  
- **Deployment Name**  
- **Image Pull Policy** – choose between *Always*, *IfNotPresent*, or *Never*  
- **Replicas Count** – defines how many pods to run concurrently  

Click **Continue** once filled.

📸 *Screenshot Reference: Deployment Basic Details Form*

---

## Step 12: Define Access Level

Add port configurations for your application:
- **Service Port**
- **Target Port**
- **Protocol** (TCP/UDP)
- Mark **Is it Private?** as needed  

Click **Add**, then **Continue**.

📸 *Screenshot Reference: Access Level Form*

---

## Step 13: Configure Resource Quotas

Define CPU and Memory requests and limits for your pods:
- **Request** = minimum resources allocated  
- **Limit** = maximum allowed resources  

This ensures balanced resource utilization and avoids cluster strain.

📸 *Screenshot Reference: Resource Quota Form*

---

## Step 14: ConfigMaps and Secrets

If your application needs configuration files or credentials, attach **ConfigMaps** or **Secrets** here.  
Otherwise, leave empty and click **Continue**.

📸 *Screenshot Reference: ConfigMap & Secret Screen*

---

## Step 15: Mount Details (Optional)

Attach volume mounts for file storage if needed.  
You can define:
- EmptyDir  
- Persistent Volume Claim  
- HostPath  

📸 *Screenshot Reference: Mount Configuration Screen*

---

## Step 16: Environment Variables for Runtime

Define environment variables required by the running container.  
Common examples include:
- `DB_HOST`
- `REDIS_URL`
- `APP_ENV=production`

Click **Continue** once done.

📸 *Screenshot Reference: Runtime Env Variables Screen*

---

## Step 17: Node and Service Affinity

Set **Node Affinity** to control where pods run (specific zones, nodes, or labels).  
This ensures high availability and strategic resource usage.

📸 *Screenshot Reference: Node Affinity Settings*

---

## Step 18: Tolerations and Priority (Optional)

Define tolerations if your service must run on nodes with taints, or adjust pod priority.  
These are advanced Kubernetes scheduling features that ensure pods run in controlled environments.

📸 *Screenshot Reference: Tolerations & Priority Configuration*

---

## Step 19: Liveness and Readiness Probes

Configure health checks for your service:
- **Liveness Probe** → restarts a failing container  
- **Readiness Probe** → ensures the pod is ready to receive traffic  

Set probe type (HTTP, TCP, or Command) and thresholds, then click **Continue**.

📸 *Screenshot Reference: Probe Configuration Screen*

---

## Step 20: Labels and Annotations

Add labels and annotations for grouping, versioning, or CI/CD tracking.  
These metadata fields help identify and manage deployed resources.

📸 *Screenshot Reference: Labels & Annotations Screen*

---

## Step 21: Hooks and Final Submission

Define pre-deploy and post-deploy hooks if needed.  
For example:
- Pre-deploy: run DB migrations  
- Post-deploy: clear cache or notify services  

Once done, click **Submit** to save and finalize your deployment configuration.

📸 *Screenshot Reference: Deployment Hook Configuration*

---

## Step 22: Trigger Deployment

After successful configuration, click the **Deploy Icon** to start your deployment pipeline.  
BuildPiper will:
1. Pull the image from your registry  
2. Apply Kubernetes manifests  
3. Validate deployment success

📸 *Screenshot Reference: Deployment Execution Window*

---

## ✅ Final Result

By the end of this lab, you will:
- Have a fully configured **CI Build** and **CD Deployment** setup for a microservice.  
- Understand how to define resource limits, environment variables, and probes.  
- Be able to build, deploy, and monitor your service from the BuildPiper UI.

🎯 **Outcome:** Your service is now live, containerized, and running in a Kubernetes environment via BuildPiper.

---

## 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1–9 | Build Configuration | Connect repo, define Dockerfile, trigger build |
| 10–21 | Deploy Configuration | Configure deployment, access, resources, probes |
| 22 | Deployment Trigger | Deploy service and verify status |

---

## 💡 Tips for Students

- Always double-check the **Dockerfile path** and **branch name** before triggering builds.  
- Use **pre/post hooks** to automate tasks around builds and deployments.  
- Keep **CPU/Memory limits** reasonable to prevent scheduling failures.  
- Ensure **ConfigMaps** and **Secrets** are available before deployment.  
- Use **labels** consistently for better resource management and monitoring.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Build & Deploy Workflow  
