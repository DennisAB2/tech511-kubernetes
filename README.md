# DevOps Project 10 Brief – Use Kubernetes to Create a 2-Tier Deployment

- [DevOps Project 10 Brief – Use Kubernetes to Create a 2-Tier Deployment](#devops-project-10-brief--use-kubernetes-to-create-a-2-tier-deployment)
  - [Overview](#overview)
  - [Task: Research Kubernetes](#task-research-kubernetes)
    - [Why is Kubernetes needed](#why-is-kubernetes-needed)
    - [Benefits of Kubernetes](#benefits-of-kubernetes)
    - [Success stories](#success-stories)
      - [1. Spotify](#1-spotify)
      - [2. AirBnb](#2-airbnb)
      - [3. Pinterest](#3-pinterest)
    - [Kubernetes architecture (include a diagram)](#kubernetes-architecture-include-a-diagram)
    - [The cluster setup](#the-cluster-setup)
      - [What is a cluster](#what-is-a-cluster)
      - [Master vs worker nodes](#master-vs-worker-nodes)
      - [Pros and cons of using managed service vs launching your own](#pros-and-cons-of-using-managed-service-vs-launching-your-own)
        - [Managed Service](#managed-service)
        - [Self-Hosted](#self-hosted)
      - [Control plane vs data plane](#control-plane-vs-data-plane)
    - [Kubernetes objects](#kubernetes-objects)
      - [Research the most common ones, e.g. Deployments, ReplicaSets, Pods](#research-the-most-common-ones-eg-deployments-replicasets-pods)
      - [What does it mean a pod is "ephemeral"](#what-does-it-mean-a-pod-is-ephemeral)
    - [How to mitigate security concerns with containers](#how-to-mitigate-security-concerns-with-containers)
    - [Maintained images](#maintained-images)
      - [What are they](#what-are-they)
      - [Pros and cons of using maintained images for your base container images](#pros-and-cons-of-using-maintained-images-for-your-base-container-images)
  - [Task: Get Kubernetes running using Docker Desktop](#task-get-kubernetes-running-using-docker-desktop)
    - [1. Open a Git Bash window (on Windows) or terminal (on Mac), and check if Kubernetes is running with this command:](#1-open-a-git-bash-window-on-windows-or-terminal-on-mac-and-check-if-kubernetes-is-running-with-this-command)
    - [2. If it's not running, you should get a message that you cannot connect. Leave this terminal window open](#2-if-its-not-running-you-should-get-a-message-that-you-cannot-connect-leave-this-terminal-window-open)
    - [3. In Docker Desktop, find the option to Enable Kubernetes and enable it](#3-in-docker-desktop-find-the-option-to-enable-kubernetes-and-enable-it)
    - [4. Once Docker Desktop shows Kubernetes as active, return to your terminal and run again:](#4-once-docker-desktop-shows-kubernetes-as-active-return-to-your-terminal-and-run-again)
  - [Task: Create Nginx deployment only](#task-create-nginx-deployment-only)
    - [1. Create a YAML file: nginx-deploy.yml](#1-create-a-yaml-file-nginx-deployyml)
    - [2. Create the deployment using the kubectl command](#2-create-the-deployment-using-the-kubectl-command)
    - [3. How to run the kubectl to get details on (the deployment, replicas, pods and how to see all three with one command)](#3-how-to-run-the-kubectl-to-get-details-on-the-deployment-replicas-pods-and-how-to-see-all-three-with-one-command)
    - [4. How to connect to your deployment (in your web browser using ClusterIP or localhost. If you can't, document why)](#4-how-to-connect-to-your-deployment-in-your-web-browser-using-clusterip-or-localhost-if-you-cant-document-why)
    - [5. Expose the Deployment](#5-expose-the-deployment)
  - [Task: Get a NodePort service running](#task-get-a-nodeport-service-running)
    - [1. Create a YAML file: nginx-service.yml in your repo techxxx-k8s in the subfolder /k8s-yaml-definitions/local-nginx-deploy](#1-create-a-yaml-file-nginx-serviceyml-in-your-repo-techxxx-k8s-in-the-subfolder-k8s-yaml-definitionslocal-nginx-deploy)
    - [2. Create the Service](#2-create-the-service)
    - [3. Verify the Service](#3-verify-the-service)
    - [4. In your web browser, go to port 30001 on your localhost](#4-in-your-web-browser-go-to-port-30001-on-your-localhost)
  - [Task: Increase replicas with no downtime](#task-increase-replicas-with-no-downtime)
    - [Method 1: Edit the deployment file in real-time](#method-1-edit-the-deployment-file-in-real-time)
    - [Method 2: Apply a modified deployment file](#method-2-apply-a-modified-deployment-file)
    - [Method 3: Use the scale command](#method-3-use-the-scale-command)
  - [Task: Delete K8s deployments and services](#task-delete-k8s-deployments-and-services)
      - [1. Make Sure you’re in the Right Directory](#1-make-sure-youre-in-the-right-directory)
      - [2. Delete Using YAML Manifest Files](#2-delete-using-yaml-manifest-files)
      - [3. Verify everything is deleted](#3-verify-everything-is-deleted)
  - [Task: K8s deployment of NodeJS Sparta test app](#task-k8s-deployment-of-nodejs-sparta-test-app)
    - [K8s Architecture Diagram for Sparta Node App Deployment](#k8s-architecture-diagram-for-sparta-node-app-deployment)
    - [Deployment of Sparta App (w/out Database)](#deployment-of-sparta-app-wout-database)
      - [1. Create sparta-app-deploy.yml](#1-create-sparta-app-deployyml)
      - [2. Create sparta-app-service.yml](#2-create-sparta-app-serviceyml)
      - [3. Deploy the App (without DB)](#3-deploy-the-app-without-db)
      - [4. Access in Browser](#4-access-in-browser)
    - [Deployment of Sparta App (w/ Database)](#deployment-of-sparta-app-w-database)
      - [1. Create Sparta-App Deploy YAML](#1-create-sparta-app-deploy-yaml)
      - [2. Create Sparta-App Service YAML](#2-create-sparta-app-service-yaml)
      - [3. Create MongoDB Deploy YAML](#3-create-mongodb-deploy-yaml)
      - [4. Create MongoDB Service YAML](#4-create-mongodb-service-yaml)
      - [5. Deploy the App (With DB)](#5-deploy-the-app-with-db)
      - [6. Access the App in browser](#6-access-the-app-in-browser)
      - [7. Seed database](#7-seed-database)
  - [Task: Create 2-tier deployment with PV for database](#task-create-2-tier-deployment-with-pv-for-database)
    - [Kubernetes architecture with the PV and PVC](#kubernetes-architecture-with-the-pv-and-pvc)
    - [1. Create Persistent Volume (PV)](#1-create-persistent-volume-pv)
    - [2. Create Persistent Volume Claim (PVC)](#2-create-persistent-volume-claim-pvc)
    - [3. Modify MongoDB Deployment to Use PVC](#3-modify-mongodb-deployment-to-use-pvc)
    - [4. MongoDB Service (ClusterIP) - No Changes](#4-mongodb-service-clusterip---no-changes)
    - [5. Sparta NodeJS App: (Deployment + Service) - No Changes](#5-sparta-nodejs-app-deployment--service---no-changes)
    - [6. Deploy Everything - Apply all manifests](#6-deploy-everything---apply-all-manifests)
    - [7. Check PV \& PVC](#7-check-pv--pvc)
    - [8. Verify the App Works](#8-verify-the-app-works)
    - [9. Test Persistence](#9-test-persistence)
    - [10. Clean Up When Done](#10-clean-up-when-done)
  - [Task: Research types of autoscaling with K8s](#task-research-types-of-autoscaling-with-k8s)
    - [1. Horizontal Pod Autoscaler (HPA)](#1-horizontal-pod-autoscaler-hpa)
    - [2. Vertical Pod Autoscaler (VPA)](#2-vertical-pod-autoscaler-vpa)
    - [3. Cluster Autoscaler (CA)](#3-cluster-autoscaler-ca)
    - [Custom Metrics Autoscaling](#custom-metrics-autoscaling)
  - [Task: Use Horizontal Pod Autoscaler (HPA) to Scale the App](#task-use-horizontal-pod-autoscaler-hpa-to-scale-the-app)
    - [1. Install Metrics Server](#1-install-metrics-server)
    - [2. Deploy App (Frontpage only)](#2-deploy-app-frontpage-only)
    - [3. Create HPA for the App](#3-create-hpa-for-the-app)
    - [4. Observe current replica count](#4-observe-current-replica-count)
    - [5. Load Test Using Apache Bench (ab)](#5-load-test-using-apache-bench-ab)
    - [6. Watch Autoscaler in Action](#6-watch-autoscaler-in-action)
    - [7: Verify Scaling Down](#7-verify-scaling-down)
    - [8. How HPA Works Internally](#8-how-hpa-works-internally)
    - [BLOCKER: Kubernetes Metrics Server Not Working](#blocker-kubernetes-metrics-server-not-working)
      - [Overview](#overview-1)
      - [Why this happens?](#why-this-happens)
      - [Fix Steps (Working Solution)](#fix-steps-working-solution)
        - [1. Edit Metrics Server Deployment Config](#1-edit-metrics-server-deployment-config)
        - [2. Confirm Metrics API Is Healthy](#2-confirm-metrics-api-is-healthy)
        - [3. Add CPU \& Memory Requests to App Deployment](#3-add-cpu--memory-requests-to-app-deployment)
        - [4. Wait \& Verify Metrics Collection](#4-wait--verify-metrics-collection)
        - [5. Verify HPA Shows Actual CPU Usage](#5-verify-hpa-shows-actual-cpu-usage)
  - [Task: Remove PVC and retain data in Persistent Volume](#task-remove-pvc-and-retain-data-in-persistent-volume)
    - [1. Run Sparta App + DB](#1-run-sparta-app--db)
    - [2. Seed Database](#2-seed-database)
    - [3. Check current PV \& PVC](#3-check-current-pv--pvc)
    - [4. Testing Retention by Deleting PVC](#4-testing-retention-by-deleting-pvc)
    - [5. Recreate PVC and Reattach PV](#5-recreate-pvc-and-reattach-pv)
    - [6. Check `posts` page](#6-check-posts-page)
    - [7. Re-do steps](#7-re-do-steps)
    - [8. Make the PV Reusable Again](#8-make-the-pv-reusable-again)
    - [9. Recreate the PVC to Bind the PV](#9-recreate-the-pvc-to-bind-the-pv)
  - [Task: Setup minikube on a cloud instance running Ubuntu 22.04 LTS](#task-setup-minikube-on-a-cloud-instance-running-ubuntu-2204-lts)
    - [Requirements](#requirements)
    - [1. Launch a Cloud Instance](#1-launch-a-cloud-instance)
    - [2. SSH into the instance:](#2-ssh-into-the-instance)
    - [3. Install Prerequisites - Update and install base tools](#3-install-prerequisites---update-and-install-base-tools)
    - [4. Install Docker](#4-install-docker)
    - [5. Install kubectl](#5-install-kubectl)
    - [6. Install Minikube](#6-install-minikube)
    - [7. Start Minikube (using Docker driver)](#7-start-minikube-using-docker-driver)
    - [8. Enable Minikube Addons](#8-enable-minikube-addons)
  - [Task 2: Deploy First App (Nginx on Minikube)](#task-2-deploy-first-app-nginx-on-minikube)
    - [First App Deployment](#first-app-deployment)
      - [1. Create Deployment YAML](#1-create-deployment-yaml)
      - [2. Test Locally (Inside the VM)](#2-test-locally-inside-the-vm)
      - [4. Configure Reverse Proxy (Expose Publicly)](#4-configure-reverse-proxy-expose-publicly)
      - [5. Test from Browser](#5-test-from-browser)
    - [Second App Deployment](#second-app-deployment)
      - [1. Create Deployment YAML](#1-create-deployment-yaml-1)
      - [3. Enable LoadBalancer with minikube tunnel](#3-enable-loadbalancer-with-minikube-tunnel)
      - [3. Test Connectivity (locally)](#3-test-connectivity-locally)
      - [4. Update Reverse Proxy (for external access)](#4-update-reverse-proxy-for-external-access)
      - [5. Test from Browser](#5-test-from-browser-1)
    - [Third App Deployment](#third-app-deployment)
      - [1. Create Deployment YAML](#1-create-deployment-yaml-2)
      - [2. Check node port](#2-check-node-port)
      - [3. Check hello-minikube pod](#3-check-hello-minikube-pod)
      - [4. Run Tunnel](#4-run-tunnel)
      - [5. Update Reverse Proxy (for external access for this app)](#5-update-reverse-proxy-for-external-access-for-this-app)
      - [6. Test from Browser](#6-test-from-browser)
    - [All Services Running at the same time](#all-services-running-at-the-same-time)
    - [Why and How to Use minikube tunnel](#why-and-how-to-use-minikube-tunnel)
    - [Cleanup and Removing Deployments](#cleanup-and-removing-deployments)
    - [Getting Kubernetes Working Again After Reboot](#getting-kubernetes-working-again-after-reboot)
      - [1. Start Docker](#1-start-docker)
      - [2. Start minikube](#2-start-minikube)
      - [3. Apply YAML manfifest files (deployments / services)](#3-apply-yaml-manfifest-files-deployments--services)
      - [4. Restart the Minikube Tunnel](#4-restart-the-minikube-tunnel)
      - [5. Verify Cluster and Services](#5-verify-cluster-and-services)
  - [Task: Use Kubernetes to deploy the Sparta test app in the cloud](#task-use-kubernetes-to-deploy-the-sparta-test-app-in-the-cloud)
    - [1. Environment Setup](#1-environment-setup)
    - [2. Create Kubernetes DB YAML file Manifest](#2-create-kubernetes-db-yaml-file-manifest)
    - [3. Create Kubernetes App Deployment + Service YAML file Manifest](#3-create-kubernetes-app-deployment--service-yaml-file-manifest)
    - [4. Apply `sparta-db-deployment-service.yml` \& `sparta-app-deployment-service.yml` YAML manifest files](#4-apply-sparta-db-deployment-serviceyml--sparta-app-deployment-serviceyml-yaml-manifest-files)
    - [5. Enable Metrics Server](#5-enable-metrics-server)
    - [6. Enable HPA](#6-enable-hpa)
    - [7. Nginx Reverse Proxy (Port 80)](#7-nginx-reverse-proxy-port-80)
    - [8. Access App](#8-access-app)
    - [9. Auto-start Minikube on Reboot](#9-auto-start-minikube-on-reboot)
    - [10. Verification](#10-verification)
    - [BLOCKER: App failed to start due to insufficient disk space](#blocker-app-failed-to-start-due-to-insufficient-disk-space)


## Overview

- This goal of this project is to containerise the deployment of the Sparta test app (which uses Node JS v20) and database using Kubernetes.

## Task: Research Kubernetes

### Why is Kubernetes needed

- Kubernetes was created to automate container orchestration — i.e., to handle deployment, scaling, networking, and recovery of containerised applications efficiently.

  - As applications grow and use many containers, managing them manually becomes difficult.

### Benefits of Kubernetes

- Scalability: Automatically scale up/down based on demand
- High availability: If a node or pod fails, Kubernetes reschedules workloads automatically
- Self-healing:	Restarts failed containers automatically
- Rolling updates: Deploy new versions with zero downtime
- Load balancing: Built-in service discovery and traffic distribution
- Portability: Runs on any cloud or on-prem environment
- Resource optimisation: Efficiently allocates CPU and memory among workloads
- Declarative configuration:Everything defined in YAML — version-controlled and reproducible

### Success stories

#### 1. Spotify
   - Migrated microservices to Kubernetes for scalability
     - Improved deployment speed and reliability

#### 2. AirBnb
   - Automated deployment pipelines using K8s
     - Faster app iteration and resilience

#### 3. Pinterest
   - Scaled platform during peak usage
     - Efficiently managed thousands of containers

### Kubernetes architecture (include a diagram)

![Kubernetes Architecture Diagram](<images/Screenshot 2025-10-27 at 11.56.35.png>)

### The cluster setup

#### What is a cluster

- A Kubernetes cluster is a group of machines (nodes) that work together to run containerised applications.

- Consists of:
  - 1 or more Control Plane (master) nodes
  - Multiple Worker nodes

#### Master vs worker nodes

- Control Plane (Master): Manages the cluster; makes scheduling and scaling decisions
- Worker Nodes: Run the actual application workloads (pods/containers)
  - Kubelet: Node agent ensuring pods are running properly
  - Kube-proxy: Handles internal/external networking for services
  - Container Runtime: Software that runs containers (Docker, containerd, etc.)

#### Pros and cons of using managed service vs launching your own

##### Managed Service

- Examples: AWS EKS, GKE, AKS
- Pros:
  - Simplifies setup and maintenance
  - Built-in Scaling
  - Automatic upgrades
- Cons:
  - More expensive
  - Less control over underlying nodes

##### Self-Hosted 

- Examples: On EC2 Instance, Bare Metal
- Pros:
  - Full control and customisation
- Cons:
  - Requires more setup, patching, and management effort

#### Control plane vs data plane

- Control Plane: Handles cluster management logic: API Server, Scheduler, etcd, Controller Manager
- Data Plane: Executes workloads (pods, containers) and reports status back to the control plane

### Kubernetes objects

#### Research the most common ones, e.g. Deployments, ReplicaSets, Pods

- Everything in Kubernetes is represented by an object — defined in YAML

  - Pod: Smallest deployable unit; a group of one or more containers sharing resources
  - ReplicaSet: Ensures a specified number of pod replicas are running
  - Deployment: Manages ReplicaSets; handles rolling updates and rollbacks
  - Service: Exposes pods to the network; provides stable endpoints and load balancing
  - Ingress: Manages external HTTP/HTTPS access to services
  - ConfigMap: Stores configuration data separate from application code
  - Secret: Stores sensitive data (passwords, API keys) securely
  - Namespace: Organises resources into virtual clusters within one physical cluster
  - Volume / PersistentVolume: Provides storage to pods (ephemeral or persistent)

#### What does it mean a pod is "ephemeral"

- Ephemeral means temporary / short-lived.
- If a pod crashes or a node restarts, Kubernetes destroys it and spins up a new one.
  - This new pod gets a new IP and ID — so data stored inside the pod’s container is lost unless you use a Persistent Volume

### How to mitigate security concerns with containers

- Running containers as root: Always use a non-root user in Dockerfiles
- Unpatched base images: Regularly rebuild using updated base images
- Open ports and insecure APIs: Use Network Policies and RBAC
- Secrets in environment variables: Store secrets in Kubernetes Secret objects
- Image tampering: Use image signing and scanning tools (e.g., Trivy, Clair)
- Container breakout risks: Use read-only filesystems and sandboxed runtimes (gVisor, Kata)

### Maintained images

#### What are they

- 'Maintained' AKA 'Official' images are actively updated, verified, and security-patched container images maintained by trusted vendors or communities (e.g., Docker, Ubuntu, Node.js, NGINX).

- e.g. Dockerfile

```
FROM node:20
```

- This uses the official Node.js maintained image from Docker Hub.

#### Pros and cons of using maintained images for your base container images

- Pros:

  - Security: Regularly patched for vulnerabilities
  - Stability: Verified versions and dependencies
  - Documentation & Support: Officially maintained with clear usage docs
  - Community trust: Widely used and tested

- Cons:

- Less control: Harder to modify internal dependencies
- Larger image size: May include unnecessary components
- Dependency updates may break apps: Updates can introduce new behaviour

## Task: Get Kubernetes running using Docker Desktop


### 1. Open a Git Bash window (on Windows) or terminal (on Mac), and check if Kubernetes is running with this command:

   ```
   kubectl get service
   ```

### 2. If it's not running, you should get a message that you cannot connect. Leave this terminal window open

   ![kubectl get service error in terminal](<images/Screenshot 2025-10-27 at 12.15.06.png>)

   - This means Kubernetes isn’t active yet

### 3. In Docker Desktop, find the option to Enable Kubernetes and enable it

   - Open Docker Desktop -> Click Settings (gear icon) at top-right hand corner -> Go to 'Kubernetes' tab on the left side bar pane -> Check the box next to 'Enable Kubernetes'-> Click 'Apply' -> Click Install 

   ![alt text](<images/Screenshot 2025-10-27 at 12.20.37.png>)

   - Docker Desktop will:
     - Download Kubernetes components (API server, controller manager, etc.)
     - Set up a single-node Kubernetes cluster
     - Configure your local `kubectl` context automatically

   ![alt text](<images/Screenshot 2025-10-27 at 12.22.56.png>)


### 4. Once Docker Desktop shows Kubernetes as active, return to your terminal and run again:

   ```
   kubectl get service
   ```
   ![alt text](<images/Screenshot 2025-10-27 at 12.23.34.png>)



## Task: Create Nginx deployment only

### 1. Create a YAML file: nginx-deploy.yml

   [nginx-deploy YAML code](nginx-deploy.yml)

   - `apiVersion: apps/v1`: Version of the Kubernetes API for deployments
   - `kind: Deployment`: Specifies that this is a Deployment object
   - `metadata.name`:The name of your deployment
   - `replicas: 3`: Number of identical pod replicas to run
   - `selector`: Tells Kubernetes which pods belong to this deployment
   - `template` Defines the pod template used to create the replicas
   - `app: nginx`Label for grouping and filtering resources
   - `image`: Docker Hub image to pull and run
   - `containerPort: 80`: Port inside the container exposed to the cluster


### 2. Create the deployment using the kubectl command

   ```
   kubectl apply -f nginx-deploy.yml
   ```

   - If succesful, output will be:

     ```
     deployment.apps/nginx-deployment created
     ```

### 3. How to run the kubectl to get details on (the deployment, replicas, pods and how to see all three with one command)

   - Check the deployment

     ```
     kubectl get deployments
     ```
     ![alt text](<images/Screenshot 2025-10-27 at 12.42.13.png>)
   - Check the ReplicaSet

     ```
     kubectl get rs
     ```
     ![alt text](<images/Screenshot 2025-10-27 at 12.42.24.png>)
   - Check the Pods

     ```
     kubectl get pods
     ```
     ![alt text](<images/Screenshot 2025-10-27 at 12.42.44.png>)

   - See All Three at Once

     ```
     kubectl get all

     ```
   ![alt text](<images/Screenshot 2025-10-27 at 12.43.27.png>)

### 4. How to connect to your deployment (in your web browser using ClusterIP or localhost. If you can't, document why)

   - BLOCKER: `This site can’t be reached`

     ![alt text](<images/Screenshot 2025-10-27 at 12.45.44.png>)

     - Why?

       - At this stage, the NGINX pods exist inside the cluster, but they are not yet exposed to the local machine.

       - By default, Kubernetes creates an internal ClusterIP service for communication within the cluster — not accessible via localhost.
         - Pods have private IPs — only accessible inside the cluster.
         - ClusterIP services (the default type) are internal only.

       ![alt text](<images/Screenshot 2025-10-27 at 12.48.30.png>)

       - As you can see from using the `kubectl get service` there is no external ip - it’s not exposed outside the cluster.
         - You need to expose it via:
           - a NodePort service (to access via localhost or EC2 IP)
           - or a LoadBalancer service (on cloud-managed clusters)


### 5. Expose the Deployment

   ```
   kubectl expose deployment nginx-deployment --type=NodePort --port=80
   ```
   ![alt text](<images/Screenshot 2025-10-27 at 12.53.14.png>)


- Now check:

  ```
  kubectl get service
  ```

  ![alt text](<images/Screenshot 2025-10-27 at 12.53.42.png>)

- Can now access it at:

  ```
  http://localhost:<node-port>
  ```

  ```
  http://localhost:31435
  ```
  ![alt text](<images/Screenshot 2025-10-27 at 12.55.26.png>)



## Task: Get a NodePort service running

### 1. Create a YAML file: nginx-service.yml in your repo techxxx-k8s in the subfolder /k8s-yaml-definitions/local-nginx-deploy

   [nginx-service YAML code](nginx-service.yml)

   - `type: NodePort`: Exposes the service on a port on each node (so accessible via localhost)
   - `selector.app: nginx`: Matches pods with the same label (app: nginx) — ties to your deployment
   - `port: 80`: Port the service exposes inside the cluster
   - `targetPort: 80`: Port the pod’s container listens on
   - `nodePort: 30001`: Port on your host machine you’ll access via browser (`localhost:30001`)


### 2. Create the Service


   ```
   kubectl apply -f nginx-service.yml
   ```

   - Output will be:

   ```
   service/nginx-svc created
   ```

### 3. Verify the Service

   ```
   kubectl get services
   ```

   - Output:

     ![alt text](<images/Screenshot 2025-10-27 at 13.09.54.png>)


### 4. In your web browser, go to port 30001 on your localhost

   ```
   http://localhost:30001
   ```


   ![alt text](<images/Screenshot 2025-10-27 at 13.12.35.png>)


## Task: Increase replicas with no downtime


### Method 1: Edit the deployment file in real-time

- a) Use `kubectl edit`

  ```
  kubectl edit deployment nginx-deployment
  ```

  ![alt text](<images/Screenshot 2025-10-27 at 13.26.00.png>)

- b) Output:

  ![alt text](<images/Screenshot 2025-10-27 at 13.27.17.png>)

- c. Make sure the number of replicas has increased to 4

  ```
  kubectl get pods
  ```
  ![alt text](<images/Screenshot 2025-10-27 at 13.28.18.png>)

  - You’ll see 4 running pods now.

### Method 2: Apply a modified deployment file

- a) Edit YAML file you made which created your nginx-deployment [Edited nginx-deploy YAML code](nginx-deploy.yml)

  ```
  nano nginx-deploy.yml
  ```

  ![alt text](<images/Screenshot 2025-10-27 at 13.33.04.png>)
  

- b) Change the number of replicas to 5 and apply the changes you made using the updated YAML file without deleting the existing nginx-deployment

  ```
  kubectl apply -f nginx-deploy.yml
  ```

  - Output: 

    ![alt text](<images/Screenshot 2025-10-27 at 13.42.48.png>)

    - Kubernetes will detect the change and update the deployment automatically — no need to delete or recreate it.

- c) Make sure the number of replicas has increased to 5 


  ```
  kubectl get deployments
  ```

  ```
  kubectl get pods
  ```

  ![alt text](<images/Screenshot 2025-10-27 at 13.44.20.png>)


### Method 3: Use the scale command

- a. Use the kubectl scale command to change the number of replicas from 5 to 6

  ```
  kubectl scale deployment nginx-deployment --replicas=6
  ```
  ![alt text](<images/Screenshot 2025-10-27 at 13.47.45.png>)

- b. Make sure the number of replicas has increased to 6

  ![alt text](<images/Screenshot 2025-10-27 at 13.48.07.png>)



## Task: Delete K8s deployments and services

#### 1. Make Sure you’re in the Right Directory

   ```
   cd Desktop/github/tech511-kubernetes/
   ```
   ![alt text](<images/Screenshot 2025-10-27 at 13.53.35.png>)

#### 2. Delete Using YAML Manifest Files

   - `kubectl delete -f <file>` tells Kubernetes to delete whatever resources are defined inside that YAML manifest.

   ```
   kubectl delete -f nginx-deploy.yml
   kubectl delete -f nginx-service.yml
   ```

   ![alt text](<images/Screenshot 2025-10-27 at 13.56.33.png>)


#### 3. Verify everything is deleted 

   - Check Deployments:

     ```
     kubectl get deployments
     ```

   - Check Services:
     ```
     kubectl get services
     ```

   - Check ReplicaSets:
     ```
     kubectl get rs
     ```

   - Check Pods:

     ```
     kubectl get pods
     ```
   - Check with one command 

     ```
     kubectl get all
     ```

   ![alt text](<images/Screenshot 2025-10-27 at 14.00.26.png>)


## Task: K8s deployment of NodeJS Sparta test app

### K8s Architecture Diagram for Sparta Node App Deployment

![alt text](<images/Screenshot 2025-10-27 at 15.23.36.png>)
### Deployment of Sparta App (w/out Database)


#### 1. Create sparta-app-deploy.yml

   [Sparta-app-deploy YAML file code for Sparta App](local-nodejs20-app-deploy/sparta-app-deploy.yml)


#### 2. Create sparta-app-service.yml

   [Sparta-app-service YAML file code for Sparta App](local-nodejs20-app-deploy/sparta-app-service.yml)

#### 3. Deploy the App (without DB)

   ```
   kubectl apply -f sparta-app-deploy.yml
   kubectl apply -f sparta-app-service.yml
   ```
   ![alt text](<images/Screenshot 2025-10-27 at 14.21.33.png>)


   - Verify

   ```
   kubectl get all
   ```
   ![alt text](<images/Screenshot 2025-10-27 at 14.22.13.png>)


#### 4. Access in Browser

   ```
   http://localhost:30002
   ```

   ![alt text](<images/Screenshot 2025-10-27 at 14.23.06.png>)


### Deployment of Sparta App (w/ Database)

#### 1. Create Sparta-App Deploy YAML
   [sparta-app-deploy YAML code](local-nodejs20-app-db-deploy/sparta-app-deploy.yml)

#### 2. Create Sparta-App Service YAML
   [sparta-app-service YAML code](local-nodejs20-app-db-deploy/sparta-app-service.yml)

#### 3. Create MongoDB Deploy YAML
   [mongo-deploy YAML code](local-nodejs20-app-db-deploy/mongo-deploy.yml)

   - `volumeMounts` (inside the container)

     ```
     volumeMounts:
       - name: mongo-data
         mountPath: /data/db
     ```
     - Inside the MongoDB container, the directory `/data/db` (where Mongo normally stores all its data files) will be mapped to a Kubernetes volume called `mongo-data`

   - `volumes` (on pod level)

   ```
   volumes:
     - name: mongo-data
       emptyDir: {}
   ```

   - This defines what type of volume mongo-data actually is..
     -  `emptyDir: {}` volume
        - Kubernetes creates a temporary directory on the node’s filesystem.
        - The directory is empty when the pod starts.
        - The directory lives as long as the pod lives.
        - When the pod is deleted, all data is permanently deleted.

   - Overall, this part of the configurations tells Kubernetes to create a temporary storage space for MongoDB’s data files (`/data/db`) inside each pod — and automatically delete it when the pod is deleted

#### 4. Create MongoDB Service YAML
   [mongo-service YAML code](local-nodejs20-app-db-deploy/mongo-service.yml)

   - Why use of `ClusterIP` instead of `NodePort` like in `sparta-app-deploy` YAML file

     ```
     spec:
       type: ClusterIP
     ```
     - MondoDB only needs to be accessible by the NodeJS app inside the cluster
     - No one outside (like your browser) should access it directly unlike use `NodePort` which exposes the app to the internet
     - Other pods and services in Kubernetes can talk to it via a stable internal IP.
     - `ClusterIP` keeps it internal and secure.

#### 5. Deploy the App (With DB)

   ```
   kubectl apply -f mongo-deploy.yml
   kubectl apply -f mongo-service.yml
   kubectl apply -f sparta-app-deploy.yml
   kubectl apply -f sparta-app-service.yml
   ```


   - Verify all resources

     ```
     kubectl get all
     ```

     ![alt text](<images/Screenshot 2025-10-27 at 14.31.23.png>)


#### 6. Access the App in browser

   - `/posts` page

     ```
     http://localhost:30002/posts
     ```
     ![alt text](<images/Screenshot 2025-10-27 at 14.32.31.png>)

#### 7. Seed database


   ```
   kubectl exec -it <sparta-node-pod-name> -- node seeds/seed.js
   ```

   ```
   kubectl get pods
   ```
   ![alt text](<images/Screenshot 2025-10-27 at 14.35.12.png>)

   ```
   sparta-node-deployment-c756bd688-nxths
   sparta-node-deployment-c756bd688-r8mm4 
   sparta-node-deployment-c756bd688-vfbl4
   ```

   ```
   kubectl exec -it sparta-node-deployment-c756bd688-nxths -- node seeds/seed.js
   ```

   - Database seeded
     ![alt text](<images/Screenshot 2025-10-27 at 14.35.57.png>)

     ![alt text](<images/Screenshot 2025-10-27 at 14.36.27.png>)



## Task: Create 2-tier deployment with PV for database

### Kubernetes architecture with the PV and PVC

![alt text](<Screenshot 2025-10-28 at 13.14.35.png>)

- PV (Persistent Volume): The actual storage on the host/node.
- PVC (Persistent Volume Claim): Mongo’s request for storage (claims PV).
- ClusterIP: Internal service for Mongo.
- NodePort: External service for app.
- MongoDB uses `/data/db` → linked to PVC → linked to PV → linked to local disk.
- Even if Mongo Pod is deleted, data remains on PV.


### 1. Create Persistent Volume (PV)

   - The PV defines a piece of storage available in the cluster.

   - Code: [mongo-pv.yml](local-nodejs20-app-db-pv-deploy/mongo-pv.yml)


   - `storage: 500Mi`: small allocation (good for local dev)
   - `hostPath`: uses the local machine’s filesystem (Docker Desktop stores it inside its VM)
   - `ReadWriteOnce`: can be mounted by one pod at a time (suitable for Mongo)

### 2. Create Persistent Volume Claim (PVC)

   - The PVC is what the Mongo deployment actually requests

   - Code: [mongo-pvc.yml](local-nodejs20-app-db-pv-deploy/mongo-pvc.yml)

     - This claim will automatically bind to the mongo-pv because:

       - The access mode matches (ReadWriteOnce)
       - The requested size (500Mi) fits the available PV


### 3. Modify MongoDB Deployment to Use PVC

   - Code: [mongo-deploy.yml](local-nodejs20-app-db-pv-deploy/mongo-deploy.yml)

     - `mountPath: /data/db`: where Mongo stores its data

     - Update:
       - The `persistentVolumeClaim` ensures Mongo writes to storage that persists beyond pod deletion.

### 4. MongoDB Service (ClusterIP) - No Changes

   - Code: [mongo-service.yml](local-nodejs20-app-db-pv-deploy/mongo-service.yml)

### 5. Sparta NodeJS App: (Deployment + Service) - No Changes

   - Code (Sparta App Deployment): [sparta-app-deploy.yml](local-nodejs20-app-db-pv-deploy/sparta-app-deploy.yml)

   - Code (Sparta App Service): [sparta-app-service.yml](local-nodejs20-app-db-pv-deploy/sparta-app-service.yml)


### 6. Deploy Everything - Apply all manifests

   ```
   kubectl apply -f mongo-pv.yml
   kubectl apply -f mongo-pvc.yml
   kubectl apply -f mongo-deploy.yml
   kubectl apply -f mongo-service.yml
   kubectl apply -f sparta-app-deploy.yml
   kubectl apply -f sparta-app-service.yml
   ```

### 7. Check PV & PVC

   ```
   kubectl get pv
   kubectl get pvc
   ```
   ![alt text](<Screenshot 2025-10-28 at 12.42.22.png>)
   
   - `STATUS` should be `Bound` which means the PV and PVC are successfully linked.


### 8. Verify the App Works

   - Visit:

     ```
     http://localhost:30001
     ```
     ![alt text](<Screenshot 2025-10-28 at 12.43.36.png>)


   - Visit /posts page after seeding the DB:

     ```
     kubectl exec -it <sparta-node-pod> -- node seeds/seed.js
     ```

     ```
     kubectl exec -it sparta-node-deployment-c756bd688-r8mm4 -- node seeds/seed.js
     ```

     ![alt text](<Screenshot 2025-10-28 at 12.45.22.png>)

     ![alt text](<Screenshot 2025-10-28 at 12.45.47.png>)


### 9. Test Persistence

   - Step 1: Delete the Mongo pod

     ```
     kubectl delete pod -l app=mongo
     ```

     ![alt text](<Screenshot 2025-10-28 at 12.47.29.png>)


   - Step 2: Check that a new pod starts

      ```
      kubectl get pods
      ```

      You’ll see a new Mongo pod running automatically (Kubernetes recreated it).

      ![alt text](<Screenshot 2025-10-28 at 12.47.51.png>)


   - Step 3: Visit `/posts`

     The same data is still there because Mongo stored data in `/data/db`, which points to the Persistent Volume.
     ![alt text](<Screenshot 2025-10-28 at 12.49.40.png>)



### 10. Clean Up When Done

  ```
  kubectl delete -f .
  kubectl delete pv mongo-pv
  kubectl delete pvc mongo-pvc
  ```

  ![alt text](<Screenshot 2025-10-28 at 12.52.07.png>)
  PV and PVC should now be gone:


  ```
  kubectl get pv
  kubectl get pvc
  ```

  ![alt text](<Screenshot 2025-10-28 at 12.52.38.png>)



## Task: Research types of autoscaling with K8s

- Autoscaling in Kubernetes automatically adjusts the number of pods, nodes, or resources based on real-time demand (like CPU usage, memory load, or custom metrics).

- It ensures your application:
  - Has enough capacity under heavy load
  - Saves resources (and cost) during low usage

### 1. Horizontal Pod Autoscaler (HPA)

- Most common type of autoscaling.
  - Monitors CPU or memory usage (via the Metrics Server)
  - Increases or decreases the number of pod replicas in a Deployment, ReplicaSet, or StatefulSe 

- Example Code
  ```
  kubectl autoscale deployment sparta-node-deployment --min=3 --max=10 --cpu-percent=80
  ```
  - If CPU usage across pods exceeds 80%, HPA increases replicas (up to 10).
  - If it falls below 80%, it scales back down (to minimum 3).

- Requirements:
  - Metrics Server installed (collects resource usage)
  - Works best for stateless apps (like your NodeJS frontend)

### 2. Vertical Pod Autoscaler (VPA)

- Overview
  - Adjusts the resources (CPU, memory) requested by each pod — not the number of pods.
  - Useful for workloads that are stateful or long-running.
  - Helps right-size pods over time for better resource efficiency.


### 3. Cluster Autoscaler (CA)

- Overview
  - Works at the node (machine) level — not pods.
  - Adds new nodes when the cluster doesn’t have enough resources to schedule pods.
  - Removes underutilized nodes when workloads decrease.

- Used by:
  - Cloud providers like AWS (EKS), GCP (GKE), Azure (AKS)
  - Integrated with managed autoscaling groups (e.g., AWS Auto Scaling Group)

- Example:
  - When HPA scales up pods but the cluster has no free capacity, Cluster Autoscaler adds a new node automatically.

### Custom Metrics Autoscaling


- Kubernetes can also autoscale using custom or external metrics — e.g.:
  - Request count (per second)
  - Queue length
  - API latency


- This uses Custom Metrics API or tools like:
  - KEDA (Kubernetes Event-driven Autoscaling)



## Task: Use Horizontal Pod Autoscaler (HPA) to Scale the App


### 1. Install Metrics Server 

```
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

- Verify:

  ```
  kubectl get deployment metrics-server -n kube-system
  ```

  ![alt text](<Screenshot 2025-10-28 at 13.43.39.png>)

### 2. Deploy App (Frontpage only)

- Deploy App 
  ```
  kubectl apply -f sparta-app-deploy.yml
  kubectl apply -f sparta-app-service.yml
  ```

- Verify:

  ```
  kubectl get all
  ```

  ![alt text](<Screenshot 2025-10-28 at 13.49.38.png>)

- Access site: 

  ```
  http://localhost:30001/
  ```
![alt text](<Screenshot 2025-10-28 at 13.49.27.png>)


### 3. Create HPA for the App

- This tells Kubernetes: f the average CPU usage across pods exceeds 80%, add more pods (up to 10).
If it’s lower, scale back down (but not below 2 pods)

  ```
  kubectl autoscale deployment sparta-node-deployment --min=2 --max=10 --cpu=80%

  ```
  ![alt text](<Screenshot 2025-10-28 at 13.56.07.png>)

- Check

  ```
  kubectl get hpa
  ```
  ![alt text](<Screenshot 2025-10-28 at 13.56.36.png>)

### 4. Observe current replica count

```
kubectl get deployments
```

![alt text](<Screenshot 2025-10-28 at 13.57.41.png>)

- In my case currently 3 is running

### 5. Load Test Using Apache Bench (ab)

- Apache Bench (ab) is a great lightweight tool for stress-testing HTTP servers.

- Install (if you don't have using):

  ```
  brew install apachebench
  ```

- Find your app’s NodePort:
  ```
  kubectl get service sparta-node-svc
  ```

  ![alt text](<Screenshot 2025-10-28 at 14.01.03.png>)

  - In my case the port is `30001`

- Run this from terminal 

  ```
  ab -n 50000 -c 100 http://localhost:30001/
  ```

  - `-n 10000`:  total 10,000 requests
  - `-c 100`: 100 concurrent requests

  This should spike CPU usage for a short time.


### 6. Watch Autoscaler in Action

```
kubectl get hpa -w
```

![alt text](<Screenshot 2025-10-28 at 14.29.21.png>)

![alt text](<Screenshot 2025-10-28 at 14.30.12.png>)

- CPU jumped to 186%
- HPA increased replicas to 4 pods then 5
- New pods span up after checking `kubectl get pods`


### 7: Verify Scaling Down

```
kubectl get hpa -w
```

- Once load subsides (no active requests), HPA will reduce pods back down automatically to the minimum (2 replicas) after a few minutes

![alt text](<Screenshot 2025-10-28 at 14.33.54.png>)

### 8. How HPA Works Internally

- HPA queries the metrics-server for average CPU across all pods.
- If `average CPU > target` → scales up.
- If `average CPU < target` → scales down.
- Rechecks every 15 seconds by default.


### BLOCKER: Kubernetes Metrics Server Not Working 

#### Overview
- When running kubectl top pods or checking the HPA, I got:

  ```
  TARGETS: cpu: <unknown>/80%
  ```
  ![alt text](<Screenshot 2025-10-28 at 14.39.00.png>)

- This meant the Metrics Server was installed but not reporting CPU/memory usage, so the Horizontal Pod Autoscaler (HPA) couldn’t work.


#### Why this happens?

  - There are 3 main causes of this issue (especially in local setups like Docker Desktop)

    1. Metrics Server is misconfigured
       - It can’t securely connect to the node’s kubelet (TLS/cert errors).

    2. Pods don’t have CPU requests defined
       - HPA can’t calculate % usage without resource requests.

    3. Metrics take time to sync
       - After fixing, it takes ~1–2 minutes before metrics show up.

#### Fix Steps (Working Solution) 

##### 1. Edit Metrics Server Deployment Config

 ```
 kubectl edit deployment metrics-server -n kube-system
 ```

 Under `spec.containers.args`, I added/fixed the following flags:

 ```
 spec:
   containers:
   - args:
     - --cert-dir=/tmp
     - --secure-port=4443
     - --kubelet-insecure-tls
     - --kubelet-preferred-address-types=InternalIP,Hostname,ExternalIP
     - --kubelet-use-node-status-port
     - --metric-resolution=15s
 ```

 - `--kubelet-insecure-tls`: bypasses local TLS validation errors (common on Docker Desktop).
 - `--kubelet-preferred-address-types`: ensures Metrics Server connects to the right node address.
 - `--secure-port=4443`: correct default port (not 10250 which it was before).


 Then I saved and restarted the deployment:
 ```
 kubectl rollout restart deployment metrics-server -n kube-system
 ```

##### 2. Confirm Metrics API Is Healthy

 ```
 kubectl get apiservices | grep metrics
 ```

 ![alt text](<Screenshot 2025-10-28 at 14.44.02.png>)


##### 3. Add CPU & Memory Requests to App Deployment

 Edited my NodeJS app deployment file (sparta-app-deploy.yml) to include as part of my container:

 ```
 resources:
   requests:
     cpu: 100m
     memory: 128Mi
   limits:
     cpu: 200m
     memory: 256Mi
 ```

 - Why?

   - Without resource requests, HPA doesn’t know what “100% CPU usage” means.

 Then apply:
 ```
 kubectl apply -f sparta-app-deploy.yml
 ```

##### 4. Wait & Verify Metrics Collection

 ```
 kubectl top pods
 ```
 ![alt text](<Screenshot 2025-10-28 at 14.46.13.png>)


##### 5. Verify HPA Shows Actual CPU Usage

 ```
 kubectl get hpa
 ```

 Before Fix:

 ![alt text](<Screenshot 2025-10-28 at 14.39.00.png>)


 After Fix: 

 ![alt text](<Screenshot 2025-10-28 at 14.47.10.png>)


 Now the autoscaler works and scales up pods under load.


## Task: Remove PVC and retain data in Persistent Volume


### 1. Run Sparta App + DB

```
kubectl apply -f .
```

### 2. Seed Database

- Get sparta app pod id
  ```
  kubectl get pods
  ```

- Seed Database
  ```
  kubectl exec -it sparta-node-deployment-c756bd688-bjkmt -- node seeds/seed.js
  ```

- Access Site:

  ```
  http://localhost:30001/posts
  ```

  ![alt text](<Screenshot 2025-10-29 at 12.26.26.png>)


### 3. Check current PV & PVC

```
kubectl get pv
kubectl get pvc
```

![alt text](<Screenshot 2025-10-29 at 12.27.55.png>)

- mongo-pv
  - `RECLAIM POLICY: Retain`
    - This ensures the data on disk will not be deleted if the PVC is removed
  - `STATUS: Available`
    - It’s ready to be bound to a PVC

- mongo-pvc
  - `RECLAIM POLICY: Delete`
    - This reflects the PVC’s lifecycle — it doesn’t affect the PV’s data persistence
  - `STATUS: Bound`
    - It’s successfully attached to the PV


### 4. Testing Retention by Deleting PVC


Delete PVC

```
kubectl delete pvc mongo-pvc
```

Check PV & PVC:
```
kubectl get pv
kubectl get pvc
```

![alt text](<Screenshot 2025-10-29 at 12.41.20.png>)

- BLOCKER: PVC (mongo-pvc) is Stuck in `Terminating`
  - Why? 
    - The PVC is waiting for finalizers (cleanup hooks) to complete before it can be fully deleted.
    - Often, a Pod is still using it, or Kubernetes is holding it for background cleanup.
    - Especially with hostPath volumes, the PVC can hang in Terminating even after the pod is gone

  - Solution
    1. Check if any Pod is still using it:

       ```
       kubectl get pods --all-namespaces -o wide | grep mongo-pvc
       ```

    2. Delete any pod still using the PVC
   
       ```
       kubectl delete pod <pod-name>
       ```

    - If still stuck in `terminating` then...

      1. Remove the PVC Finalizer manually (force delete)

         ```
         kubectl patch pvc mongo-pvc -p '{"metadata":{"finalizers":null}}'
         ```

      2. Check PVC again:

         ```
         kubectl get pvc
         ```
         ![alt text](<Screenshot 2025-10-29 at 12.46.45.png>)

         - PVC should now disappear


Confirm PV Status

```
kubectl get pv
```
![alt text](<Screenshot 2025-10-29 at 12.56.46.png>)

- The PVC is gone
- The PV is still there
- Data on disk is still intact


### 5. Recreate PVC and Reattach PV

```
kubectl apply -f mongo-pvc.yml
```

Now your PVC should bind to the same PV:

```
kubectl get pv,pvc
```

![alt text](<Screenshot 2025-10-29 at 12.59.34.png>)


### 6. Check `posts` page


![alt text](<Screenshot 2025-10-29 at 13.00.45.png>)

- BLOCKER: Posts page is empty

  - `/posts` page is empty even though PersistentVolume (PV) shows `Retain` and is `Available`


  - Why `/posts` page is empty

    1. New PVC Didn’t Bind to the Old PV

       - When we deleted the old mongo-pvc and recreated a new one, Kubernetes created a brand new PV binding rather than reusing the retained one.

       - This happens if the new PVC’s spec doesn’t exactly match the PV’s details.
         - Old PVC volume ID: `pvc-2ccc5313-3b54-42c6-9a04-f97f4d287f13`
         - New PVC volume ID: `pvc-b7c4a490-9204-4459-b443-5b00f2ada617`
        - The new PVC is bound to a new dynamic volume, not the old one with your data.

  - SOLUTION: Edit your PVC YAML so it explicitly claims the existing PV by name:

    ```
      storageClassName: ""          
      volumeName: mongo-pv
    ```
    - `volumeName: mongo-pv`: This ensures it reuses the old PV: `mongo-pv`
    - `storageClassName: ""`: Tells Kubernetes not to use dynamic provisioning (since you manually created the PV).

    - Re-apply YAML manifest

      ```
      kubectl apply -f mongo-pvc.yml
      ```

### 7. Re-do steps 

Apply Resources
```
kubectl apply -f .
```

Seed Database
```
kubectl exec -it sparta-node-deployment-c756bd688-q4grr -- node seeds/seed.js
```

Check `/posts` page

![alt text](<Screenshot 2025-10-29 at 13.34.52.png>)

Check Current PV,PVC

![alt text](<Screenshot 2025-10-29 at 13.33.57.png>)

- PVC now has a defined name: `mongo-pv` instead of a dynamically generated and assigned volume ID 


Delete PVC
```
kubectl delete pvc mongo-pvc
```

Remove PVC Finalizier
```
kubectl patch pvc mongo-pvc -p '{"metadata":{"finalizers":null}}'
```

Check PV,PVC again

![alt text](<Screenshot 2025-10-29 at 13.38.51.png>)

- This time status says released meaning:
  - The old PVC (default/mongo-pvc) was deleted
  - Kubernetes freed the PV, but hasn’t made it reusable yet
  - It still remembers the old PVC claim reference in metadata
    - which is why it stays “Released” instead of “Available”

- The PV still contains the data, but Kubernetes won’t let a new PVC bind to it until you clear that old claim reference.

Check Site:

![alt text](<Screenshot 2025-10-29 at 14.00.32.png>)

- `/posts` page still contains records even after PVC or Pods deletion
  - Deleting the PVC doesn’t remove data when PV has Retain policy.
  - MongoDB pod continues to use the volume because it’s still mounted
  - Data is accessible until the pod restarts or the volume is detached.

### 8. Make the PV Reusable Again

This command tells kubernetes to forget the old PVC that used this volume — it’s ready to be claimed again.

```
kubectl patch pv mongo-pv -p '{"spec":{"claimRef": null}}'
```
![alt text](<Screenshot 2025-10-29 at 13.47.00.png>)

- `RECLAIM POLICY: Retain` 
  - PV is now reusable and still retains your data.

### 9. Recreate the PVC to Bind the PV

```
kubectl apply -f mongo-pvc.yml
```

Check PV,PVC
  ```
  kubectl get pv,pvc
  ```
  ![alt text](<Screenshot 2025-10-29 at 13.49.24.png>)
  - PV is bounded to PVC again


## Task: Setup minikube on a cloud instance running Ubuntu 22.04 LTS


### Requirements 
  - Should use a NodePort service at NodePort 30001
  - Use image daraymonsta/nginx-257:dreamteam with container port 80 (or use your own image)
  - App container should have 5 replicas
  - Use Nginx web server installed on the same cloud instance and configure reverse proxy to expose the app:
  - App should be accessed from the outside on `<instance's public IP address>` (default HTTP port)

### 1. Launch a Cloud Instance


   - Instance Type Settings:
      - AWS EC2 instance (size: t3a.small)
      - Ubuntu 22.04 LTS
      - At least 2 vCPUs and 2 GB RAM

      ![alt text](<Screenshot 2025-10-30 at 11.26.17.png>)



   - Security Group Settings

     - Open inbound ports:
       - 22 (SSH)
       - 80 (HTTP)
       - 30000–32767 (Kubernetes NodePort range)


  ![alt text](<images/Screenshot 2025-10-30 at 12.06.27.png>)

### 2. SSH into the instance:

```
ssh -i <your-key.pem> ubuntu@<instance-public-ip>
```

```
ssh -i "tech511-dennis-aws.pem" ubuntu@ec2-3-254-147-240.eu-west-1.compute.amazonaws.com
```

### 3. Install Prerequisites - Update and install base tools

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget apt-transport-https ca-certificates conntrack
```

### 4. Install Docker 

1. Set up Docker's apt repository.

   ```
   # Add Docker's official GPG key:
   sudo apt-get update
   sudo apt-get install ca-certificates curl
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc

   # Add the repository to Apt sources:
   echo \
     "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
     $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
     sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt-get update
   ```


2. Install the Docker packages.

   ```
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

4. Add permissions

   ```
   sudo usermod -aG docker $USER && newgrp docker
   ```


5. Verify installation: 

   ```
   sudo systemctl status docker
   ```

   ![alt text](<Screenshot 2025-10-30 at 14.32.43.png>)


### 5. Install kubectl

- Run commands line by line

  ```
  curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
  sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
  ```

- Verify installation: 
  ```
  kubectl version --client
  ```

  ![alt text](<Screenshot 2025-10-30 at 11.46.29.png>)

### 6. Install Minikube

Minikube uses Docker as a driver (the container runtime):


- Run commands line by line
  ```
  curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
  sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
  ```
  - `curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64`: Downloads the latest stable Minikube binary for Linux (-L follows redirects, -O saves the file with its original name).

  - `sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64`: Installs the Minikube binary into /usr/local/bin, making it accessible system-wide with the command minikube.

- Verify installation: 

  ```
  minikube version
  ```
  ![alt text](<Screenshot 2025-10-30 at 11.47.15.png>)


### 7. Start Minikube (using Docker driver)

```
minikube start --driver=docker
```
![alt text](<Screenshot 2025-10-30 at 11.50.34.png>)


- Check Kubernetes is running:
  ```
  kubectl get nodes
  ```
  ![alt text](<Screenshot 2025-10-30 at 11.50.56.png>)



### 8. Enable Minikube Addons

```
minikube addons enable dashboard
minikube addons enable metrics-server
```
![alt text](<Screenshot 2025-10-30 at 11.53.33.png>)


## Task 2: Deploy First App (Nginx on Minikube)

- Aim: Deploy three apps on minikube that will all run at the same time and be exposed to the outside world at different endpoints


### First App Deployment 

#### 1. Create Deployment YAML

- Create folder & file:
```
mkdir k8-first-deployment && cd k8-first-deployment
```

```
nano dreamteam-nginx.yaml
```

- Paste code: 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dreamteam-nginx-deployment
spec:
  replicas: 5
  selector:
    matchLabels:
      app: dreamteam-nginx
  template:
    metadata:
      labels:
        app: dreamteam-nginx
    spec:
      containers:
      - name: dreamteam-nginx
        image: daraymonsta/nginx-257:dreamteam
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: dreamteam-nginx-service
spec:
  type: NodePort
  selector:
    app: dreamteam-nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30001
```

- Apply it:

```
kubectl apply -f dreamteam-nginx.yaml
```

- Verify:

```
kubectl get deployments,pods,svc
```

![alt text](<Screenshot 2025-10-30 at 14.54.31.png>)


#### 2. Test Locally (Inside the VM)

```
curl http://localhost:30001
```

- BLOCKER: Failed to connect to localhost port 30001 after 0 ms: Connection refused

  ![alt text](<Screenshot 2025-10-30 at 12.27.06.png>)

  - Why?
    - Minikube is using a Docker network, not the host’s loopback interface (localhost).
    - When Minikube runs with the Docker driver, your cluster lives inside a private Docker network.
      - localhost (on your EC2 host) → your Ubuntu machine
      - Minikube’s localhost → inside the container network
    - So NodePort (30001) isn’t open directly on your EC2 host — it only exists inside Minikube’s internal IP (e.g. 192.168.49.2).


  - Solution:

    - Use Minikube’s IP instead of `localhost` 

      ```
      minikube ip
      ```

      ```
      curl http://$(minikube ip):30001
      ```
    ![alt text](<Screenshot 2025-10-30 at 12.32.41.png>)


#### 4. Configure Reverse Proxy (Expose Publicly)

- Install nginx:
  ```
  sudo apt install -y nginx
  ```

- Configure the proxy:

  - Edit the default site:
    ```
    sudo nano /etc/nginx/sites-available/default
    ```

    - Replace `try_files` line:
      ```
      try_files $uri $uri/ =404;
      ```
      ![alt text](<Screenshot 2025-10-30 at 12.13.04.png>)
    - With this `proxy_pass` line:

      ```
      proxy_pass http://192.168.49.2:30001;
      ```     
      ![alt text](<Screenshot 2025-10-30 at 12.35.44.png>)

      - `192.168.49.2` is Minikube's ip

- Save and restart:

```
sudo nginx -t
sudo systemctl restart nginx
```


#### 5. Test from Browser

```
http://<instance-public-ip>
```
![alt text](<Screenshot 2025-10-30 at 15.14.12.png>)

```
52.213.204.81
```

![alt text](<Screenshot 2025-10-30 at 15.14.27.png>)


### Second App Deployment 

#### 1. Create Deployment YAML

- Create folder & file:
```
mkdir k8-second-deployment && cd k8-second-deployment
```

```
nano techauto-nginx.yaml
```

- Paste code: 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-lb-deployment
  labels:
    app: nginx-lb
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-lb
  template:
    metadata:
      labels:
        app: nginx-lb
    spec:
      containers:
      - name: nginx-lb
        image: daraymonsta/tech201-nginx-auto:v1
        ports:
        - containerPort: 80
```

- Apply it:

```
kubectl apply -f nginx-lb-deploy.yml
```

- Verify (should see 2 more pods running):

```
kubectl get pods,svc
```
![alt text](<Screenshot 2025-10-30 at 15.20.30.png>)

#### 3. Enable LoadBalancer with minikube tunnel

- Minikube emulates a real LoadBalancer using a tunnel.

- Run minikube in a new terminal window as it engages the terminal (keep running)

  ```
  minikube tunnel
  ```
  ![alt text](<Screenshot 2025-10-30 at 13.07.13.png>)


- Re-check service: 

```
kubectl get svc
```
![alt text](<Screenshot 2025-10-30 at 15.21.14.png>)

- Now an EXTERNAL-IP assigned to the loadbalancer service 
  - `10.97.197.13`

#### 3. Test Connectivity (locally)

```
curl http://192.168.49.2:30001;
```

![alt text](<Screenshot 2025-10-30 at 15.22.56.png>)

#### 4. Update Reverse Proxy (for external access)

- Create an additional server + location block for this app

  ```
  server {
      listen 9000;

      # Entire site served from NodePort 30002
      location / {
          proxy_pass http://192.168.49.2:30002;
      }
  }
  ```

![alt text](<Screenshot 2025-10-30 at 15.23.22.png>)

- Save and restart:

```
sudo nginx -t
sudo systemctl restart nginx
```


#### 5. Test from Browser

```
http://<instance-public-ip>:9000
```
![alt text](<Screenshot 2025-10-30 at 15.14.12.png>)

```
http://52.213.204.81:9000
```
![alt text](<Screenshot 2025-10-30 at 15.25.27.png>)


### Third App Deployment 

#### 1. Create Deployment YAML


```
kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0
kubectl expose deployment hello-minikube --type=LoadBalancer --port=8080
```

#### 2. Check node port


![alt text](<Screenshot 2025-10-30 at 16.17.51.png>)

- Port is `32243`


#### 3. Check hello-minikube pod

```
kubectl get pods -l app=hello-minikube -o wide
```
![alt text](<Screenshot 2025-10-30 at 16.24.53.png>)


#### 4. Run Tunnel

```
minikube tunnel
```

- Re-check service

  ![alt text](<Screenshot 2025-10-30 at 16.20.56.png>)


  - `hello-minikube` now has an external ip


#### 5. Update Reverse Proxy (for external access for this app)

```
sudo nano /etc/nginx/sites-available/default
```

- Create an location block within the first server block that is listening to port 80
  ```
  server {
      listen 80;
      location /hello {
          proxy_pass http://192.168.49.2:32243;
      }
  }
  ```


![alt text](<Screenshot 2025-10-30 at 16.22.05.png>)


- Save and restart:

  ```
  sudo nginx -t
  sudo systemctl restart nginx
  ```

#### 6. Test from Browser

```
http://<instance-public-ip>/hello
```

```
http://52.213.204.81/hello
```

![alt text](<Screenshot 2025-10-30 at 16.22.54.png>)



### All Services Running at the same time

```
kubectl get all
```

![alt text](<Screenshot 2025-10-30 at 16.27.07.png>)

- App 1 
  ![alt text](<Screenshot 2025-10-30 at 16.27.31.png>)

- App 2
  ![alt text](<Screenshot 2025-10-30 at 16.27.53.png>)

- App 3 
  ![alt text](<Screenshot 2025-10-30 at 16.28.05.png>)


### Why and How to Use minikube tunnel 

- What It Does

  - `minikube tunnel` is used to simulate a cloud LoadBalancer within your local or single-node Minikube cluster.
  - In a real cloud Kubernetes environment (like EKS, AKS, or GKE), LoadBalancer services automatically get a public IP from the cloud provider.
  - However, in Minikube (running locally or on an EC2 VM), there’s no external load balancer available.

  - `minikube tunnel`
    - Creates a network route between the Minikube VM’s internal network (e.g. 192.168.49.0/24) and your host (the EC2 instance).
    - Assigns an external IP to LoadBalancer-type services.
    - Enables external traffic (from the EC2 host and Nginx reverse proxy) to reach the LoadBalancer service ports inside Minikube.
    - Without it:
      - Any LoadBalancer service in Minikube will show:
        ```
        EXTERNAL-IP: <pending>
        ```
      - You'll get connection errors (e.g., “connection refused” or Nginx 502).
    - With it:
      - Those services gain a real, routable IP, such as:
        ```
        EXTERNAL-IP: 10.107.54.95
        ```
- How it works
  1. Open a new terminal on your EC2 instance.
  2. Run:
     ```
     minikube tunnel
     ```
     ![alt text](<Screenshot 2025-10-30 at 16.42.25.png>)
  3. Keep it running in the background while you use your apps.
  4. This must remain active for any service of type LoadBalancer (e.g., `techauto-nginx-service`, `hello-minikube`) to stay reachable.

### Cleanup and Removing Deployments

- Remove Individual Apps
  ```
  kubectl delete -f dreamteam-nginx.yaml
  kubectl delete -f techauto-nginx.yaml
  kubectl delete deployment hello-minikube
  kubectl delete svc hello-minikube
  ```

- Remove Everything (To delete all resources (pods, services, deployments) in your cluster)

  ```
  kubectl delete all --all
  ```
  ![alt text](<Screenshot 2025-10-30 at 16.48.21.png>)

- Stop the Minikube Cluster

  ```
  minikube stop
  ```
  - This removes all pods, images, and configurations inside Minikube.

- Delete the Minikube Cluster (if you want a full reset)

  ```
  minikube delete
  ```
  - This removes all pods, images, and configurations inside Minikube.


### Getting Kubernetes Working Again After Reboot

#### 1. Start Docker

   ```
   sudo systemctl start docker
   ```
#### 2. Start minikube
   ```
   minikube start --driver=docker
   ```
   - This recreates the control plane and restores your previous Kubernetes resources

#### 3. Apply YAML manfifest files (deployments / services)

   ```
   kubectl apply -f <file_name>
   ```

#### 4. Restart the Minikube Tunnel
   ```
   minikube tunnel
   ```

#### 5. Verify Cluster and Services

   ```
   kubectl get svc
   kubectl get pods -o wide
   ```
   - You should see all services with valid ClusterIPs and EXTERNAL-IPs (via the tunnel).



## Task: Use Kubernetes to deploy the Sparta test app in the cloud


- Deploy containerised 2-tier deployment (app and database) on a single VM using Minikube
- Database should use a PV of 100 MB
- Use HPA to scale the app, min 2, max 10 replicas - load test to check it works
- Use NodePort service and Nginx reverse proxy to expose the app service to port 80 of the instance's public IP
- Make sure that `minikube start` happens automatically on re-start of the instance

### 1. Environment Setup 

https://file+.vscode-resource.vscode-cdn.net/Users/dennis/Desktop/github/tech511-kubernetes/README.md#task-setup-minikube-on-a-cloud-instance-running-ubuntu-2204-lts

- Start `minikube`

  ```
  minikube start --driver=docker --disk-size=20g
  ```


### 2. Create Kubernetes DB YAML file Manifest

- sparta-db-deployment-service.yml

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongo-pv
spec:
  capacity:
    storage: 100Mi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/mongo"

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongo-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sparta-mongo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sparta-mongo
  template:
    metadata:
      labels:
        app: sparta-mongo
    spec:
      containers:
      - name: sparta-mongo
        image: mongo:7
        ports:
        - containerPort: 27017
        volumeMounts:
        - name: mongo-storage
          mountPath: /data/db
        env:
        - name: MONGO_INITDB_DATABASE
          value: spartadb
      volumes:
      - name: mongo-storage
        persistentVolumeClaim:
          claimName: mongo-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: sparta-mongo
spec:
  selector:
    app: sparta-mongo
  ports:
  - port: 27017
    targetPort: 27017
```

### 3. Create Kubernetes App Deployment + Service YAML file Manifest


- sparta-app-deployment-service.yml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sparta-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sparta-app
  template:
    metadata:
      labels:
        app: sparta-app
    spec:
      containers:
      - name: sparta-app
        image: dennisab2/sparta-node-app:v1
        ports:
        - containerPort: 3000
        env:
        - name: DB_HOST
          value: mongodb://sparta-mongo:27017/spartadb
        - name: DB_PORT
          value: "27017"
        - name: DB_NAME
          value: spartadb
        resources:
          requests:
            cpu: 100m
            memory: 200Mi
          limits:
            cpu: 500m
            memory: 500Mi

---
apiVersion: v1
kind: Service
metadata:
  name: sparta-app-service
spec:
  type: NodePort
  selector:
    app: sparta-app
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30080
```
### 4. Apply `sparta-db-deployment-service.yml` & `sparta-app-deployment-service.yml` YAML manifest files

```
kubectl apply -f .
```
![alt text](<Screenshot 2025-10-31 at 13.42.00.png>)


### 5. Enable Metrics Server

```
minikube addons enable metrics-server
```

![alt text](<Screenshot 2025-10-31 at 13.39.19.png>)


### 6. Enable HPA

```
kubectl autoscale deployment sparta-app --cpu=50% --min=2 --max=10
```

### 7. Nginx Reverse Proxy (Port 80)

- Install nginx
  ```
  sudo apt install -y nginx
  ```

- Edit `/etc/nginx/sites-available/default`

  ```
  sudo nano /etc/nginx/sites-available/default
  ```

  ```
  server {
      listen 80;

      location / {
          proxy_pass http://$(minikube ip):30080;
      }
  }
  ```

- Restart Nginx:

  ```
  sudo systemctl restart nginx
  ```


### 8. Access App 

```
http://34.245.22.152/
```

![alt text](<Screenshot 2025-10-31 at 15.29.04.png>)

- Check `posts`

![alt text](<Screenshot 2025-10-31 at 15.29.34.png>)

- Seed Database 

  - Get Pod ID
    ```
    kubectl get pods
    ```

  - Enter pod ID into seed command 
    ```
    kubectl exec -it <pod-id> -- node seeds/seed.js
    ```

    ```
    kubectl exec -it sparta-app-db774948b-dh7kc -- node seeds/seed.js
    ```
    ![alt text](<Screenshot 2025-10-31 at 15.30.59.png>)

  ![alt text](<Screenshot 2025-10-31 at 15.32.30.png>)


### 9. Auto-start Minikube on Reboot

- Create a systemd service:

  ```
  sudo nano /etc/systemd/system/minikube.service
  ```

  ```
  [Unit]
  Description=Start Minikube automatically on boot
  After=network.target docker.service
  Requires=docker.service

  [Service]
  User=ubuntu
  ExecStart=/usr/local/bin/minikube start --driver=docker --disk-size=20g --memory=1800mb
  ExecStop=/usr/local/bin/minikube stop
  Restart=always
  RestartSec=30

  [Install]
  WantedBy=multi-user.target
  ```

- Then activate it:

  ```
  sudo systemctl daemon-reload
  sudo systemctl enable minikube
  sudo systemctl start minikube
  ```

- Test it auto-start works

  ```
  sudo reboot
  ```

- Then when your instance comes back up, check:
  ```
  minikube status
  ```

  - Should see: Auto-start succesful

    ```
    minikube
    type: Control Plane
    host: Running
    kubelet: Running
    apiserver: Running
    kubeconfig: Configure
    ```
    ![alt text](<Screenshot 2025-10-31 at 15.57.34.png>)


### 10. Verification

- kubectl get pods → Check all app and DB pods are running
- kubectl get hpa → Ensure autoscaler is active
- Access app at http://<public-ip>
- Load test to confirm scaling


### BLOCKER: App failed to start due to insufficient disk space

- Why ?




  ![App faoled to start due to no space - 1](<Screenshot 2025-10-31 at 14.19.02.png>)

  ![App faoled to start due to no space - 1](<Screenshot 2025-10-31 at 14.19.57.png>)


- Solution: 

  - AWS console increased to 20gb
    ![alt text](<Screenshot 2025-10-31 at 14.37.02.png>)

  1. Check size on instance (originally 8gb)

     ```
     df -h
     ```
  2. Expand the root partition

     ```
     sudo growpart /dev/nvme0n1 1
     ```
  3. Resize the filesystem

     ```
     sudo resize2fs /dev/nvme0n1p1
     ```
  4. Verify the result (ec2 instance disk space now 20gb instead of 8gb)

     ```
     df -h
     ```

     ![alt text](<Screenshot 2025-10-31 at 14.42.36.png>)

  5. Start minkube with 20gb

     ```
     minikube start --driver=docker --disk-size=20g
     ```