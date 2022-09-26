1. Microsoft Azure Well-Architected Framework
   1. Five Pillars
       1. Cost optimization
       2. Operational excellence
       3. Performance efficiency
       4. Reliability
       5. Security
   2. General Design Principles
       1. Enable architectural evolution: Innovative Architecture with the help of new technologies and tools.
       2. Use data to make decisions: Data-driven decisions.
       3. Educate and enable: Work closely with the team to educate the new cloud technologies and help them to adopt new practices,
       4. Automate: Automate as much as possible.
   3. Cost optimization
       1. Moving to the cloud will save a cost. Purchasing own infrastructure capital expense (CapEx) is more than Cloud expense are categorized as an operating expense (OpEx), because of their consumption model.
       2. Plan and Estimate the cost: Plan cost based on resources to develop and cloud resources. Cloud resources can be estimated using Estimation Tools.
       3. Provision with Optimisation: Choose the best offering based on requirement and choose PaaS Service over IaaS to avoid any VM or patches etc.
       4. Use Monitoring and Analytics to gain the cost insights:  Use budget functionality, Azure Cost Management, Cost Analysis, Billing, and alerts to see the cost
          1. Budget alert: Alert when Budget value is exceeded.
          2. Credit Alert: Used for enterprise agreement when expected credit is reached to the threshold.
          3. Department Spending quota alert: Quota is reached for a specific department.
          4. Advisor Recommendation: Advice to make potential savings
          5. Cloudyn: Tool for CSP partner to analyse to cost
          6. Connector to AWS: Connector for AWS consumption data so that one place to see multi-cloud usage.
       5. Choose a pay-as-go service, auto-scaling so that you can pay the cost when it is needed
       6. Azure Subscription options
          1. Pay-as-go model
          2. Enterprise Agreement: Gets benefits due to long-term commitment. Included other services line Microsoft 365.
          3. Azure in Cloud Solution Provider(CSP): Customer reaches CSP
       7. Organisation resource by limiting permission or option to choose the plan using Azure Policy.
       8. Reserve the resources for the year to 3 years will have a discount.
       9. Spot Instances: Spot VM will allow to use of unused capacity. Good for batch processing.
       10: Usage and Quata
           1. Each subscription has resource limits. This section will show the usage and option to increase the quota using the request increase form.
       
   4. Operational Excellence
       1. DevOps is key and automated as much as possible. Continuous Integration(CI) and Continous Delivery(CD) are commonly used practices.The infrastructure of Code(IaC). Post-deployment use Azure automation Runbook to run the script. 
       2. Use of monitoring and analytics to gain insights e.g. App insights, Log Analytics, and Azure Monitor. Set the alert for proactiveness.
       3. Testing Strategy: Having a testing strategy e.g.Unit testing, Integration testing, Load testing etc and regular security check-in automated way.
       4. Environment consistency.
       5. Monitoring Types
          1. Core monitoring: Azure Platform level monitoring e.g. Performance, Health of service, who changed what e.g. Azure Monitor, Dashboard, Advisor, Service Health, and Activity log
          2. Deep infrastructure monitoring: Diagnostics logs, Event logs, System logs Get logs from SQL or VM etc. Log Analytics, Network Monitoring, Service map, etc.
          3. Deep Application Monitoring:  Application logs. Usage, Application performance metric, etc.Applications Insight. App Insight is an Application Performance Management(APM) solution.
       6. Log Analytics Workspace
          1. Support search queries, reporting, etc. using KQL queries.
       7. Alerts and Action Group
           1. Send email
           2. Push notifications
           3. Webhook
           4. Trigger with Azure function, Logic app, etc.
          
   5. Performance Efficiency
       1. Autoscaling and Load balancing. Autoscaling is done as Scaleup/scaledown or ScaleOut/scaleIn. The recommended option is scale-out and In some instances will be added or removed. ScaleIn or out is required to restart VMs and the user may see the impact if that user routed in that VM during that time.
       2. Optimise Network performance: Avoid roundtrip to storage by introducing caching. Avoid Latency by choosing the right storage
       3. Optimise storage performance: Choose the right storage with the plan, Partition key, caching, etc.
       4. Identify bottleneck and single point of failure.
       5. Optimise the Performance at the storage level
          1. SQL: Geo-Replication to the closest region of the User so that Read will not have any latency. Geo replication is for primary and secondary region data sync. The second option is SQL data sync where you can sync it any specified region.
          2. Cosmos: Globally distributed and select the closest region.
          3. Caching: Introducing of Globally distributed cache like Redis.
          4. Polyglot Persistence: Use of different storages based on requirement e.g. File will be stored into blob as it is faster to fetch binaries compared with SQL, Non-SQL into Cosmos, and relational into SQL.
       6. Optimise Web application performance
          1. Deploy a new instance in the close region and use traffic manager performance or geographic endpoint to route it to the close region.
          2. CDN content close to the region.
       7. On-Prem to Azure Connectivity
          1. Use of express route: High speed and option to create a connection based on region. Also, Good option for the private regions.   
   6. Reliability
       1. Avoid a single point of failure.
       2. Auto healing: Recover from failure.
       3. Site Recovery Process of recovering site in the secondary region.Site Recover Service Azure service which helps to provision VMs into Secondary Regions.
       4. Recover Point Objective(RPO): Acceptable data loss. Recover data from 2 hours from point of failure.RPO- Objectives from which point data is restored. E.g If RPO is set to 12 hours and if we are able to restore data 10 hours old from the time it is failed then this objective is achieved
       5. Recovery Time Objective(RTO): Acceptable Downtime. Objectives to achieve site up and running in secondary Regions. 
       6. Service Level Agreement(SLA): Agreement with the customer to provide service High availability(HA) with different metrics.
          1. 99%: 3.65 days downtime per year.
          2. 99.95%: 4.38 hours
          3. 99.99%: 52.56 minutes
       7. Service Level Objective(SLO): Metric used to measure performance.
       8. High Availability(HA) concepts
          1. Availability sets: Availability sets are a way for you to inform Azure that VMs that belong to the same application workload should be distributed to prevent simultaneous impact from hardware failure and scheduled maintenance. Availability sets are made up of updated domains and fault domains. Update domain is a logical section of VMs. They will be part of the same Rack but will not do maintenance at the same time. Fault domain where they will be part of different racks so it is the physical separation of power, cooling, and network hardware.
          2. Availablity Zone: Availability zones are independent physical data center locations within a region. Each Region will have multiple zones. Azure VM or Paas Service have the option to choose Zone-Rededunt(Deploy within the single zone) or Zonal Service(Options to choose the Zone). Almost of the Pass Service supports Availability Zones. There are some services that need to be worked on independent to region specially used for DR e.g.Azure Front door or Traffic manager. They are region-independent.
      9. Disaster Recovery Plan
          1. A disaster recovery plan is a single document that details the procedures that are required to recover from data loss and downtime caused by a disaster, and identifies who's in charge of directing those procedures
          2. Risk assessment and process inventory  First step are to assess each service and plan the recovery, RPO, and RTO.
          3. Create a plan for Process Recovery and Data Recovery.
          4. Plan
             1. Backup: How ofter Data backup is done for the storage.
             2. Replicas: No replicas and it's consistency. Option to switch over to another Replica.
             3. Deployment: Failover scenario and provision resources in Secondary regions or rollback.
             4. Dependency on External Resources: Process to switch over and contact information.
             5. Configuration and Notification: Maintainance window, Notify users, etc.
          5. Azure Site Recovery: Good option for workload running on VMs. it replicates VM automatically in the secondary region.
          6. PaaS Services has different features: Azure App Service has Backup and Restore features.
          7. Choose intervals to perform different types and scopes of tests, such as testing backups and failover mechanisms every month, and performing a full-scale disaster recovery simulation every six months
      10. Azure Backup and Restore capabilities
          1. VM Backup: Possible options Azure Backup Agent, System Center Data Protection Manager, Azure Backup Server, and Azure IaaS VM Backup.
          2. Azure Blob Storage: Hot, Archive, and Cool access tier options, and it doesn't support automotive backup.
          3. SQL Server: Automatic backup with no extra cost. Full backups are created weekly, with differential backups performed every 12 hours, and log backups created every five minutes.
          4. App Service: Options for a scheduled backup which is limited to 10 GB but the alternate option is to redeploy the environment.    

    7. Security
       1. Laws
           1. Health Insurance Portability and Accountability Act (HIPAA). Health Industry in US
           2. Payment Card Industry Data Security Standard. Financial Industry
           3. General Data Protection Regulation (GDPR). In Europe
       2. Multilayer approach is used to secure each environment. Called as Defence in Depth. The common principles that help define a security posture are confidentiality, integrity, and availability, known collectively as CIA.CIA models are categorized into below security layer.
           1. Data: Data in rest and transit security. TLS and Encryption key(Customer managed and Microsoft managed)
           2. Applications: Injecting malicious code.
           3. VM/compute: Avoid executing malware code.
           4. Networking: Protocols, Port, etc.
           5. Perimeter: DDoS Attacks (OWASP)
           6. Policies and access: Authentication and Authorisation. OpenId Connect, OAuth
           7. Physical security: Unauthorised access to premises.
       3. It should follow Zero Trust Model i.e. which states that you should never assume trust but instead continually validate trust.
       4. Options for Security
           1. Identity Provider
               1. Identity Provider integration with SSO and MFA
               2. Conditional Access Policy
               3. Azure AD Application Proxy: Corporate application within VM needs to have remote access.
          2. Infrastructure Protections
               1. RBAC
               2. Auditing: Azure AD Privileged Identity Management (PIM) is an additional paid-for offering that provides oversight of role assignments, self-service, and just-in-time (JIT) role activation.
               3. Service Principals: An identity is just a thing that can be authenticated .e.g username and password. A principal is an identity that acts with certain roles or claims. Service Principals an identity that a service or application uses.
               4. Managed identity: When you create a managed identity for a service, you're creating an account on the Azure AD tenant. Azure infrastructure will automatically take care of authenticating the service and managing the account. You can then use that account like any other Active Directory account, including letting the authenticated service securely access other Azure resources. If use .NET SDK icrosoft.Azure.Services.AppAuthentication then it will take care of getting access tokens for you. It has two types. 
                   1. System Assigned
                      1. Identity generated by the system itself. You will see a new app id generated.
                   2. User Assigned
                       1. Existing identity can be added. Can be shared between multiple resources.
          3. Encryptions at the storage
               1. Microsoft has default encryption for each store so that anyone who has access to a physical drive will not able to see it.
               2. Blob: Advanced Encryption Standard (AES) standard used.
               3. VM: Bitlocker encryption feature.
               4. SQL: DB Encryption Key
               5. Use of key vaults
               6. Backups: Transferred as Encrypted, HTTPS, and TLS 1.2. Stored as encrypted. Secure in Transit and Rest.
          4. Network security
               1. Internet Protection using WAF. Azure Firewall is a highly available and scalable service that can protect not only
