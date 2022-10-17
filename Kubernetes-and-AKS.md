1. Concepts
    1. AKS vs AKS Engine
        1. AKS is managed instance from Azure whereas Kubernetes master is a PaaS offering and fully managed by the Azure.
        2. AKS Engine is an unmanaged instance where you must manage the Kubernetes Master. AKS Engine is open source now but it doesn't have much support except for raising issues in GitHub communities.
    2. Cluster, Kubernetes Master, Node, and Pods
        1. Cluster: Set of Nodes.
        2. Kubernetes Master/master Node: Main node or driver node which contains Kubctl APIs, Scheduler, controller Manager etc.
    3. Containers e.g. Docker
    4. ACR
        1. ACR has different plans Basic, Standard and Premium. For better performance and Geo-replication select the Premium plan.
    5. Services
        1. Service is an object in Kubernetes used for different purposes.
           1. Cluster IP is private and used for internal communication within a cluster.
           2. Node Port: Port for a node will be used by an application in Pods for external access.
           3. Load balancer: Used for load balancing and accessing Applications with external IP. it will expose application through standard load balancer. This load balancer will redirect traffic to the specific port but you can't expose each port per application, you still need ingress controller like Nginx.
           4. External Service
    8. Ingress rules: Redirect the request to an appropriate application hosted in Pod. This rule is used by Ingress-controller e.g Path base routing.
    9. Virtual node: Created whenever necessary. This is created in ACI to autoscale whenever necessary.
    10. Ingress Controller: it is a Level 7 load balancer that manages external access to the services in a cluster, typically HTTP. Ingress may provide load balancing, SSL termination, and name-based virtual hosting. Common Ingress controllers are
         1. Application Gateway : When you use this you don't need standard load balancer.
         2. Nginx
         3. Traeffik
    11. Liveness and Readiness Probe: Liveness is going to check Pod/container health status and it is not healthy and restart the Probe. Readiness is going to serve the request when the condition is met.
    1. Node: Virtual Machine can run multiple PODs.
    2. POD: Can host containers.
    3. Master node: Creates automatically who is a driver for other nodes.
    4. Cluster: Set of nodes.
    5. Replica set: Used to to create replicas of Pod in multiple nodes,
    6. Kubernetes service: a set of resources used to communicate to Pods.
    7. Store(etctd): DB in the master node is used to store state of nodes, pods etc.
    8. Controller Manager: Available in the master node. Manage all requests coming to master node and send back to Node.
    9. Scheduler: Available in the master node to schedule nodes or assign IPs to Pod when new application is deployed.
    10. API server: Exposes API to communicate to the Master node.
    11. kubectl: command line tool to call APIs and send instructions to Master nodes using YAML\JSON.
    13. kubelet: Agent install on node to manage request coming in node.
    14. container runtime: Available in node to manage containers.
    15. kube-proxy: Available in node, Proxy to communicate pods in node.
    16. Terraform: Used for cluster deployment. It has a remote state where it manages to cluster state and compare with new changes before performing it. It maintains this state with additional storage and validation before giving instructions to the Kubernetes master. it is good for concurrent developers performing operations and validating it with state developers who had and modified by others.
    17. Helm: Package management system. It used to deploy applications using the helm chart.
    18. Waeve Scope: The application can be deployed into Kubernetes for better monitoring. it gives an overview of application and node communication or application and pods communication or pods to pod communication in real-time 
2. Benefits
    1.  Have an image of any environment and restore it to any new environment. e.g Developer onboarding.
    2.  Run multiple versions in the same node. Solves version conflict issues.
    3.  Environment consistency. Dev same as Prod.
    4.  Zero downtime deployment
    5.  Reliability and availability
    6.  Emulate the dev environment the same as a prod
    7.  Create end to end testing environment
    8.  Auto scaling and option to test it locally
    9.  Performance testing locally
    10. Support A/B Testing
    11. Easy monitoring and troubleshooting
3. Running Kubernetes locally options
   1.  Minikube
   2.  Docker Desktop(  easy and Recommended)
   3.  Kind (Scale-out option)
   4.  kubeadm (complex setup)
4. Pod
   1. Building block for hosting container.
   2. Each pod has a unique IP address with port 80 to communicate with other pods.
   3. Ideally pod can have only one container however if there are requirements to have multiple containers in a single pod due to having dependency of application that requires the same schedule, we can still host multiples container, however, need different ports (not 80)
    4. Liveness and readiness probes: Used to check the health of Pods. Containers get restarted if the probe shows failure in Liveness. Readiness redirect request to the Pod if a certain condition is met. We configure this in a yaml file with ping URL.
    5. Ingress controller: A set of rules, SSL termination or routing or port is managed my the ingress controller. nginx is commonly used here. It will configure in yml with ingress kind.

