	1. Options for Server less computing
		a. AKS
			i. Support container
			ii. Supports open source framework
		b. Azure Service Fabric
			i. Support containers
			ii. Good for Micro services or hosting .net application
		c. Azure Functions
			i. Good for event driven
			ii. Options for schedulling
       
	2. Installations
		a. Cloud
		b. On-Prem
		c. Dev workstations
			i. VS 2019 /17 service fabric feature
			ii. Service fabric SDK ( Through Web platform Installer)
			iii. Service fabric setup is done using OneBox. OneBox is docker image in ACR
	3. Stateful and Stateless service
		a. Stateful need to have state so that It will not authenticate for same user again  
		b. Recommended to use state less 
			i. Ease for autos caling
	4. Service lifecycle in Azure service fabric
		a. ASF runtime create instance of service
		b. Create listeners
		c. Open port to listen
		d. Wait for cancellation token 
	5. DB for Service fabric
		a. Additional DB is not required as service fabric stores data in own disc. Can get or update using state manager
		b. It also have two more replicas for high availabilities (also called Quorum)
	6. Pluralsight examples
		a. Create web Api and call two micro services created in service fabric.
	7. Actor
		a. Isolated with state management. Three options for state management
			i. Persisted (Highly reliable but low performance)
			ii. Volatile
			iii. Not Persisted (Highest performance but low reliable)
		b. Optimising performance of state management
			i. State management is dictionary and you may need to de serialize entire dictionary. Deciding key is important
				1) See Pluralsight video for example 
		c. Good for one actor for one user
		d. No multi-threading is required as we can create actor for each user  and request will send in queue.
	8. Service fabric explorer in workstations
		a. Create nodes 
		b. Set replicas
		c. Explore partitions
		d. Create required partition key in base 64 format( to be explored)
	9. Test disaster recovery
		a. Restart one of node in Service fabric explorer
		b. Use of Chaos tool kithttps://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-testability-scenarios
	10. Reliable connection data structure
		a. Store data in to disc
		b. Available data structures
			i. Dictionary
			ii. Queue
	11. Best practices
		a. Keep transaction short
		b. Dictionary with more keys than single key with big values
		c. Timeout exception handeling
	12. Service fabric deployment
		a. Visual Studio to dev workstation
		b. Powershell to dev workstation
		c. CI-CD Pipeline to azure Service fabric cuslter
	13. Service Fabric native micro services vs Containerised Deployment
		a. Container required addition storage
		b. Need to manage using docker image
	14. Hyper V containers
	15. Service Fabric with container
		a. Steps for Container
			i. Create package
			ii. Upload into image store
			iii. Create\ upgrade instance
			iv. Initiate Instance
		b. Azure File share enable for state management with storage account
			i. With Powershell
			ii. Storing state
