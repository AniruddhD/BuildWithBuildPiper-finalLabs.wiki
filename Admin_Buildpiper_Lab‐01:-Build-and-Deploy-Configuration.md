## 🎯 Objective
In this lab, you will learn how to configure both the **Build (CI)** and **Deploy (CD)** processes for a service in BuildPiper.  
You’ll explore how to set up build configurations, trigger builds, define deployment parameters, and finally deploy the service successfully.

---

## ⚙️ Step 1: Navigate to Your Application
![Step 1](../images/3b96cf93-6772-40dc-a148-1ef987cca8cc.png)

---

## ⚙️ Step 2: Open Service Overview
Click on your application name to view the detailed configuration screen.  
![Step 2](../images/073aeb22-d7ed-4ef7-bed0-27b8d5caa801.png)

---

## ⚙️ Step 3: View Environment Build Details
Select **ENV BUILD DETAILS** → Click the **eye icon** for detailed build configuration.  
![Step 3](../images/2e9b0428-7724-45c7-9a48-48a8bcce861c.png)

---

## ⚙️ Step 4: Trigger the Build
Click the **build icon** (⚡) to initiate your build process.  
![Step 4](../images/be6732f7-c7c1-48fc-8100-c8cab0b133ce.png)

---

## ⚙️ Step 5: Build Configuration Details
Check repository details, branch info, and Docker image path before triggering the build.  
![Step 5](../images/cf26985d-d6cc-4188-88af-8126dbbdef9c.png)

---

# 🚀 Deploy Configuration (CD)

## ⚙️ Step 6: Navigate to Deployment Section
Click **ENV DEPLOY DETAILS** → Select **Continue** under *BuildPiper-UI*.  
![Step 6](../images/f6ea8d26-46a4-45c3-ae4c-a856b22a3f3d.png)

---

## ⚙️ Step 7: Define Deployment Details
Enter the service and deployment names, choose image pull policy, and set replica count.  
![Step 7](../images/43a5ee61-faef-41d0-9b7d-c7da53dfe557.png)

---

## ⚙️ Step 8: Add Access Level
Define ports and select **Is It Private** → Click **Add**.  
![Step 8](../images/93d1e2ce-9240-4176-a3e5-495b0126a91d.png)

---

## ⚙️ Step 9: Review Access Details and Continue
Confirm added access level → Click **Continue**.  
![Step 9](../images/8a5be69a-2888-46c6-902f-86dcb1d5cb1a.png)

---

## ⚙️ Step 10: Configure Resource Quotas
Enter Memory and CPU requests and limits as per requirements → Continue.  
![Step 10](../images/d718bf06-6b5d-47c5-ae75-61b5b6f20408.png)

---

## ⚙️ Step 11: Configuration & Secrets
Define from ConfigMap or Secrets if required, else click **Continue**.  
![Step 11](../images/f760bd47-31c2-443a-acf0-eddb3bbf728c.png)

---

## ⚙️ Step 12: Mount Details
Define empty directory or hostpath if required → Continue.  
![Step 12](../images/125c056e-a185-426d-8bfc-7e60b560e127.png)

---

## ⚙️ Step 13: Environment Variables
Add runtime variables or skip → Continue.  
![Step 13](../images/a49b53b9-fc84-43dc-991f-bf3bd66c6d08.png)

---

## ⚙️ Step 14: Node & Service Affinity
Set preferences for node and service affinity → Continue.  
![Step 14](../images/bcbf89ce-787c-4b7e-b34a-cfff0e913c10.png)

---

## ⚙️ Step 15: Tolerations and Priorities
Skip or configure tolerations and priorities → Continue.  
![Step 15](../images/f3d2feb4-034e-4af7-abe4-8a9525ea9d75.png)

---

## ⚙️ Step 16: Liveness & Readiness
Set rolling update strategy parameters → Continue.  
![Step 16](../images/b0371e45-59f7-424c-91ad-5920a7bd71f5.png)

---

## ⚙️ Step 17: Labels & Annotations
Optionally define custom labels or annotations → Continue.  
![Step 17](../images/19ac99db-84e5-4eed-89f2-b23245c24f03.png)

---

## ⚙️ Step 18: Hooks
Add pre or post deploy hooks if necessary → Submit.  
![Step 18](../images/035b2025-7e91-45fa-b2ee-5cdfddd7d66a.png)

---

## ⚙️ Step 19: Final Deployment
Click the **Deploy icon** to start deployment for your configured service.  
![Step 19](../images/cf4513a9-0141-4eeb-9b6c-17d0dde4298f.png)

---

## ✅ Final Result
You’ve now successfully configured **Build and Deploy pipelines** for your application.  
Both CI and CD workflows are operational and ready for real-world use.

---

## ⚡ Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1–5 | Build Configuration | Configure and trigger the CI pipeline |
| 6–18 | Deployment Configuration | Define environment, resources, and policies |
| 19 | Final Deployment | Deploy and verify your service |

---

## 💡 Tips for Students
- Always double-check the **Image Pull Policy** and **Replica Count**.  
- Ensure ConfigMaps and Secrets are defined before deployment.  
- For debugging issues, view logs under the respective job execution section.  
- Once stable, mark configuration as **In Use** to maintain version control.

---

**Author:** BuildPiper Training Team  
**Category:** Admin Lab Series  
**Lab ID:** BP-01  