5. Deployments and Replica sets
   1. Replica sets
       1. Used by deployments to create Pods.
       2. It creates multiple pods based on requests for scaling.
       3. It also takes care of fault tolerance if any pod goes down.
       4. Zero downtime
   2. Deployment
       1. Wrapper to Replica sets
       2. Manages rollback functionality
       3. Creates label.
       4. kubectl support creates a pod directly with pod command, replica set command and Deployment command. Recommended option is use deployment commands as it also supports a number of replicas, CPUs, memory specification, create labels and Selectors.
       5. Deployment Options
           1. Rolling updates: zero downtime, create new pod for new updates and start deleting old pods and creates new.
           2. Blue-green deployment: Having multiple environment and deciding which environment need to keep live(a/b testing)
           3. Canary deployments: Used for a small amount of traffic
           4. Rollback deployments: Roll back to the previous version.
6. Services
      1. Single point of entry for all pods. New IP will get creates for every new pod so service takes cares of redirecting request in PODS.
      2. Types
               1.  ClientIPAddress (default)
               2.  NodePort: Open Node Ip with Port
               3.  Load balancer: Open the Node port for Pod and used for nodes load balancing
               4.  ExternalName: Custom dns name for service ip.
7. Storage
   1. Options
       1. Empty directory: used for storing transit data. Lifetime is with Pod's lifetime
       2. Hostpath: Used node's storage.
       3. Network file system: Store in the network in some other storage
       4. Config map/ secrets:  Storing secrets
       6. Cloud Storage: Azure Disk or Azure File as a persistent volume with the help of Persistent Volume claims.
              1. StorageClass is a template can be used to link db dynamically.
8. ConfigMaps and Secrets
     1. Config map is key value pair and can be accessed as environment variables or read config file directly
     2. Secrets are used for sensitive data. best practices
                1. Enable encryption.
                2. Use SSL\TLS for communication
                3. Pods can access secrets, only the admin needs to access for pod deployment
                4. best practice to create secrets is yaml as it is not encrypte?                
9. Deployment Prerequisites 
    1. Azure AD Permission for Service Principal or System Identity for AKS Deployment. AKS will be used these to provision infrastructure resources. 
    2. Register provider in subscription: Microsoft. container service and Microsoft.ContainerInstance if your subscription doesn't have resource provider.
    3. Azure CLI: Need to install Azure CLI and Az modules to interact with module.
    4. kubectl: It will be automatically installed when docker for desktop is installed and Kubernetes is enabled.
    5. SSH Key pair. SSH: Basically created for admin to execute the task in server from remote command. It is passed while create cluster. More details about the difference between SSH and HTTPS are here: https://www.rapidsslonline.com/ssl/difference-between-ssh-and-ssl/#:~:text=SSH%2C%20or%20Secure%20Shell%2C%20is,part%20of%20a%20network%20remotely.
10. Networking
     1. Consideration
          1. Do we need an isolated cluster 
          2. Azure Services are required to interact with the cluster.
          3. Kubenets is good when you are going to 100 of nodes and you don't need to manage IP addresses for Pods.
          4. ACI networking is good when you need interaction with other vNets, Integration on Prem, Virtual Nodes and more control of iPs of Pods. Importantly you need to plan IP capacities very well.
     2. Options
          1. Kubenets (default): Below steps are created automatically during provisioning.
              1. One VNet with Multiple subnets.
              2. Each subnet contains one node.
              3. Traffic between subnets is managed through NSG and User defined routes.
              4. Pods in the node are isolated and not exposed outside of the network.
              5. Routing is managed by AKS Master and it uses Kubenet networking technology. Flow: Kubnets->NAT->Pods
              6. This is also called basic networking as it is completely managed by AKS Master.
          2. Container Networking Interface: (Advanced level)
               1. one Vnet with Multiple subnets
               2. Each subnet contains one node
               3. Traffic Between each subnet are managed through NSF and User defined routes.
               4. PODs are not isolated as it uses Bridge and CNI for connections. FLow: ACI->Pods.
               5. Need to manage to POD network.
               6. Good for complex requirements.
               7. Support of Virtual node
               8. Planning consideration
                     1. Always allow outbound traffic.
                     2. Only one AKS cluster per subnet.
                     3. IP address is reserved for the node.
                     4. Upto 250 pods. Default is 30
               9. Routing is managed using ACI networking technology and it gives benefits of accessing external services using a private network. it can also support VNet peering as you have control of the Virtual network over here.       
          3. Choose your network
               1. Do you need PODs IPs from Subnet and exposed outside for integration with other services? E.g. each pod will get the IPs from subnet and you have the option directly communicate from outside. In basic networking you can't it directly but AKS Kubernates Master manages it for you.
               2. Simple requirement with isolated PODs: using defaults.
               
11. Service Principal consideration
      1. Dedicated service principal per cluster or Used Managed Identity.
12. Storage requirements.
13. Deployment (Default network)
     1. Script under https://github.com/jamesbannan/pluralsight/tree/master/azure-devops-kubernetes-infrastructure/module-deploy/scripts used to deploy AKS cluster.it also uses ARM template under https://github.com/jamesbannan/pluralsight/tree/master/azure-devops-kubernetes-infrastructure/module-deploy/arm/logAnalytics for long analytics. It also creates another resource group networkings and VMs. It includes:

            1. Check Microsoft.container service is registered or not.
            2. Creates resource group
            3. Creates log analytics workspace
            4. Provision Service principal account
            5. Create a cluster with a single node
            6. Get AKS credentials and configure the kubectl tool to connect to the cluster.                    
     
      
   2. Verify Cluster

            1.  Use kubectl command to check nodes 
            2.  use kubectl command to open dashboard to proxy and verify dashboard.     
   3. Scale up and down using kubectl command.
