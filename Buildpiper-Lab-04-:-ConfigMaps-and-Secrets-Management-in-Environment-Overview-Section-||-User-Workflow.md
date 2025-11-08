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
- **BP Managed ConfigMaps** (those managed via BuildPiper)

Click on **“Switch to BP managed config maps”** to view only those created by BuildPiper.

---

## Step 3: Add a New ConfigMap

To create a new ConfigMap:
1. Click on the **+ ADD CONFIGMAP** button (top-right corner).  
2. Enter required details such as:
   - ConfigMap Name
   - Values of Configmap in Key/Value pairs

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
## Step 5: Edit ConfigMaps in BP Managed View

To edit a ConfigMap on Buildpiper:
1. Click the **Edit icon (✏️ )**.

<img width="1366" height="577" alt="image" src="https://github.com/user-attachments/assets/097d8e24-8740-476b-8c1a-04f3160fcc03" />

---

2. Provide configmap values in key value section.

<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/6d4c2a27-c5e1-42cf-9aed-01c309e78d14" />

---

3. To apply changes or deploy ConfigMap to the Kubernetes cluster:
 Click the **Deploy icon (📤)**.

<img width="1366" height="563" alt="image" src="https://github.com/user-attachments/assets/42eb618c-34eb-4174-88c1-397bf4c132e4" />

---

4. Wait for the deployment to complete.
<img width="1366" height="573" alt="image" src="https://github.com/user-attachments/assets/7c1362f3-ab73-43de-a479-55ed467faaf9" />

---

5. Once successful, a confirmation message will appear:

> **Namespace Config_Map deployed successfully!**
<img width="1366" height="569" alt="image" src="https://github.com/user-attachments/assets/2ec5bd40-0efa-460f-8fc7-7084c369b77a" />

---

6. Click **VIEW LOGS** to inspect execution details, or **CONTINUE** to return to the environment view.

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

**To reflect the updated configmap values in your deployment reploy the last tag:**

1. Go to Service overview page and click on deployment icon as shown below.

<img width="1366" height="583" alt="image" src="https://github.com/user-attachments/assets/ccbc0af1-ee4d-4017-8037-49fd8a3492ab" />

---

2. Deployment window appears than click on Deployment icon as shown:

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/1d80bd39-c35a-422f-8f00-d6894fd9543e" />

---

3. After successful deployment hit **http://rebit.training/** on your Browser

<img width="1366" height="642" alt="image" src="https://github.com/user-attachments/assets/8aa897ac-d074-4259-b4e4-3e8a36961100" />

---

4. It will land you the below page:

<img width="1366" height="567" alt="image" src="https://github.com/user-attachments/assets/8c030f76-41d4-425b-a22b-d0647e58ffc6" />

---

To check your **Configmap value** click on Devops Team button

<img width="1366" height="579" alt="image" src="https://github.com/user-attachments/assets/cb664457-e1a1-40d8-8931-fb34087a4293" />

---

It will show you a message with **your team name**

<img width="1366" height="572" alt="image" src="https://github.com/user-attachments/assets/d907391d-bebe-4c0a-bb3e-3213101cb3ee" />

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