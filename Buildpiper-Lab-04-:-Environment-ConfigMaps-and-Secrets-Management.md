This lab demonstrates how to **manage ConfigMaps and Secrets** for an environment inside **BuildPiper**.  
You’ll learn how to view, create, edit, deploy, and verify ConfigMaps and Secrets — all through the BuildPiper UI.

---

## Step 1: Access ConfigMaps Section

From the **Environment Overview**, open the environment (e.g., `dev`) and click on the **CONFIG MAPS** tab.

This section lists all Kubernetes ConfigMaps associated with that environment.

![alt](https://github.com/user-attachments/assets/1297ade5-85a5-4c7a-b463-4e5c4da45957)

---

## Step 2: Switch Between Views

At the top, you can toggle between:
- **All ConfigMaps** (fetched from the Kubernetes cluster)
- **BP Managed ConfigMaps** (those managed through BuildPiper UI)

Click on **“Switch to BP managed config maps”** to view only those controlled by BuildPiper.

---

## Step 3: Add a New ConfigMap

To create a new ConfigMap:
1. Click on the **+ ADD CONFIGMAP** button (top-right corner).  
2. Enter required details such as:
   - ConfigMap Name
   - Namespace
   - Key/Value pairs

Once done, save the configuration.

![alt](https://github.com/user-attachments/assets/a874932f-397f-419e-a6d1-6e69a09a5e5f)

---

## Step 4: Manage ConfigMaps in BP Managed View

Once you’re viewing **BP Managed ConfigMaps**, you’ll see each listed entry with action icons:

| Action | Description |
|---------|--------------|
| ✏️ Edit | Modify ConfigMap values |
| 📤 Deploy | Trigger deployment for this ConfigMap |
| 🗑️ Delete | Remove ConfigMap from environment |

All ConfigMaps in use are marked with a **green “IN USE”** label.

![alt](https://github.com/user-attachments/assets/ff7b843c-539b-4c37-af83-0546c98bd2a7)

---

## Step 5: Deploy ConfigMap to Environment

To apply changes or deploy a ConfigMap to the Kubernetes cluster:
1. Click the **Deploy icon (📤)**.
2. Wait for the deployment to complete.

Once successful, a confirmation message will appear:

> **Namespace Config_Map deployed successfully!**

Click **VIEW LOGS** to inspect execution details, or **CONTINUE** to return to the environment view.

![alt](https://github.com/user-attachments/assets/3421477e-1d36-487c-a91a-91c4b280a261)

---

## Step 6: Verify Deployment Logs

The **Deployment Log View** shows each stage executed by BuildPiper.

Typical steps include:
1. **Deployment Manifest Creator** – generates Kubernetes YAML manifest.
2. **K8s Deployment Manifest Apply** – applies manifest to the cluster.

✅ When both steps show “Success”, your ConfigMap has been successfully applied.

![alt](https://github.com/user-attachments/assets/5cac06a2-cc4a-421c-8cf4-43eaf71d5710)

---

## Step 7: Access and Manage Secrets

Next, click on the **SECRETS** tab in the same environment.

Here you can manage **Kubernetes Secrets** similarly to ConfigMaps.

- View all existing secrets
- Switch between “All” and “BP Managed”
- Add, edit, deploy, or delete secrets

![alt](https://github.com/user-attachments/assets/d78b4765-847b-4ba9-9d5d-433e65f8fc3a)

---

## Step 8: Add a New Secret

To add a new secret:
1. Click **+ ADD SECRET**
2. Enter the **Secret Name**, **Namespace**, and **Key/Value pairs**
3. Save the configuration

Secrets support the same actions as ConfigMaps:
- **Edit**
- **Deploy**
- **Delete**

![alt](https://github.com/user-attachments/assets/bb44a832-9d53-4fec-95ea-c6249f795566)

---

## Step 9: Verify Secret Deployment Logs

Once a secret is deployed, BuildPiper runs similar steps:
1. **Deployment Manifest Creator**
2. **K8s Deployment Manifest Apply**

When successful, the dashboard displays:
> **Secret deployed successfully!**

Click **VIEW LOGS** to confirm details.

![alt](https://github.com/user-attachments/assets/7e6f93be-0d87-4901-b052-513c0330200c)

---

## ✅ Final Result

You have now successfully:
- Viewed and managed ConfigMaps and Secrets  
- Added and deployed configuration data  
- Verified Kubernetes manifest application  
- Validated BuildPiper-managed resources  

🎯 These operations ensure environment-level configuration and sensitive data are synchronized securely and efficiently across your cluster.

---

## Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Access ConfigMaps | Open ConfigMap list for the environment |
| 2 | Switch View | Toggle between All and BP Managed |
| 3 | Add ConfigMap | Create new ConfigMap entry |
| 4 | Manage Entries | Edit, Deploy, or Delete ConfigMaps |
| 5 | Verify Logs | Review successful deployment |
| 6 | Manage Secrets | Add or edit Kubernetes Secrets |
| 7 | Deploy Secrets | Apply changes via BuildPiper |
| 8 | Confirm Success | Validate in logs view |

---

## Tips for Students

- Always verify your environment before adding a ConfigMap or Secret.  
- Use **BP Managed Mode** for consistent deployments through the platform.  
- For sensitive credentials, always prefer **Secrets** instead of ConfigMaps.  
- Review logs to confirm the Kubernetes API accepted your manifest.

---

**Author:** BuildPiper Training Team