HTTP-based requests but any kind of request coming into and going out from a virtual
network, including FTP, SSH, and RDP.
               2. Communication between resources is vNet
               3. Filter Traffic from the Internet or within vNet using NSG.
               4. Secure traffic from on-prem to Azure using Express route
               5. Service endpoint and Private endpoint.
               6. It is recommended to enable the Firewall protection setting at VM Level. It should match the same rules with externally applied in NSG to avoid any mismatch and traffic is not passed. VM Firewall settings are part of Windows Firewall with Advanced Settings options.
               7. Sometimes Traffic needs to be filtered at the VM level instead Subnet level when multiple VMs are part of the same subnet. Application Security Group can be used for it. An application security group can apply to VM-level Network Interface Cards(NIC).
               8. More security can be added to VMs by removing their internet access and accessing them through the Jump server. A jump server is a new server setup specifically for RDP access to other VMs which doesn't have an internet-enabled.
               9. Azure Baston is a Microsoft offering like Jump server.
          5. Application Security
               1. TLS 1.2 and HTTPS. Browser request for SSL certificate to Server. The server sends a certificate with a Private Key. Browser validates this certificate against domain authority and then uses this key and encrypts a message to create trust. The server validates the message and decrypts the message. The server creates a session with the browser then. It uses symmetric key concepts.
               2. Key vaults 
          6. Azure Sentinel
               1. Collects information logs from Log Analytics and Azure Security Center, find pattern\trend related to the Security issues.
               2. It is the same as Azure Security center with additional features of different connectors to collect logs.


          
      

