1. Concepts
    1. AKS vs AKS Engine
        1. AKS engine is core part of AKS who takes care of creation, operation and scaling of cluster
    2. Cluster, Kubernates Master, Node and Pods
    3. Containers e.g. Docker
    4. ACR
    5. Cluster IP is private and used for internal communication.
    6. Node Port: Port for node will be used by application in Pods for external access.
    7. Load balancer: distribute traffic to nodes and exposes Node port and required service to external traffic
    8. Ingress rules: Redirect request to appropriate application hosted in Pod.
    9. Virtual node: Created whenever necessary. 
    10. Ingress: An API object that manages external access to the services in a cluster, typically HTTP. Ingress may provide load balancing, SSL 
termination, and name-based virtual hosting.
    11. Liveness and Readiness Probe: Liveness is going to check Pod/container health status and it is not healthy and restart the Probe. Readiness is going to serve the request when the condition is met.
2. Deployment Prerequisites 
    1. Azure AD Permission for Service Principal and AKS Deployment
    2. Register provider in subscription: Microsoft.containerservice and Microsoft.ContainerInstance.
    3. Azure CLI
    4. kubectl tool
    5. SSH Key pair. SSH: Basically created for admin to execute task in server from remote command. More details about difference between SSH and HTTPS are here: https://www.rapidsslonline.com/ssl/difference-between-ssh-and-ssl/#:~:text=SSH%2C%20or%20Secure%20Shell%2C%20is,part%20of%20a%20network%20remotely.
3. Networking
     1. Consideration
          1. Do we need isolated cluster 
          2. Azure Services required to interact with cluster
     2. Options
          1. Kubenets (default): Below steps are created automatically during provisioning.
              1. One VNet with Multiple subents.
              2. Each subnet containes one node.
              3. Traffic between subnets are managed through NSG and User defined routes.
              4. Pods in node are isolated and not exposed outside of network.
          2. Container Networking Interface: (Advanced level)
               1. one Vnet with Mutliple subnets
               2. Each subnet contains one node
               3. Traffic Between each subnet are managed through NSF and User defined routes.
               4. PODs are not isolated as it uses Bridge and CNI for connections.
               5. Need to manage to POD network.
               6. Good for complex requirements.
               7. Support of Virtual node
               8. Planning consideration
                     1. Always allow outbound traffic.
                     2. Only one AKS cluster per subnet.
                     3. IP addresse isreserved for node.
                     4. Upto 250 pods. Default is 30
                       
          3. Choose your network
               1. Do you need PODs IPs from Subnet and exposed outside for intergation with other services? Use CNI
               2. Simple requirement with isolated PODs: use defaults.
               
 4. Service Principal consideration
      1. dedicate service principal per cluster
5. Storage requirements.
6. Deployment (Default network)
     1. Script under https://github.com/jamesbannan/pluralsight/tree/master/azure-devops-kubernetes-infrastructure/module-deploy/scripts used to deploy AKS cluster.it also uses ARM template under https://github.com/jamesbannan/pluralsight/tree/master/azure-devops-kubernetes-infrastructure/module-deploy/arm/logAnalytics for long analytics. It also creates another resource group networkings and VMs. It includes:

            1. Check Microsoft.containerservice is registered or not.
            2. Creates resource group
            3. Creates log analytics workspace
            4. Provision Service principal account
            5. Create a cluster with single node
            6. Get AKS credentials and configure kubectl tool to connect to cluster.                    
     
      
   2. Verify Cluster

            1.  Use kubectl command to check nodes 
            2.  use kubectl command to open dashboard to proxy and verify dashboard.     
   3. Scale up and down using kubectl command.
7. Deployment (CNI)
    1. It is done using terraform here. https://github.com/jamesbannan/pluralsight/tree/master/azure-devops-kubernetes-infrastructure/module-terraform.
           Using ARM template: https://github.com/Azure/azure-quickstart-templates/tree/master/101-aks-advanced-networking/
          1. Create resource group
          2. Create log analytics
          3. Provision service principal account
          4. Create Azure vnet 
          5. Create cluster
8. Deployment Application
      1.        
   
 
  
	




1 Create docker image
	2. Create ACR and upload image using CLI
	3. Create AKS
		a. Create AKS cluster 
			i. Support RBAC
		b. Install AKS CLI
		c. Connect AKS cluster using CLI
		d. Create Kubernatrs menifest file and update file with image name and ACR Details
		e. Run command in AKS CLI to create Kubenative objects and deploy it
	4. Autoscale or manual scale
		a. AKS CLI for increase pod or node
	5. Deployment 
Upgrade Kubernates cluster 