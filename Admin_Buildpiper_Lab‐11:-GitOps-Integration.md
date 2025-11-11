## 🎯 Objective
This lab focuses on implementing **GitOps** — an automated approach that connects your **Git repository events** with BuildPiper to trigger CI/CD workflows automatically.  
You’ll learn how to configure **Git Event Listeners** to respond to Git actions such as commits, merges, or branch updates and seamlessly initiate builds or deployments.

---

## 🧭 Step 1: Access Git Event Section

Navigate to the **Integration** menu in the left sidebar, then select **Git Events**.  
This is where you’ll manage and monitor Git event listeners.  
These listeners help automate pipelines when code changes occur in the connected Git repository.

![Step 1 - Go to Integration Menu](https://github.com/user-attachments/assets/c85a4bfc-68d3-41b7-a8ba-95eacb20507b)

---

## 🧭 Step 2: Add a New Listener

Click on **“+ ADD LISTENER”** to create a new Git event listener.  
Each listener acts as a webhook endpoint that triggers specific BuildPiper jobs when matching events occur in your Git repository.

![Step 2 - Add Listener](https://github.com/user-attachments/assets/b698de4b-be5c-4906-b718-2949a5f48b13)

---

## 🧭 Step 3: Configure the Listener Details

In the **Create Event Listener** form:

- **Step 1:** Enter a descriptive **Listener Name** (e.g., `Astra-listener-event`)  
- **Step 2:** Select your **Git Repository URL**  
- **Step 3:** Click **Load Branches** to fetch available branches  
- **Step 4:** Choose your target **Branch** (e.g., `main` or `training`)  
- **Step 5:** Choose **Event Type** (commonly `Push`)

This setup ensures that every push to the selected branch triggers the defined action in BuildPiper.

![Step 3 - Configure Git Listener](https://github.com/user-attachments/assets/80326171-f2bc-496c-b661-4a5fb6607172)

---

## ⚙️ Step 4: Define Actions for Git Events

Now, specify what action should occur when the event is triggered:

- **Select Application:** Choose your target app (e.g., `rebit-training`)  
- **Listener Action Trigger:** Choose **Normal** (direct job trigger) or **Via Pipeline** (to use a preconfigured CI/CD pipeline)  
- **Select Environment:** Choose your working environment (e.g., `dev`)  
- **Select Service:** Choose the microservice to trigger (e.g., `astra`)  
- **Select Job Template:** Choose the preconfigured job to execute (e.g., `buildwithbuildpiper-ot-ms-v2`)  
- **Select Jobs:** Specify **Build**, **Deploy**, or **Build and Deploy**  
- **Available Deployments:** Select target deployments (choose “All” for full scope)

Finally, click **Save** to store your listener configuration.

![Step 4 - Define Actions](https://github.com/user-attachments/assets/dcacc9ed-3160-4b45-be6b-8e495350e300)

---

## 🧩 Step 5: Verify Listener Creation

Once saved, you’ll be redirected back to the **Manage Event Listeners** dashboard.  
Your new listener should now appear in the list, showing:
- **Listener Name**  
- **Event Type** (Push)  
- **Branch Name**  
- **Action** (Build/Deploy)  
- **Repository Link**

You can search or filter listeners easily to monitor all GitOps event bindings.

![Step 5 - Verify Listener](https://github.com/user-attachments/assets/b3a38e32-fb6f-48cb-af40-b09b63691205)

---

# ✅ Final Result
Your **GitOps Listener** is now active.  
Every new **push event** to your configured Git branch automatically triggers the selected job or pipeline inside BuildPiper.  
This completes the transition from **manual CI/CD execution** to **fully event-driven automation** — aligning with the GitOps best practice model.

---

# 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Go to Integration → Git Events | Open GitOps listener panel |
| 2 | Add New Listener | Start GitOps configuration |
| 3 | Configure Listener | Set repository, branch, and event |
| 4 | Define Actions | Link jobs and environment |
| 5 | Verify Listener | Confirm setup and repository linkage |

---

# 💡 Tips for Students

- 🔄 Use **GitOps** to eliminate manual trigger dependencies.  
- ⚙️ Always test listeners by making a small **commit or push** in your repo.  
- 🚦 For multi-environment setups, configure separate listeners for each environment (e.g., `dev`, `staging`, `prod`).  
- 🔐 Double-check repository access tokens or webhook permissions if triggers fail.  
- 📊 GitOps is ideal for teams seeking **traceable, declarative automation** — every change starts from Git!

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Integration Lab  
**Module:** GitOps Automation Workflow  

---
