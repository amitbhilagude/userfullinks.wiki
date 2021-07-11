1. Editions
    1. Tanzu Basic
       1. Support vSphare infrastructure. The latest is vSphare 7.
       2. Cluster API: Vmware's Used for Kubernetes cluster management
       3. Harbor: Vmware's docker Image registry
       4. Antrea\Calico: Container pod networking
       5. NSX Advanced Load balancer: vmware Load balancer
    2. Tanzu Standard
       1. Additional features and support of multi-cloud
    3. Tanzu Advanced
       1. Additional features on top of Tanzu Standard
2. Must Go through
   1. Overview: https://www.youtube.com/watch?v=vpWiO-wWySE
   2. In-depth Kubernetes with vSphare :  https://www.youtube.com/watch?v=bQ4FcieZlZg
3. Tanzu Application Service(TAS)
    1. Used for deploying Microservices in Kubernetes
    2. Autoscaling feature 
3. Vmware Labs
    1. https://labs.hol.vmware.com/HOL/catalogs/
    2. Start with Lightening lab
    3. Comprehensive Lab
4. Vmware Tanzu Developer guide
    1. https://tanzu.vmware.com/developer/
5. Vsphare with Tanzu
   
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
7. Tanzu Kuberantes Grid(TKG)
    1. Used for installing or managing Kuberantes on vSphare7. It is similar like AKS in Azure provides networking, storage and compute for VMs
    1. Options
        1. Standalone: Used for multi-Cloud
        2. VSphare with Tanzu: Used for Private cloud in vSphare or as a service in Multicloud
        3. TKG as SaaS: Supports multi-cloud and hybrid
    2. TKG Local Control Pane or Management Cluster or Supervisor Cluster     
        1. Building and Maintaining workload for the workload cluster
        2. Management Cluster is bootstrapped using KinD(Kubernetes in Docker) cluster. What is KinD?
    3. Steps
        1. Download TKG installer
        2. Setup the installer and it will open an UI to installed it into vSphare or Azure or Aws
        3. Setup Management Cluster
        4. Setup Worker cluster
        5. Scale up or Scale down cluster. You can also kubectl command to do the same.
     4. Octant
        1. Open Source web interface to manage the Kubernates cluster
 

    