1. Design Monitoring
   1. Cost Optimization
       1. Azure Advisor Recommendation
       2. Pay as Go VM reservation for 1 to 3 years 
       3. Use of existing on-prem licenses e.g. Windows or SQL Server license
       4. VM scheduling and stop them when they are not required
       5. Use of serverless model to reduce the cost. e.g. azure functions or SQL server also have serverless model
       6. Autoscaling
    2. Logging and Monitoring
       1. Azure Sentinel 
          1. Alert Detection
          2. Threat detections
          3. Proactive Hunting
          4. Threat Response
          5. Manage data into workbooks and can be used for reporting
       2. Azure AD
           1. AD Connect
           2. SSO
           3. MFA
           4. Self service password reset
    4. Storage
        1. Choose best storage option
            1. Relational or Non Relational
            2. Relational DB depends on how much read or write. Should we use SQL DB or Sql Data Ware house(Synpse analysis) good for big data and reporting
            3. Non Relational DB: Cheap option or better through put. SQL or Cosmos
            4. Storage types: 
               1. Access Tiers: Hot, cool and Archive. 
               2. Plans: Standard and Premium storage
               3. Kind: General Purpose V1, Blob and General Purpose V2

    5. Data Integration
        1. Azure Data Factory
        2. Azure Databricks: This is another option to instead of factory with additional option of running notebook. There is also recommendation to use both based on data source you have.
2. Design Business Continuity: 
     1. Azure Data Backup
           1. Azure Backup has different process for each service. E.g. Backup Sql Managed Instance and SQL into VM have different processes
3. Design Network
     1. DNS: Private and Public
     2. network peering
     3. Service endpoints and private endpoints
         1. Service Endpoints: Enable access of Azure Resources within Virtual network e.g. Access of Microsoft.storage invent. Traffic flow for service endpoint over a public network.
         2. Private endpoint: Enable access of Azure PaaS through private endpoint e.g. Enable access of log analytics in On-Prem. Traffic flow over Microsoft network. This is specially used for on-prem connectivity.
4. Design migration
5. Azure Resource Manager(ARM)
   1. Used for provisioning resources in a subscription. This is a wrapper on top of Azure. Earlier there was Azure Service Manager(ASM) but it has lot of limitations like always working on sequential provisioning.
      1. Resource Provider
         1. It is the parent of the ARM category which is used to provision resources. E.g. For VM, we need to use Microsoft.Compute/Virtual machine. This resource provider should have been registered in your subscription. E.g. For the container instance, I had to register it from subscription->Resource provider options.
      2. Resource Types
         1. Resource type is the actual resource definition
      3. Resource Group
         1. Logical grouping of resources so that they can have the same properties e.g. RBAC
   2. ARM incremental and Complete: Incremental will update the resource which are part of ARM template however complete remove resource from resource group if they are not part of ARM templates.
6. Difference between Virtualisation and Container
      1. Virtualisation
          1. Virtualisation or VMs are sharing CPU, Memory, Storage and hardware from the host machine(Physical server).
          2. All VMs created on physical servers are isolated
          3. They can have different Operating systems
      2. Containerisation
          1. Containers share the host operating system kernel.  
          2. Containers are isolated like VMs.
          3. Less time to provision compared with VM
          4. Containers are lightweight and they can contain applications and dependencies with all required prerequisites to hosting the application.
          5. Docker software all management features of containers. it has two executables.  The Docker Daemon and The Docker Client.
7. Interacting with Azure Options
     1. Azure Portal
     2. Rest API
     3. Powershell
     4. Azure CLI: The difference between Powershell and Azure CLI, Azure CLI is cross-platform however Powershell is built on top .Net framework so only supported on the windows platform. Both call internal Rest API only.






            

