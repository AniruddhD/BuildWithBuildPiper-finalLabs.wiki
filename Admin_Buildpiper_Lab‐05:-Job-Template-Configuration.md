## 🎯 Objective
This lab focuses on **creating and managing Job Templates** in BuildPiper.  
A Job Template defines the sequence of actions (build, deploy, promote, rollback, etc.) that drive CI/CD workflows.  

By completing this lab, you’ll learn how to:
- Create a new job template  
- Clone existing templates  
- Manage and reorder job steps visually  
- Add, edit, or delete specific job stages  

---

# Step-by-Step Process

---

## Step 1: Navigate to the Job Templates Section

From the BuildPiper sidebar, navigate to **Application → Job Templates**.  
This section contains all pre-configured templates used for CI/CD automation across environments.

Here you can:
- View existing templates (e.g., *BUILDWITHBUILDPIPER-OT-MS-V2*)  
- See who last modified each template  
- Identify the current default template  

![step1](https://github.com/user-attachments/assets/5850cbc8-1357-4ba9-9fd9-f34297fbc43d)

---

## Step 2: Click “Create New” to Add a Template

To create your own Job Template, click the **“+ CREATE NEW”** button in the top-right corner of the Job Template dashboard.

![step2](https://github.com/user-attachments/assets/468f2ffa-cb41-40c6-8421-9de2b79f0fe7)

---

## Step 3: Configure Template Basic Details

A new setup window will appear. You’ll now define the template’s structure.

1. **Step 1 – Template Cloning Option:**  
   Enable the switch to choose whether you want to **clone** an existing default template (recommended for beginners).  

2. **Step 2 – Enter Template Name:**  
   Example: `rebit-training`

3. **Step 3 – Enter Template Description:**  
   Example: `This Job Template is designed for Rebit-Training builds and deployments.`

4. **Step 4 – Job Types:**  
   BuildPiper provides the following job types:
   - 🧩 Build Job  
   - 🚀 Deploy Job  
   - 🔄 Promote Job  
   - ↩️ Rollback Job  
   - ☁️ API Call Job  
   - 🧾 Jira Ticket Job  
   - ⚙️ Deploy ConfigMaps Job  
   - 🔐 Deploy Secrets Job  

Once filled, click **Save** to finalize.

![step3](https://github.com/user-attachments/assets/b8154759-50e0-4783-bd9f-6999df7f0060)

---

## Step 4: Confirmation Message

After saving, you’ll see a **success notification** —  
✅ *“Job Template created successfully.”*

Your new template (e.g., `REBIT-TRAINING`) will now appear in the list of available templates.

![step4](https://github.com/user-attachments/assets/fc0fda9d-a478-4512-9621-0d7bab9e7fac)

---

## Step 5: Manage Existing Templates

Each template card displays:
- Template Name  
- List of configured jobs  
- Last activity and author information  

To **Edit** or **Delete** a template:
- Click on the **three-dot menu (⋮)** on the top-right of the card.  
- Choose **Edit** to modify or **Delete** to remove.

![step5](https://github.com/user-attachments/assets/2eb791ed-2484-455a-9a3a-c20dabf6a1f6)

---

## Step 6: Edit the Template

When you click **Edit**, BuildPiper opens a **visual job editor** — known as the **Job Template Canvas**.

Here, you can:
- View all job categories (Build, Deploy, Promote, Rollback, etc.)
- Manage steps within each job visually

![step6](https://github.com/user-attachments/assets/d6a3ca96-f6af-4400-aaa4-6cea29d68a91)

---

## Step 7: Explore and Rearrange Steps

Each job (e.g., **Build Job**, **Deploy Job**) contains several predefined steps.  
You can:
- Drag and drop steps to reorder execution flow  
- Add or remove steps as per your build/deployment strategy  
- View standard actions such as:
  - `clone_repo`
  - `pre_hook`
  - `build_image`
  - `push_image`
  - `image_cleanup`
  - `post_hook`

> 💡 **Tip:**  
> The sequence of steps directly influences the behavior of the pipeline.  
> Ensure dependencies (like cloning before building) remain logically ordered.

---

## Step 8: Add New Steps (Optional)

At the bottom of the job section, click **“+ Add New Step”** to introduce a new command or integration.  
This can be used to:
- Add a custom validation step  
- Integrate third-party tools  
- Extend the job workflow for advanced scenarios  

![step8](https://github.com/user-attachments/assets/f3dd7c74-d8d9-433b-9133-881c9554ca10)

---

# ✅ Final Result

You’ve successfully created and customized a Job Template in BuildPiper.  
This template can now be linked to services and environments to automate CI/CD workflows efficiently.

### 🎯 Key Achievements:
- Designed a reusable job template  
- Cloned and customized job flows  
- Managed build/deploy sequences visually  
- Prepared the template for linking in service environments

---

# 📘 Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Job Template Section | Navigate via Application sidebar |
| 2 | Create New Template | Start new template creation |
| 3 | Configure Details | Add name, description, and job types |
| 4 | Save & Confirm | Create the template |
| 5 | Manage | Edit or delete via actions menu |
| 6 | Edit in Canvas | Visualize and manage steps |
| 7 | Rearrange Steps | Modify execution order |
| 8 | Add Custom Step | Extend template logic |

---

# 💡 Tips for Students

- Always **clone from a default template** to avoid manual setup errors.  
- Maintain consistent naming — e.g., *rebit-training-v1* or *backend-job-template*.  
- Regularly review job order to prevent build or deployment failures.  
- For advanced teams, switch to the **YAML mode** (top-right toggle) to view or export template definitions as code.  
- Keep one **default job template** for consistency across all services.

---

**Author:** BuildPiper Training Team  
**Lab Type:** Admin Configuration Lab  
**Module:** Job Template Workflow  
