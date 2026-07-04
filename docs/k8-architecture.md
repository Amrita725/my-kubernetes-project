# What is Kubernetes

K8s is an open source container orchestration platform that lets you automate the deployment, sacling, management and operations of containerized application.
Docker lets you create containers but when you run dozens of containers there are challemges like
- Single host
- Auto Healing
- Auto Scaling
- Enterprise-level support  
K8s resolves these challenges faced by docker containers.


---

# Kubernetes Architecture

<img width="1100" height="619" alt="image" src="https://github.com/user-attachments/assets/00286d68-0126-4d6f-a0c6-4b009c633016" />


- Control Plane
- Worker Node
- Other Components

---

## Control Plane (Master Node Components)
This is the brain of the cluster. It makes all the cluster-wide decisions : scheduling, monitoring, health checks and orchestration.


### API Server

This is the "front desk" of Kubernetes. Whenever you want to interact with your cluster, your request goes through the API Server. It validates and processes these requests to the backend components.
- Accepts and validates all requests
- Authenticate and Authorize
- Store desired state in etcd
- All the other k8s components talks to cluster only through API Server

### etcd

Think of this as the "database" of Kubernetes. It stores all the information about your cluster—what nodes are part of the cluster, what pods are running, what their statuses are, and more.
If API Server dies but etcd is safe, we can restart API Server, re-read everything from etcd and the cluster will continue as it was. But id etcd is gone, your cluster is finished. You lose everything.

### Scheduler

The "event planner" for your containers. When you ask for a container to be run, the Scheduler decides which machine (Node) in your cluster should run it. It considers resource availability and other constraints while making this decision.
Scheduler does not created pods-- It only assign them to nodes. 
whenever a pod is craeted:
  - Pod is created without a node assigned
  - Scheduler checks all available nodes
  - Scheduler picks the best possible node
  - Scheduler update the pod with nameNode=selectedNode
  - kubectl on that node starts the container.

### Controller Manager

Imagine a bunch of small robots that continuously monitor the cluster to make sure everything is running smoothly. If something goes wrong (e.g., a Pod crashes), they work to fix it, ensuring the cluster state matches your desired state.
It watches the cluster and continuously reconcile actual state with desired state providing k8s its auto-healing and automation capabilities.

### Cloud Controller Manager

This is a specialized component that allows Kubernetes to interact with the underlying cloud provider, like AWS or Azure. It helps in tasks like setting up load balancers and persistent storage.

---

## Worker Node Components

### kubelet

This is the "manager" for each worker node. It ensures all containers on the node are healthy and running as they should be.
- kubelet regularly updates API server with node health, pod status, resource usage
- kublet instructs the container runtime to pull images, start/stop/restart containers

### kube-proxy

Think of this as the "traffic cop" for network communication either between Pods or from external clients to Pods. It helps in routing the network traffic appropriately.

### Container Runtime

This is the software used to run containers. Docker is commonly used, but other runtimes like containerd can also be used.
What does Container Runtime do? 
- Pulls container image
- Creates and starts container
- start/stop/restart containers
- Provide container logs and stats
- Handle container isolation

---

## Other Components

### Pod

The smallest unit in Kubernetes, a Pod is a group of one or more containers. Think of it like an apartment in an apartment building.

### Service

This is like a phone directory for Pods. Since Pods can come and go, a Service provides a stable "address" so that other parts of your application can find them.

### Volume

This is like an external hard-drive that can be attached to a Pod to store data.

### Namespace

A way to divide cluster resources among multiple users or teams. Think of it as having different folders on a shared computer, where each team can only see their own folder.

### Ingress

Think of this as the "front door" for external access to your applications, controlling how HTTP and HTTPS traffic should be routed to your services.

---

And there you have it! That's a simplified breakdown of Kubernetes architecture components.