14. Deployment (CNI)
    1. It is done using terraform here. https://github.com/jamesbannan/pluralsight/tree/master/azure-devops-kubernetes-infrastructure/module-terraform.
           Using ARM template: https://github.com/Azure/azure-quickstart-templates/tree/master/101-aks-advanced-networking/
          1. Create a resource group
          2. Create log analytics
          3. Provision service principal account
          4. Create Azure vnet 
          5. Create a cluster
15. Create a docker image
	2. Create ACR and upload an image using CLI
	3. Create AKS
		a. Create AKS cluster 
			i. Support RBAC
		b. Install AKS CLI
		c. Connect AKS cluster using CLI
		d. Create Kubernatrs manifest file and update file with the image name and ACR Details
		e. Run command in AKS CLI to create Kubenative objects and deploy it
	4. Autoscale or manual scale
		a. AKS CLI for increasing pod or node
	5. Deployment 
Upgrade Kubernetes cluster 
16. Prerequisites for setting up Local Dev environment
    1. Docker Desktop
    2. Azure CLI or (Terraform and helm)
    3. Docker SDk
17. Prerequisites for Setting up dev environment in Azure. (Recommended)
      1. Bridge to Kubernetes for setting up the local environment. Azure Subscription with DevOps space was recommended set up network https://docs.microsoft.com/en-us/azure/dev-spaces/configure-networking but it will be expired in 2023. The extension is available here. https://marketplace.visualstudio.com/items?itemName=ms-azuretools.mindaro
      2. Azure CLI
      3. Helm 3
      4. Visual Studio 2019 with Azure development workload and container development tool.
             https://espressocoder.com/2019/04/03/debugging-an-asp-net-core-docker-container-in-windows-and-linux/
             https://espressocoder.com/2019/06/11/getting-started-with-docker-in-visual-studio-2019/    
      5. https://docs.microsoft.com/en-us/azure/dev-spaces/how-dev-spaces-works       
18. Available tools.
    1. Azure DevOps : Versioning control and build pipeline
    2. AKS Dev cluster: Development debug and run
    3. Helm chart(Installed by terraforms):  Package Management System
    4. ACR: Uploading image
    5. Terraform: Production Cluster provising
    6. Azure Policy: Policy for AKS cluster
    7. Application Insights: Application monitoring
    8. Log Analytics: Cluster monitoring, health and real-time log analytics
    9. Azure monitor: Dev and production cluster monitoring
19. Docker Commands
    1. docker ps : List of container running
    2. docker ps -a  :  List of containers which are exited
    3. docker run -it microsoft/windowsservercore cmd : Run command prompt inside a container and exit will return
    4. docker images : list of images on machine
    5. docker pull <imagename> : Pull image from docker hub
    6. docker inspect <containerId> : first two digits. Gives all configuration it also have ipaddress which will be used for browse. Important command for inspecting everything for images.
    7. docker commit: Create image without name
    8. docker tag <id in previouscommand> <imagename>  create tag and image name
    9. docker history <imagename> --no-trunc  : provides layers in images. it has all images mentioned in dockerfile
    10. docker build .        : Run this command in path which has dockerfile. 
    11. docker-compose <-f <list of .yml files>> -config  running multiple containers
20. Visual Studio and Docker
    1. Click on Docker-compose solution and build, In debug mode, it creates Empty folder under Project folder->obj->docker
      In release mode, It creates publish folder under Project folder->obj->docker
21. Docker Container Benefits
    1. Quicker in deployment as we delete the existing containers and create a new one. Quick rollback.
    2. Scale up and down easily
    3. Environment consistency.  
    4. Easy to monitor.
21. Run Asp.net application in .Net 5.0
    1. Install Docker for desktop
    2. Right-click on Project and select the docker support option. which will automatically create a docker file. Changing this option, Visual studio automatically setup everything for you and there will be an option to debug option in a docker container.
    3. Dockerfile will have two base images. One with asp.net core runtime and another with asp.net SDK. There is an option to use anyone for them. SDK basically has a .net core dependency and is used for building solutions. That means during development it will use this image but publish will take a lightweight asp.net core image.
22. Managed vs Un-Managed cluster
    1. Un-managed cluster: Setting up Kubernetes on VMs and required to manage IaaS to update the VM matches etc. Need to work on High availability and lots of configurations
    2. Managed cluster is managed by the cloud provider. It is PaaS Service. E.g. AKS where all patches will be taken care of by Microsoft. the master component will not be visible as it is managed by Azure. However, the worker nodes (minions) will be visible and will be deployed to a separate resource group, so you can access the nodes if needed.
   

