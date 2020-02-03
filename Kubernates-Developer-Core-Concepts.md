Samples : https://github.com/DanWahlin/DockerAndKubernetesCourseCode
1. Concepts
    1. Node: Virtual Machine can run mutliple PODs.
    2. POD: Can host containers.
    3. Master node: Creates automatically who is driver for other nodes.
    4. Cluster: Set of nodes.
    5. Replica set: Used to deploy PODs.
    6. Kubernates service: set of resources used to communicate to Pods.
    7. etc store: DB in master node is used to store state of nodes, pods etc.
    8. Controller Manager: Available in master node. Manage all request coming to master node and send back to Node.
    9. Scheduler: Available in master node to schedule nodes.
    10: API server: Exposes API to communicate to Master node.
    11: kubectl: command line tool to call APIs and send instruction to Master nodes using YAML\JSON.
    13. kubelet: Agent install on node to manage request coming in node.
    14. container runtime: Available in node to manage containers.
    15: kube-proxy: Available in node, Proxy to communicate pods in node.
2. Benefits
    1.  Have image of any environment and restore it any new environment. e.g Developer on boarding.
    2.  Run multiple versions in same node. Solves version conflict issues.
    3.  Environment consistency. Dev same as Prod.
    4.  Zero downtime deployment
    5.  Reliability and availability
    6.  Emulate dev environment same as prod
    7.  Create end to end testing environment
    8.  Auto scaling and option to test it locally
    9.  Performance testing locally
    10. Support A/B Testing
    11. Easy monitoring and troubleshooting
3. Running Kubernates locally options
   1.  Minikube
   2.  Docker Desktop(  easy and Recommended)
   3.  Kind (Scale out option)
   4.  kubeadm ( complex setup)
4. Pod
   1. Building block for hosting container.
   2. Each pod has unique ip address with port 80 to communicate with other pods.
   3. Ideally pod can have only container however if there is requirements to have multiple container in a single pod due to have dependancy of application which requires same schedule, we can still host multiples container however need to different ports (not 80)
    4. Liveness and readyness probes: Used to check health of Pods. Containers gets restarted if probe shows failure.
5. Deployments and Replica sets
    1. Replica sets
           1. Used by deployments to create Pods.
           2. It creates multiple pods based on request for scaling.
           3. It also takes care of fault tolerance if any pod goes down.
           4. Zero downtime
    2. Deployment
           1. Wrapper to Replica sets
           2. Manages rollback functionality
           3. Creates label.
           4. kubectl support create pod directly with pod command, replica set command and Deployment command. Recommended option is use deployment commands as it also supports number of replicas, CPUs, memory specification, create labels and Selectors.

          5. Deployment Options
                     1. Rolling updates : zero downtime, create new pod for new updates and start deleting old pods and creates new.
                     2. Blue green deployment: Having mutliple environment and decide which environment need to keep live(a/b testing)
                     3. Canary deployments : Used for small amount of traffic
                     4. Roll back deployments : Roll back to previous version.
6. Services
      1. Single point of entry for all pods. New IP will get creates for every new pods so service take cares of redirecting request in PODS.
      2. Types
               1.  ClientIPAddress (default)
               2.  NodePort: Open pod Ip with Port
               3.  Load balancer: Open Node port for Pod and used for nodes load balancing
               4.  ExternalName: Custom dns name for service ip.
7. Storage
   1. Options
       1. Empty directory: used for storing transit data. Lifetime is with Pod's lifetime
       2. Hostpath : Used node's storage.
       3. Network file system: Store in network in some other storage
       4.Config map/ secrets:  Storing secrets
       6. Cloud Storage : Azure Disk or Azure File as persistent volume with the help of Persistent Volume claims.
              1. StorageClass is template can be used to link db dynamically.
8. ConfigMaps and Secrets
     1. Config map is key value pair and can be accessed as environment variables or read config file directly
     2. Secrets are used for sensitive data. best practices
                1. Enable encryption.
                2. Use SSL\TLS for communication
                3. Pods can access secrets, only admin needs to access for pod deployment
                4. best practices to create secrets is yaml as it is not encrypte?
                 

             

     


