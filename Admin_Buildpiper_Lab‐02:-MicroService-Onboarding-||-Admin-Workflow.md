## 🎯 Objective
This lab demonstrates how to onboard a new microservice in BuildPiper.

---

## Step 1: Select Application Menu
From the left navigation panel, select **Application** to view the list of existing applications.

![Step1](https://github.com/user-attachments/assets/da9fbfab-d86b-4560-9eea-8d49ee02ef56)

---

## Step 2: View Application Summary
Under **Apps Summary**, locate your application — in this example, `rebit-training`.  
You can expand it to check detailed information such as associated services and environments.

![Step2](https://github.com/user-attachments/assets/1095c70b-284d-4014-862d-4f3d129471bd)

---

## Step 3: Add a New Service
Navigate to **Service Overview** and click on **+ Add Service** to create a new microservice.

![Step3](https://github.com/user-attachments/assets/5386f6e3-2604-4994-8288-3ff1257a8a75)

---

## Step 4: Enter Service Details
Provide a meaningful name for your service (e.g., `backend-app`).  
Choose the appropriate build strategy:
- **Build once and promote**
- **Build for every environment** (recommended for isolated setups)

Click **Save & Continue** to proceed.

![Step4](https://github.com/user-attachments/assets/f00c2528-6847-4194-b6d6-b66cf9bd821b)

---

## Step 5: Configure Environment Details
Select or create an environment (e.g., `dev`, `qa`, `prod`).  
If needed, click **+ Add Environment** to define a new one.

![Step5](https://github.com/user-attachments/assets/d7566240-788d-4703-95c7-2ba048fefab1)

---

## Step 6: Add Registry and Job Template
- Select your **Push Registry** (e.g., `bp-nexus`)
- Define **Image Name** (or keep the default)
- Allow or disallow manual build/deploy
- Choose **Job Template Version** and **Job Template** (e.g., `BUILDWITHBUILDPIPER-OT-MS-V2`)
Then click **Save & Continue**.

![Step6](https://github.com/user-attachments/assets/b15a7bce-b011-4a1e-b7a7-24a8641829ff)

---

## Step 7: Varify your work
- here you will see newly created service

![alt](https://github.com/user-attachments/assets/b7e866e9-de92-482a-8868-05004129fe0e)

---

## 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1-6 | Service Configuration | create service, select environment, registry |
| 7 | Varify your work |
---

## 💡 Tips for Students

- Always double-check the **Dockerfile path** and **branch name** before triggering builds.  

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Microservice Configuration