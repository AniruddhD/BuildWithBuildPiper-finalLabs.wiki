## 🎯 Objective
This lab demonstrates how to configure its build setup, including repository details, environment configuration, and CI setup, and **define the Deployment pipeline (CD)** within **BuildPiper**. 

---

# 🚀 Part 1: Build Configuration (CI)

## Step 1: Configure Build
Under the **ENV BUILD DETAILS** tab, click on **Configure Build** to define your build pipeline.

![Step7](https://github.com/user-attachments/assets/69228a72-aede-41c7-ad2e-ebdc5feb6f92)

---

## Step 2: Add Source Details
Fill in the required fields:
1. Select your **Git Repository URL**
2. Click **Load Branches**
3. Choose the **Branch Name**
4. Enter **Build Context** (usually `.`)
5. Enter **Dockerfile Path** (e.g., `backend/Dockerfile`)
6. Click **Continue** to proceed.

![Step8](https://github.com/user-attachments/assets/fd7bd4ae-25d8-4bfe-a801-9499e13b6ea8)

---

## Step 3: Add Build Environment Variables
You can define any **Build Environment Variables** or choose to skip if not required.  
Once reviewed, click **Continue**.

![Step9](https://github.com/user-attachments/assets/a9eec377-bcbf-4a8a-84f7-6f283af62d90)

---

## Step 4: Configure Build Hooks
If you have **Pre Hooks** or **Post Hooks**, configure them here.  
Otherwise, leave them as **No** and click **Submit** to finalize the build configuration.

![Step10](https://github.com/user-attachments/assets/738fdd4f-4ab1-4dbb-88cd-c06cc46d3611)

---

## Step 5: Review Build Configuration
After submission, your newly created service will display a **Stable Configuration** status.  
Click on the **Details Icon** to open the configuration summary.

![Step11](https://github.com/user-attachments/assets/bbcce336-7ba4-4758-acf9-79a6f4b41274)

---

## Step 6: Trigger Build
Click on the **Build Icon** to start the build process for your microservice.  
This triggers the CI pipeline and initiates the Docker image build process.

![Step12](https://github.com/user-attachments/assets/b4d6133a-d445-48b7-ae6a-3bf32fe01479)

---

# 🚀 Part 2: Deployment Configuration (CD)

---

## Step 7: Access Deployment Tab

After a successful build, switch to the **ENV DEPLOY DETAILS** tab.  
This section manages how your service is deployed within the Kubernetes environment.

![step13](https://github.com/user-attachments/assets/62680062-9817-4ed3-89b7-bcf2c704e639)

---

## Step 8: Configure Deployment Details

Fill in the following:
- **Service Name**  
- **Deployment Name**  
- **Image Pull Policy** – choose between *Always*, *IfNotPresent*, or *Never*  
- **Replicas Count** – defines how many pods to run concurrently  

Click **Continue** once filled.

![step14](https://github.com/user-attachments/assets/c3a2b096-773d-4ffa-bb26-d0ff1a564d38)

---

## Step 9: Define Access Level

Add port configurations for your application:
- **Service Port**
- **Target Port**
- **Protocol** (TCP/UDP)
- Mark **Is it Private?** as needed  

Click **Add**, then **Continue**.

![step15](https://github.com/user-attachments/assets/b13777d9-5597-460f-9c84-9606a141e319)

---

## Step 10: Configure Resource Quotas

Define CPU and Memory requests and limits for your pods:
- **Request** = minimum resources allocated  
- **Limit** = maximum allowed resources  

This ensures balanced resource utilization and avoids cluster strain.

![step16](https://github.com/user-attachments/assets/f989ecda-55d7-4e10-89e0-a213e11dee04)

---

## Step 11: ConfigMaps and Secrets

If your application needs configuration files or credentials, attach **ConfigMaps** or **Secrets** here.  
Otherwise, leave empty and click **Continue**.

![step17](https://github.com/user-attachments/assets/fb975eb9-dd85-42ca-a268-81392bd5a1ab)

---

## Step 12: Mount Details (Optional)

Attach volume mounts for file storage if needed.  
You can define:
- EmptyDir  
- Persistent Volume Claim  
- HostPath  

![step18](https://github.com/user-attachments/assets/ac39042d-d8ef-4241-87a2-85d5e80b3911)

---

## Step 13: Environment Variables for Runtime

Define environment variables required by the running container.  
Common examples include:
- `DB_HOST`
- `REDIS_URL`
- `APP_ENV=production`

Click **Continue** once done.

![step19](https://github.com/user-attachments/assets/1bc3b823-71e0-44e7-9fcf-8f9e5ff507df)

---

## Step 14: Node and Service Affinity

Set **Node Affinity** to control where pods run (specific zones, nodes, or labels).  
This ensures high availability and strategic resource usage.

![step20](https://github.com/user-attachments/assets/64b867e8-792b-4bdf-b413-571252ec119d)

---

## Step 15: Tolerations and Priority (Optional)

Define tolerations if your service must run on nodes with taints, or adjust pod priority.  
These are advanced Kubernetes scheduling features that ensure pods run in controlled environments.

![step21](https://github.com/user-attachments/assets/57b3d30b-3c49-4822-970d-5f39d0d24884)

---

## Step 16: Liveness and Readiness Probes

Configure health checks for your service:
- **Liveness Probe** → restarts a failing container  
- **Readiness Probe** → ensures the pod is ready to receive traffic  

Set probe type (HTTP, TCP, or Command) and thresholds, then click **Continue**.

![step22](https://github.com/user-attachments/assets/881887d9-d929-4e2d-acbb-f53e2d00216f)

---

## Step 17: Labels and Annotations

Add labels and annotations for grouping, versioning, or CI/CD tracking.  
These metadata fields help identify and manage deployed resources.

![step23](https://github.com/user-attachments/assets/33af94b3-c603-4a32-ae3e-33f18a7b9a41)

---

## Step 18: Hooks and Final Submission

Define pre-deploy and post-deploy hooks if needed.  
For example:
- Pre-deploy: run DB migrations  
- Post-deploy: clear cache or notify services  

Once done, click **Submit** to save and finalize your deployment configuration.

![step24](https://github.com/user-attachments/assets/fdbb3964-25e6-4bcd-9bf0-49d6046603a5)

---

## Step 19: Trigger Deployment

After successful configuration, click the **Deploy Icon** to start your deployment pipeline.  
BuildPiper will:
1. Pull the image from your registry  
2. Apply Kubernetes manifests  
3. Validate deployment success

![step25](https://github.com/user-attachments/assets/4c65802f-2bfd-4ee6-bfc2-f05ac3e39abe)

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
| 1–7 | Build Configuration | Connect repo, define Dockerfile, trigger build |
| 8–18 | Deploy Configuration | Configure deployment, access, resources, probes |
| 19 | Deployment Trigger | Deploy service and verify status |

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
