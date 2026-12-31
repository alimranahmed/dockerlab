### Kubectl
- to send instruction to the cluster
- eg. create new deployment, delete/chagne deployment etc.
- the instruction follows: cluster -> master node -> worker node
- Cluster is the infrastructure, Kubetcl is my communication device to talk with that infrastructure.
- Cluster is what happens in the claude server, and Kubectl is what we have in our local machine.

### Local setup
1. Minikube(for dummy cluster)
  - Convers important requirement to simulate real world Kubernetics environment  
  - This dummy cluster contains single node to keep things simplified for local
  - worker and master node in single virtual machine in Minikube
  - To install: `brew install minikube`
2. Kubectl(to manage cluster and servers)
  - To install: `brew install kubectl`
  - After installing this(`kubectl version --client`) should return client version

### Commands:
1. To see minikube status: `minikube status`
2. To start minikube if stopped: `minikube start --driver=docker` 
3. To start minikube web dashboard: `minikube dashboard`

### Objects
- Kubernetics works with objects
- Objects such as: Pods, Deployments, Services, Volume
- Objects can be created imperatively or declaratively

#### Deployment Object
- Pods objects are created by deployment objects
- Create a new deployment using kubectl(imperative way): kubctl create deployment {deployment-name} --image={image-to-usage-for-the-container}
- Kubetcl takes the images from kubernetes registry and creates pods for us.
- The image in local machine is not pushed to the registry, so it will not be available in the cluster.
- So, to make it available to docker cluster, we have to push it to a registry like docker hub.
- To get deployment `kubectl get deployments`
- to delete deployment: `kubectl delete deployment {deployment-name}`
- To get what's inside: `kubectl get pods`

#### Service Object
- Service is a way to expose the pods to the outside world.
- Service groups pods together and provides a single IP address to access them.
- To create a service: `kubectl expose deployment {deployment-name} --type={ClusterIp(default)/NodePort/LoadBalancer(recommended)} --port={port of container/pod}`
- To get service: `kubectl get services`
- To get access to the service: `minikube service {service-name}`
- To delete service: `kubectl delete service {service-name}`

#### Useful deployment commands
- To manually scale the deployment: `kubectl scale deployment {deployment-name} --replicas={number of pods}`
- To update the deployment image: `kubectl set image deployment {deployment-name} {current-container-name}={image-name}`
- To get the rollout status of a deployment `kubectl rollout status deployment/{deployment-name}`
- To undo the latest deployment to previous one `kubectl rollout unodo deployment/{deployment-name}`
- To get deployment history `kubectl rollout history deployment/{deployment-name}`
- To see details of a particular deployment revision `kubectl  rollout history deployment/{deployment-name} --revision={revision-number}`
- To go back to a specified revision `kubectl rollout undo deployment/first-app --to-revision={revision-number}`





