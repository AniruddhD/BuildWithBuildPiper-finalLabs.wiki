This lab demonstrates how to **Create ConfigMaps or Secrets** for an environment inside **BuildPiper**.  
You’ll learn how to view, create, deploy, and verify ConfigMaps and Secrets — all through the BuildPiper UI.

---

## Step 1: Access ConfigMaps Section

From the **Environment Overview**, Go to your application names as **teamName-application** like **devopsastra-application** and open the environment (e.g., `dev`) and click on the **CONFIG MAPS** tab.

This section lists all Kubernetes ConfigMaps associated with that environment.

<img width="1366" height="580" alt="image" src="https://github.com/user-attachments/assets/4e93f41e-a63a-4806-9739-73960d2c39ca" />

---

## Step 2: Switch Between Views

At the top, you can toggle between:
- **All ConfigMaps** (fetched from the Kubernetes cluster)
- **BP Managed ConfigMaps** (those managed via BuildPiper)

Click on **“Switch to BP managed config maps”** to view only those created by BuildPiper.

<img width="1364" height="581" alt="image" src="https://github.com/user-attachments/assets/705f7be6-5255-40a2-8d3b-3240e386b2fd" />

---

## Step 3: Add a New ConfigMap

To create a new ConfigMap:
1. Click on the **+ ADD CONFIGMAP** button (top-right corner).  

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/4fe3f88c-9676-4c9f-b137-3b9731e09aa2" />

---

2. Enter required details such as:
   - ConfigMap Name which is **teamName-configmap** like **devopsastra-configmap**
   - Values of Configmap in Key/Value pairs
   - **Key**: **WELCOME_MSG**
   - **Value**: Welcome DevOps **teamName** Team in ReBIT Training. 
   - Example: Welcome DevOps Astra Team in ReBIT Training. Here teamName is Astra

<img width="1366" height="578" alt="image" src="https://github.com/user-attachments/assets/28e9614d-d2f3-4d1c-96e9-fe080dfdcd3e" />

---

3. Once done, Click on **Save and Deploy** button to deploy the configmap on Kubernetes cluster.

<img width="1366" height="574" alt="image" src="https://github.com/user-attachments/assets/4296e2a9-3469-452a-89e6-0a5401952494" />

---

4. Wait for the deployment to complete.

<img width="1366" height="586" alt="image" src="https://github.com/user-attachments/assets/3a996be1-cf1f-4788-8477-7cbfa3b21544" />

---

5. Once successful, a confirmation message will appear:

> **Namespace Config_Map deployed successfully!**

<img width="1366" height="583" alt="image" src="https://github.com/user-attachments/assets/d2d4df65-dd55-4290-bcad-e7cd556e43f5" />

---

6. Click **VIEW LOGS** to inspect execution details, or **CONTINUE** to return to the environment view.

<img width="1366" height="577" alt="image" src="https://github.com/user-attachments/assets/32279adb-58b9-43d4-b5db-7b8f4357e99f" />

---

## Step 4: Verify Deployment Logs

The **Deployment Log View** shows each stage executed by BuildPiper.

Typical steps include:
1. **Deployment Manifest Creator** – generates Kubernetes YAML manifest.
2. **K8s Deployment Manifest Apply** – applies manifest to the cluster.

✅ When both steps show “Success”, your ConfigMap has been successfully applied.

![alt](https://github.com/user-attachments/assets/5cac06a2-cc4a-421c-8cf4-43eaf71d5710)

---

## Step 5: Attach the ConfigMap to Your Deployment:

1. Click on Service Overview on the left hand panel to return to your misroservice.

<img width="1366" height="572" alt="image" src="https://github.com/user-attachments/assets/6a009dbc-bc92-47d4-9c2d-fe69aa3a2219" />

---

2. Select your backend MS names as teamName-backend-app like DevopsAstra-Backend-App

<img width="1366" height="586" alt="image" src="https://github.com/user-attachments/assets/9a0c9832-be09-4447-bf14-884b373738ac" />

---

3. Click on Env Deploy Details 

<img width="1366" height="587" alt="image" src="https://github.com/user-attachments/assets/11e8b7b8-2c86-4d4f-a4c4-3209d1b3ec7d" />

---

4. Click on edit button as shown below image.

<img width="1366" height="575" alt="image" src="https://github.com/user-attachments/assets/82a3f08b-6a23-417c-bcac-56e1da8c0a28" />

---

5. Click on Env Variables as shown below image.

<img width="1366" height="578" alt="image" src="https://github.com/user-attachments/assets/c36fe3eb-fcca-4f09-ad24-d5f83b751112" />

---

6. Click on edit icon on right hand side to add configmap

<img width="1366" height="590" alt="image" src="https://github.com/user-attachments/assets/9401714a-7481-4b87-bffa-fceb6716f008" />

---

7. Click on Please select under **Define your Configmap**

<img width="1366" height="581" alt="image" src="https://github.com/user-attachments/assets/abdd4db5-d1af-43f9-879a-612fc4e9085e" />

---

8. Select your team configmap i.e **teamName-configmap** like **deopsastra-configmap**

<img width="1366" height="563" alt="image" src="https://github.com/user-attachments/assets/2cbf1ea3-9591-4a5b-87b4-2694c078631e" />

---

9. Click on Upload file as env var and than on Continue button.

<img width="1366" height="576" alt="image" src="https://github.com/user-attachments/assets/645f0f15-01cd-40f3-ae35-78074f2a6582" />
 
---

10.Click 5 time on Continue button to reach **Submit** button and tha click on Submit button to save the changes.

<img width="1366" height="579" alt="image" src="https://github.com/user-attachments/assets/d1270e3e-19a1-4f85-9904-7a3cdb82559c" />

---

## Step 5: 

1. To reflect the updated configmap values in your deployment reploy the last tag:

<img width="1365" height="579" alt="image" src="https://github.com/user-attachments/assets/84cd85f4-9005-4e89-a473-d05ad646fe09" />

---

2. Deployment window appears than click on Deployment icon as shown:

<img width="1366" height="579" alt="image" src="https://github.com/user-attachments/assets/b21602b4-1eb2-4383-9fa6-ab480ee8be1f" />

---

3. Save the  **teamName.rebit.com url in /etc/hosts file in ypur VM. example **http://devopsastra.rebit.com/** 

---

4. After successful deployment hit **http://devopsastra.rebit.com/** on your Browser. It will land you the below page:

<img width="1366" height="567" alt="image" src="https://github.com/user-attachments/assets/8c030f76-41d4-425b-a22b-d0647e58ffc6" />

---

5. To check your **Configmap value** click on Devops Team button

<img width="1366" height="579" alt="image" src="https://github.com/user-attachments/assets/cb664457-e1a1-40d8-8931-fb34087a4293" />

---

It will show you a message with **your team name**

<img width="1366" height="572" alt="image" src="https://github.com/user-attachments/assets/d907391d-bebe-4c0a-bb3e-3213101cb3ee" />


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