Resource Governance
1. Orchestrations: Takes card deploying, upgrading applications\containers in nodes without human interaction. Takes cares of failover mechanims.
2. Service Fabric Programming Models
     1. Guest Executable Application:
        1. Runs as exe in Service Fabric
     2. Containers
        1. Create docker image, upload into Library and run as container
     3. Reliable Services
         1. Overview
             1. More access to Service Fabric APIs
             2. Advantages: It is reliable means services stays up in unreliable environment.  Availability, Scalability and Consistency
             3. Only two methods: One for Listening WebAPI port and RunAsync to write business logic.
             4. When to use Reliable services
                1. You want your service's code (and optionally state) to be highly available and reliable.
                2. You need transactional guarantees across multiple units of state (for example, orders and order line items).
                3. Your application’s state can be naturally modeled as Reliable Dictionaries and Queues.
                4.  Your applications code or state needs to be highly available with low latency reads and writes.
                5. Your application needs to control the concurrency or granularity of transacted operations across one or more Reliable Collections.
                6. You want to manage the communications or control the partitioning scheme for your service.
                7. Your code needs a free-threaded runtime environment.
                8. Your application needs to dynamically create or destroy Reliable Dictionaries or Queues or whole Services at runtime.
                9. You need to programmatically control Service Fabric-provided backup and restore features for your service’s state.
                10. Your application needs to maintain change history for its units of state.
                11. You want to develop or consume third-party-developed, custom state providers.
  
         2. Stateful
             1. Service manages the state of the Service.
             2. Let's say we want to write a service that processes images. To do this, the service takes in an image and the series of conversions to perform on that image. This service returns a communication listener (let's suppose it's a WebAPI) that exposes an API like ConvertImage(Image i, IList<Conversion> conversions). When it receives a request, the service stores it in a IReliableQueue, and returns some ID to the client so it can track the request.In this service, RunAsync() could be more complex. The service has a loop inside its RunAsync() that pulls requests out of IReliableQueue and performs the conversions requested. The results get stored in an IReliableDictionary so that when the client comes back they can get their converted images.
         3. Reliable collections(Only for Stateful services). Reliable collections are set of APIs mentioned in Microsoft.ServiceFabric.Data.Collections managing states. Reliable collection as Dictionary and Queue.
             1. Add Key into Dictionary requires to Create ITrasaction object from StateManager
             2. AddAsync will add into temp dictionary by using ITransaction object created. Keep lock for 4 s.
             3. CommitAsync() will commit record into log. Any change after AddAsync before commit for key will be not be committed as there is already lock. 
             5.  Read from reliable dictionary is immutable. If we wish to update kay again, it need be created as new object. TO avoid such mistakes use of System.Collections.Immutable class and seal class which is stored in a key.
             4. HasPersistedState is true for Volatile Reliable persistent. That means state will be not stored in disc and improve latency.
             5. Reliable queue can be used if there are multiple producers and consumers.Simmilar to dictionary it also have Enqueueasync and Dequeueasync then commitAsync.
             6. Serialisation and Deseriliastion will be done using IStatemanager serialise object(IStateSerialise). Custom serialisation will be done using by inheriting it.   
          4. Stateless
             1. Similar like any other Application where state managed by external application like DB.
            
             3. Common example of stateless service, WebAPI called by Front end application and later forward request to the Stateful Service. which response back later.
 
   4. ASP.Net Core
         1. Service Fabric integrates with ASP.NET Core so you can write both stateless and stateful ASP.NET Core applications that take advantage of Reliable Collections and Service Fabric's advanced orchestration capabilities.
         2. Example Voting Web where Web API are built Stateless API and which will call Stateful service to store voting data into Dictinary.
              1. Create Sealed class by Inheriting from Web in stateless service which has CreateServiceInstanceListeners methods which return Kerstel communication listeners. Uses Microsoft.ServiceFabric.AspNetCore nugetpackage package includes the UseServiceFabricIntegration extension method on IWebHostBuilder that adds Service Fabric–aware middleware. It also have dependency injection statelessservicecontext.
              2. Create Sealed class by Inheriting from Date in statefulservice which has CreateServiceInstanceListeners methods which return Kerstel communication listeners. Uses Microsoft.ServiceFabric.AspNetCore nugetpackage package includes the UseServiceFabricIntegration extension method on IWebHostBuilder that adds Service Fabric–aware middleware. It also have dependency injection of statefulsrvice context and statemanager.
             3. Communcation between two services will be done using Reverseproxy which needs to be enabled during SF deployment and port.
             4. Web Projects will use proxyaddress and port to communicate with backend services. Using httpclient.

   5. Reliable Actors
        1. Build on top of Reliable services. It is independent unit works in single threaded environment. If you have scenarios that some programs needs to run independently of each other. Actor concurrently run as many as tasks. It takes care of becoming active and garbage collection dispose whenever use. It requires to call proxy method to create a actor and call object.
        2. It built using Open sources framework [Orleans](https://www.microsoft.com/en-us/research/project/orleans-virtual-actors/?from=https%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fprojects%2Forleans%2F) which uses which uses Virtual Actor Pattern. It is Reliable actor Framework. 
        3. It uses [Actor Model](https://en.wikipedia.org/wiki/Actor_model). In response to a message it receives, an actor can: make local decisions, create more actors, send more messages, and determine how to respond to the next message received. Actors may modify their own private state, but can only affect each other indirectly through messaging
       4. The Reliable Actor framework provides built-in communication for actors and pre-set state persistence and scale-out configurations.
       5. Create class by inheriting Actor Class and expose that class by IActorInterface
3. Service Fabric Application Life Cycle
    1.  Follows same deployment life cycle like earlier application. Design, develop, Testing, Maintainance etc.
    2.  Different roles are defined to manage application e.g. Service Developer(service.menifest), Application Developer(application.menifest), Application Adminstrator(Packaging, override changes from applcation tempates), Operator(Deployment)
4. Service Fabric Managed Cluster
    1. Currently in preview, Help to provision cluster easily. Existing deployment requires to add public IP, ILB, VMSS, Storage etc.
4. Service Fabric best practices
    1. There is already production readyness checklist which is recommended option.
    2. Application Design
        1. Use of API gateway like Azure APIM, Traefik, Application Gateway etc.
        2. Recommended to use Stateless service and use of external DB.
        3. Application diagnostics will be done using App Insights
     3. Security
         1. Key Vaults is recommended option for secret management like Certificate
         2. ACL
         3. TLS 1.2
      3. Networking pattern e.g. Load balancer
      4. Capacity Planning
          1. Reliablity level and Durablity level
          2. Bronze, Silver, Gold, Platinum which help to define Replicaset and seed node count 
          3. Autoscaling, Verticale scaling and Horizontal scaling
      5. Deployment should be Infrastructure as code i.e. ARM template
      6. Fabric Transport communication for Reliable actors
      7. Primary node should D2V2 or highly SKU with atlest 50 GB HDD capacity
      8. Production cluster must be secure
      9. Add resource constraints at node level so that they don't consume more than 75% nodes
      10. Load and Scale test to Identity the capacity requirements
      11. Logging and Monitoring for Service Fabric cluster, VMSS, Application using Azure Monitor
      12. Cluster must have primary and secondary certificate
      13. Seperate cluster for Dev, staging and Prod
      14. Turn off automatic updates on Prod and turn on Dev and Stage and test
      15. CI-CD pipeline for deployment

5. Instance and Replicas
      1. An instance of a stateless service is a copy of the service logic that runs on one of the nodes of the cluster. An instance within a partition is uniquely identified by its InstanceId
      2. A replica of a stateful service is a copy of the service logic running on one of the nodes of the cluster. In addition, the replica maintains a copy of the state of that service.       
--------------------------------------------------------------------------------------------------------
1. Dev Setup and Build Application
     https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-quickstart-dotnet
    1. Dev Software prequisites
    2. Deploy into Azure cluster or Docker container
    3. Enable Https (only for directly deployed)
    4. Configure CI\CD
    5. Monitor and Dignose
        1. App Insight or Log Analytics
        2. Azure Monitor 
2. Plan and Prepare
     https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cluster-capacity

2. Cluster Management
     1. Cluster management using vNet and NSG
     2. Cluster Monitor using Azure Monitor
     3. Cluster scale in,scale out and Load balancing
     4. Cluster upgrade runtime.
     5. Disaster Recovery

3. Best Practices in Security, Scaling,  Monitoring and Production readiness checklist
     https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-best-practices-overview
4. Service Fabric deployment using Powershell
     1. Login to Azure
     2. Create Resource Group
     3. Create key Vault
     4. Create self signed certificate and upload certificate in key vault
     5. Virtual Machine Scale Set
     6. Load balancer
     7. Storage account
     8. Create Service Fabric cluster: Update Certificate thumbprint, Management Endpoint, Cluster Reliability and Durability level
     
