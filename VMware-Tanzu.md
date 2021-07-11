1. Editions
    1. Tanzu Basic
       1. Support vSphare infrastructure. The latest is vSphare 7.
       2. Cluster API: Vmware's Used for Kubernetes cluster management
       3. Harbor: Vmware's docker Image registry
       4. Antrea\Calico: Container pod networking
       5. NSX Advanced Load balancer: Vmware Load balancer
    2. Tanzu Standard
       1. Additional features and support of multi-cloud
    3. Tanzu Advanced
       1. Additional features on top of Tanzu Standard
2. Overview Videos
   1. Overview: https://www.youtube.com/watch?v=vpWiO-wWySE
   2. In-depth Kubernetes with vSphare 7 :  https://www.youtube.com/watch?v=bQ4FcieZlZg
   3. Tanzu application Service: https://www.youtube.com/watch?v=66K6MkXdNoE
2. Main Components
   1. Tanzu Kuberantes Grid(TKG)
      1.  It is Kubernetes runtime. Used for installing or managing Kuberantes on vSphare7 or another cloud
   2. Tanzu Application Service(TAS)
      1. Used for deploying Microservices in Kubernetes
      2. Autoscaling feature
   3. Tanzu Mission Control
      1. Managing multiple Kubernetes hosted in different cloud providers in one place. 
      2. It is a web user interface.
   4. Tanzu Wavefront
      1. Logging and Monitoring Kubernetes, Nodes,CPUs etc.
   5. Tanzu Application Catalog
      1. Integration with external services like Redis, SQL, etc.
3. Open Source Frameworks
    1. Octant
        1. Open Source web interface to manage the Kubernetes cluster. If you don't want to use kubectl then you can this open-source interface.
    2. PiTTY
        1. Run SSH command remotely
4. OVF Templates
    1. Templates used for creating setup on VM.
    2. Setting up Tanzu Kubernetes Grid requires two templates
        1. OVF template for Photon OS to run worker node and control pane
        2. OVF template for Photons OS to run HA Proxy which works as a load balancer.
    3. OVF Templates can be selected from Content Library or manual upload. They are available on the VMware site.
    4. After installing the OVF template then TKG Cli is available to launch the TKG UI to install the TKG.
5. HA Proxy
    1. Load balancer used by Management Cluster.
5. Cloud-Native Storage(CNS)
    1. It is used for persistent storage for Kubernetes.
    2. These are prerequisites for Kubernetes 
6. Tag, Categorie, and Policies
    1. It is used for tagging resources in different categories and associate Policy to use. This policy can be referred to in the Yaml file.
    2. E.g. If you wish to use CNS then Tag will be created which will be associated with Category and Policy. The same policy is used in the Yaml file.
7. Harbor Registry
    1. Private Registry to store docker images
8  CF Commands
    1. Cloud Foundry(CF) commands. E.g CF Push is used to push images into Harbor Registery
4. Tanzu Kuberantes Grid(TKG)
   1. It is Kubernetes runtime. Used for installing or managing Kuberantes on vSphare7 or another cloud. It is similar to AKS in Azure provides networking, storage, and compute for VMs
   2. It basically creates a  Kubernetes cluster called Management cluster which allows you to create another Kubernetes cluster using Cluster APIs
   2. Options
        1. Standalone: Used for multi-Cloud
        2. VSphare with Tanzu: Used for Private cloud in vSphare or as a service in Multicloud
        3. TKG as SaaS: Supports multi-cloud and hybrid
   3. Steps
        1. Installation steps: https://www.youtube.com/watch?v=66K6MkXdNoE
        2. Setup the installer and it will open a UI to install it into vSphare or Azure or Aws
        3. Setup Management Cluster
        4. Setup Worker cluster
        5. Scale up or Scale down cluster. You can also kubectl command to do the same.
5. TKG Local Control Pane or Management Cluster or Supervisor Cluster. 
   1. These sets of VM(Max 3) get created in vSphare to manage the other clusters. You login to this Control Pane  VM and run Kubectl command. 
   2. It gives granular level permission and allow to run command if you have permission for it.    
   3. Building and Maintaining workload for the workload cluster
   4. Management Cluster is bootstrapped using KinD(Kubernetes in Docker) cluster. What is KinD?
   5. You have the option to create another guest cluster here. which can be used for different teams.
6. Vsphare with Tanzu
    1. Kubernetes is now built into vSphere with Tanzu.
    2. VMware delivers embedded Tanzu Kubernetes Grid Service for fully compliant and conformant Kubernetes capabilities for containerized applications. This approach provides Kubernetes APIs to developers, enabling CI/CD (continuous integration / continuous delivery)
    3. It supports application-focused management using namespace. This enables VI admins to organize multiple objects into a logical group and then apply policies to the entire group. For example, an administrator can apply security policies and storage limits to a group of virtual machines and Kubernetes clusters that represent an application, rather than to all of the VMs and clusters individually.
    4. VMware with Tanzu provides VMware hyper-converged infrastructure (HCI) stack that combines compute, storage, and networking with unified management
    5. Technical Overview
        1. Video Link https://www.youtube.com/watch?v=z-rxqWFC2OU
        2. Runtime Services: Includes Tanzu Kubernetes Grid.
        3. Infrastructure Services: Includes full Kubernetes and RESTful API access that spans creating and manipulating virtual machines, containers, storage, networking, and other core capabilities. The main components are Pod Service, Registery Service, Storage Service and Network service.
        4. Supervisor Kubernetes Cluster:  The Supervisor cluster provides the Kubernetes backbone onto which we have built services that can be consumed by both Operators and DevOps teams.
   6. Steps
         1. log in to the Vsphare Web Client portal
         2. Create HA Proxy which will act as a Load balancer. Menu->Content Library
         3. Create Namespace
         4. Create Kubernetes
         5. Publish Images into Harbor
    6. Use PiTTY and SSH command to deploy these changes into Kubernates. Use of kubectl command.
7. Tanzu Application Service(TAS)
    1. Used for deploying Microservices in Kubernetes
    2. Autoscaling feature 
8. Tanzu Mission Control
    1. Managing multiple Kubernetes hosted in different cloud providers in one place. 
    2. It is a web user interface.
9. Additional Documentation
    1. Vmware Labs
       1. https://labs.hol.vmware.com/HOL/catalogs/
       2. Start with Lightening lab
       3. Comprehensive Lab
    2. Vmware Tanzu Developer guide
       1. https://tanzu.vmware.com/developer/

 

    