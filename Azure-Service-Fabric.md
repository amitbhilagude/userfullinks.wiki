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
			iii. Service fabric setup is done using OneBox(need to be explored)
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