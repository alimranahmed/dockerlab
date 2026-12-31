# Kubernetes(k8s)

### Why?
1. Auto-scaling
2. Loading balancing
3. Crash recovery

It's like docker compose for multiple machines.

### Pod
1. Smallest possible unit
2. Can contain one or multiple containers
3. Runs on a worker node

### Worker node
1. Runs the container
2. Your machine (e.g., your local machine or an AWS ec2) can be considered as a worker nodes
3. On that machine you can run your pods
4. You can have more than one pod running on a worker node
5. Managed by the master node
6. Kubernetes needs Proxy/config
7. You will typically need at least one worker node.

### Master Node
1. Control plane
2. Manages worker nodes
3. Control all your deployments (all worker nodes)

### Kubelet
- A communication device between master node and worker nodes

### Kube-proxy
- A proxy service to manage the incoming and outgoing traffic of everything inside kubernetes

### Cluster
1. Together: Master node, worker nodes, pod, proxy/config creates a cluster