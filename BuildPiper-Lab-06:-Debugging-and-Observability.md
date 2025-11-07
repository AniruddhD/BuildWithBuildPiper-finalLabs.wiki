# BuildPiper: Debugging and Observability

This lab focuses on monitoring and debugging deployed microservices within **BuildPiper**.  
It walks you through viewing deployment details, pod status, container metrics, and logs to understand and resolve issues efficiently.

---

## Step 1: Access the Monitoring Section

From the **Service Overview** page, locate your deployed service (e.g., `ASTRA`) under the selected environment.

- Each service card displays both **Build** and **Deploy Status** with their latest artifact versions.  
- Click on the **Monitoring icon** (highlighted on the right) to open the service-level observability dashboard.

![alt](https://github.com/user-attachments/assets/e6b82087-f3f9-43f9-aa65-5bd504e0a7e5)

---

## Step 2: View Deployment Status

Once inside the monitoring view, the **Deployment Status** tab opens by default.

This section provides:
- **Deployment success indicator**  
- **Artifact version** and **Namespace** details  
- **Timestamp of the latest deployment**  
- Option to **Restart Pods** or **View YAML**

---

### Deployment Insights

- The **deployment ring** visual shows how many pods are currently ready.  
- **Auto Scaling Status** indicates whether horizontal scaling is enabled.  
- **Conditions** table lists detailed deployment checks, including:
  - `Available` → Deployment has minimum availability.
  - `Progressing` → New ReplicaSet successfully created.

![alt](https://github.com/user-attachments/assets/6d72485c-60f3-4694-8af8-c5e92414faca)

---

## Step 3: Check Container Status

Below the deployment ring, review container-specific details under **Container Status**.

This section confirms:
- Total, Ready, Available, and Unavailable replicas  
- Individual container readiness and restart count  
- Any recorded events related to deployment activity

![alt](https://github.com/user-attachments/assets/9e8cbdb3-371f-4962-9a06-c44e16d2aa46)

---

## Step 4: Inspect Pod Status

Switch to the **PODS STATUS** tab to view the real-time state of pods associated with the selected deployment.

Here you can view:
- **ReplicaSet** and **Pod list**  
- Each **Pod’s status**, creation time, and uptime  
- **CPU** and **Memory utilization** via live Pod Matrix charts  
- **Pod Conditions** (e.g., `Initialized`, `Ready`, `ContainersReady`, `PodScheduled`)

![alt](https://github.com/user-attachments/assets/335f0bc9-92c0-4705-ae3c-63f03d0a8b18)

---

## Step 5: Explore Pod Details

Clicking on a pod expands its detailed view showing:
- **Pod name**
- **Labels** applied by Kubernetes
- **Pod uptime and message**
- **Condition list** with transition timestamps

Use this to verify if the pod is properly initialized and scheduled on a healthy node.

![alt](https://github.com/user-attachments/assets/f78a8401-f587-4240-a2d8-29eacfc1c9b8)

---

## Step 6: View Pod Events

The **Events** section displays Kubernetes events linked to the pod lifecycle.

It helps track:
- Image pull failures  
- Liveness/readiness probe issues  
- Restart triggers  
- Scheduling delays  

**Use this section** to correlate timestamps between deployments and runtime issues.

![alt](https://github.com/user-attachments/assets/febb2cc6-27ea-4e00-a4a6-406d3d4bb54a)

---

## Step 7: Inspect Containers

Navigate to the **Containers** tab to see in-depth information about the running container.

It includes:
- **Container ID**  
- **Image reference and image hash**  
- **Mount paths and volume bindings**  
- **Runtime state** (e.g., `running`, `terminated`)  
- **Restart count and start timestamp**

![alt](https://github.com/user-attachments/assets/97ccfc3e-3df4-4f61-b140-eee4dda2f572)

---

## Step 8: Review Logs for Live Debugging

The **Logs** tab is the most critical part of the debugging workflow.

It allows you to:
- Stream live logs from running pods  
- Filter by container name (if multiple containers exist)  
- Expand the window for better readability  
- Inspect application startup messages or runtime errors

Example:
```plaintext
Frontend running on port 3000
> node server.js
> frontend@1.0.0 start
```

![alt](https://github.com/user-attachments/assets/9ed12aba-2f90-448f-8b82-69033185a4d6)

---

## Step 9: Common Debugging Scenarios

| Issue | Possible Cause | Resolution |
|--------|----------------|-------------|
| **Pod in CrashLoopBackOff** | Application startup failure | Check **Logs** tab for runtime errors |
| **Pod in Pending** | Insufficient resources or PVC issues | Check **Events** for scheduling reasons |
| **Deployment failed** | Incorrect image tag or manifest error | Verify **image tag** and redeploy |
| **High memory usage** | Inefficient process or memory leak | Monitor **Pod Matrix** and resource limits |

📘 *Use this table to quickly diagnose common runtime issues observed during deployments.*

---

## Step 10: Observability Best Practices

- Always correlate **deployment times** with **pod log timestamps**.  
- Validate **ConfigMaps** and **Secrets** before redeploying.  
- Use **Events** for quick root-cause checks.  
- Track **CPU/Memory utilization** for optimization.  
- For repeated crashes, inspect **container YAML** details under the **Containers** tab.

---

## ✅ Final Result

By the end of this lab, you’ll be able to:
- Open and analyze the **Monitoring Dashboard** in BuildPiper.  
- View and interpret **deployment**, **pod**, and **container health**.  
- Use **logs** to identify the root cause of failures.  
- Validate fixes by **redeploying** and confirming pod stability.

📘 You now have full visibility into your microservice runtime and can confidently troubleshoot any service deployment.

---

## Quick Summary

| Step | Action | Description |
|------|---------|-------------|
| 1 | Open Monitoring | Access observability dashboard for service |
| 2 | View Deployment Status | Check deployment health, artifact, and replica count |
| 3 | Review Container Status | Validate readiness and restarts |
| 4 | Inspect Pod Status | View live CPU/memory metrics |
| 5 | Check Pod Events | Find reasons for pod restarts or failures |
| 6 | Explore Containers | Review image details and mounts |
| 7 | Review Logs | Debug startup and runtime issues |

---

## Tips for Students

- **Use timestamps wisely:** Match log times with deployment events for accurate root-cause analysis.  
- **Don’t skip Events:** It’s the first place Kubernetes records actual failures.  
- **Compare pods:** If one pod fails while others work, it’s likely an app-level bug.  
- **Monitor CPU/Memory trends:** Helps you spot bottlenecks early.  
- **Re-deploy smartly:** Always confirm ConfigMap/Secret alignment before triggering another deployment.

---

**Author:** BuildPiper Training Team