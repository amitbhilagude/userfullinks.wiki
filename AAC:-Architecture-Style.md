1. **Choose Architecture Style**
    1. N-Tier
    2. Microservices
    3. Event-driven 
    4. Web-Queue-Worker
       1. Patten when we would like to do some long-running job and Web app either needs notification later or not required at all. 
       2. This pattern example is App service->Message Queue->Azure Function. Notification can be done using email or a polling mechanism.
    5. Big Data
       1. Used for data ingestion, Transformations, and Reporting. All analytics pipelines are parts of Big Data design pattern.
    6. Big Compute
       1. Big compute is to do a lot of parallel tasks which has lots of computations. Big data also uses big compute sometimes. 

2. **Technology Choices**
    1. **_Choose Compute Technology_**(Compute stands for Hosting models for applications)
       1. Comparision diagram to choose between all Azure Services https://docs.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree
       2. Microservices Choice
          1. .Net based application with more integration or with or without container choose Service Fabric
          2. Container Application then AKS
          3. Low code with serverless then choose FaaS.
       3. Web Application Choice
          1. Traditional Web-Based have most of the logic at the server-side. 
          2. SPA has some logic at the Browser level and Run back end API. Front-end technology frameworks like Angular, React, Vue, and Microsoft Framework like Blazor.
          3. Blazor App allows you to write C# code for UI without any knowledge of front-end technologies 
       4. Multi-party computing
           1. Especially used for Blockchain use cases when they are many organizations involved. (Need to explore more)  

    2. **_Choose Container Options_**
       1. Container Options
           1. Azure App Service: Good for Web applications and Web APIs in a container or native code
           2. Azure Container Instances: Good for scheduled operation with pay as go options
           3. AKS and Service fabric: Microservices architecture
           4. Spring boot container: Good for Sprint Boot(Java-based Framework) for Microservices
       2. Kubernetes at Edge options
           1. Baremetal Kubernetes: Setup Kubernetes on their own infrastructure
           2. Kubernetes on Azure Stack Edge: Azure stack edge devices support the computing, networks on edge location.
           3. AKS on HCI(in Preview): Support of AKS Azure Stack HCI. Azure Stack HCI is a new hyper-converged infrastructure (HCI) operating system delivered as an Azure service
     3. _**Choose Identity Services**_
        1. Active Directory Services
            1. Active Directory Domain Services (AD DS):  On-Prem AD to support Account login, Group policies, and Computer management E.g. OS settings disables 
            2. Azure Active Directory: Support of Cloud and Mobile application. Sync with on-prem AD. Support of Open-Id and Oauth auth.
            3. Azure Active Directory Domain Services (Azure AD DS): Full features of Azure AD and support of the cloud-based applications. It also supports the NTLM\Kerbores authentication.
        2. Hybrid Identity Authentication Methods
            1. Azure AD password hash synchronization: Hashed password synced to cloud and authentication happens in cloud-only.
            2. Azure AD Passed through authentication: Request route to On-prem AD for authentication where there auth agent running on on-prem to validate it.
            3. Federated Authentication system: External system which interacts with on-Prem for authentication. Azure AD route to the Federated auth system.
     4. **_Choose Storage Options_**
         1. Disks required for VMs - Azure Managed Disk
            1. Types of Disks and ordered with Max throughput and I\O operations to low: Ultra, Premium SSD(solid-state drives), Standard SSD, Standard HDD(hard disk drives)
         2. Store Images, Documents, and Other media files - Blob Storage
         3. Store VM Logs, Application Logs, Azure Monitor Logs - Blob Storage. Then logs analytics or Azure Monitor can query these logs.
         4. Backups of Databases like SQL - Blob Storage
         5. Analytics Data - Azure Data Lake Storage Gen V2
         6. Replacement of on-Prem file share with support of SMTP or Server Message Block(SMB) or Https Protocol or Network File System(NFS)- Azure Files(Gives similar functionalities like Files explorer). There is an additional option called Azure Net App Files which is used for SAP stores with a high workload.
         7. Hybrid Cloud Storage for high-performance and accessible in on-Prem: Avere vFXT for Azure
         8. Syncing large data from the on-prem cloud with archiving mechanism - Azure Data Box Gateway along with Azure Stack edge.
         9. Syncing of On-Prem files to Azure Files - Azure File Sync
    5. **_Choose Data Store_**
       1. Relational Database and normalized data
          1. Azure SQL DB
          2. Azure Database for MySQL
          3. Azure Database for PostgreSQL
          4. Azure Database for MariaDB
       2. Key-Value Store
          1. Azure Cosmos DB Table API
          2. Azure Cache for Redis
          3. Azure Table Storage
       3. Document Store( Document is collection of fields like JSON)
          1. Azure Cosmos DB Table API
       4. Graph Database
          1. Azure Cosmos DB Gremlin API
          2. Azure SQL DB
       5. Data Analytics
          1. Data Lake Storage Gen V2
          2. Azure Synapse SQL
       6. Column-Family database (Denormilised data)
          1. Azure Cosmos DB Cassandra API
          2. HBase in HDInsight
       7. Search Engine Database
          1. Azure Cognitive Search
       8. Time Series Database (Collect data real-time)
          1. Azure Time Series Insights
          2. Azure Data Explorer
       9. Database scenarios:
          1. https://docs.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-analytical-processing
       10. Data Transfer to and From Azure Options
           1. Physical Transfer
              1. Azure Import/export Service: to import\Export data to Physical Hard Disk and ship Physical Hard disk to Azure Datacenter.
              2. Azure Data box: Microsoft provided device so no additional Hard disk is required.
           2. Command-line tools
              1. Azure CLI: Upload into Azure Storage
              2. Az Copy: Windows or Linux tool to copy over Azure Storage from machine
              3. Powershell
              4. Adl copy: Blob to Data Lake
              5. Polybase: Copy to relation DB like SQL Server
    6. **_Choose Analytical Option_**
        1. Analytical store and services options
             1. Azure Synapse Analytics: is upgraded version SQL DW + ML +Power BI that integrates with ADLS + Data Bricks.
             2. Azure Analysis Service: this is an upgraded version of the SQL Server Analysis Service on the cloud.
             2. Apache Spark in Azure Synapse Analytics: Support to Store spark data
             3. Azure Data Bricks
             4. Azure Data Explorer: Used for real-time analytics
             5. Azure SQL DB or other offerings managed instance or in VM
             6. Apache HBase in Azure HDInsight: Support of Apache HBase
             7. Interactive Query In Azure HDInsight: Apache query in HD insight
             9. Cosmos DB
         2. Reporting Options
             1. Power BI
             2. Jupyter Notebooks
             3. Zeppelin Notebooks
             4. Microsoft Azure Notebooks(Online Jupyter Notebook)
         3. Batch Processing Options
              1. All mentioned in point 1
         4. Stream Processing
              1. Azure Stream Analytics
              2. HDInsight with Spark Streaming
              3. Apache Spark in Azure Databricks
              4. HDInsight with Storm
              5. Azure Function
              6. Azure App Service WebJobs
              7. Apache Kafka streams API
    7. **_Choose AI/ML Technologies_**
       1. https://docs.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/cognitive-services  
    8. **_Choose Networking Services_**
        1. Networking options
           1. PaaS-based service doesn't need virtual networking. Mostly we can use its advanced features like IP restriction. However, there could be below scenarios where you need to integrate virtual networking but PaaS most don't deployed in Virtual network 
               1. PaaS requires reading a backend database that has networking and firewall enabled and access it through service endpoint, you may integrate it with vnet. E.g. App service will have outbound integration with vnet which has service endpoint enabled for DB.  
               2. PasS have integration with on-Premises which is going to used the express route. Express route always deployed in vnet.
               3. Paas have integration with IaaS(VM) which is deployed in vnet.
           2. Scenarios
               1. Setup networking infrastructure to connect VPN and VMs - Virtual Network
               2. Managed inbound-Out bound connections and request to the Application - Azure Load Balancer
               3. Increase application security with WAF - Azure Front door and Application Gateway
               4. Securely access the internet within vnet and VPN - Azure VPN Gateway
               5. Custom DNS mapping - Azure DNS
               6. Deliver static content close to the region - CDN
               7. Protect Azure Application using DDoS attack - Azure DDoS Protection
               8. Distribute traffic in Global Region - Azure Front Door and Azure Traffic Manager
               9. Distribute traffic in Global Region with Microservices - Azure Front Door
               9. Private connectivity from Azure to on-prem - Express route
               10. Separate firewall Service - Azure Firewall
               11. Connectivity between different business offices and locations: Azure Virtual WAN
               12. HTTPS traffic with SSL Termination - Application Gateway
               13. HTTPS traffic with Geo distributed - Azure Front Door
               14. Non-Https traffic - Azure Standard Load balancer
               15. Non-Https traffic with geo-distributed - Traffic Manager
            3. Networking Architecture scenarios:
               1. Only PaaS services - Networking is not required
               2. IaaS services without on-prem connectivity -  Cloud-native
               3. Cloud services with very less on-prem connectivity and considered azure traffic is untrusted - Cloud DMZ
               4. Cloud services with on-prem connectivity - Hybrid
               5. Cloud services with on-prem connectivity with complex networking - Hub and Spoke
               6. Connectivity between different business offices and locations: Azure Virtual WAN
        2. Vnet peering vs VPN Gateway
            1. Vnet peering: Virtual network peering connects two Azure virtual networks. Traffic between virtual machines in the peered virtual networks is routed through the Microsoft backbone infrastructure, through private IP addresses only.No public internet is involved. You can also peer virtual networks across Azure regions (global peering).
            2. VPN Gateway: Used to send traffic between an Azure virtual network and an on-premises location over the public internet. you can also use a VPN gateway to send traffic between Azure virtual networks without peering. Each virtual network can have at most one VPN gateway.
    6. _**Choose Messaging Service**_
       1. Service Bus: Messaging
       2. Event Grid: Reactive messaging for some action happens
       3. Event Hub: Big Data events streaming can handle massive events
    7. _**Choose IoT Solutions**_
       1. https://docs.microsoft.com/en-us/azure/architecture/example-scenario/iot/iot-central-iot-hub-cheat-sheet
    8. _**Choose Mobile Development Framework**_
       1.  Native Platform development
           1. App built per OS like windows, ios and android
           2. Better performance
           3. Respective OS SDKs are used
       2.  Cross-Platform development
           1. App built to support multiple OS
           2. Slightly lower Performance
           3. Programming options: Xamarin, Mavi, React Native, Unity
       3.  Hybrid Platform Development
           1. Build an app to support mobile and web
           2. Programming options: Cordova
3. **Best Practices**
    1. _**Rest API Design**_
       1. API naming conventions /orders/ or /orders/{id}. IT may have nested conventions e.g. /customers/{id}/orders 
       2. Each convention may have Post, Put, and PATCH except no post for {id}.
       3. Difference between PUT and PATCH. Put will be updating existing resources or creating new ones if not exist. PATCH is a partial update that can update existing.
       4. HTTP protocol, formats are specified through the use of media types, also called MIME types. For non-binary data, most web APIs support JSON (media type = application/JSON) and possibly XML. This is passed using the Content-Type header in a request or response.
       5. Versioning
          1. URI Versioning e.g. https://adventure-works.com/v2
          2. Query String versioning e.g. https://adventure-works.com/customers/3?version=2
          3. Header versioning e.g. API-version=1

    2. _**Web API Implementation**_
       1. GET, PUT, DELETE, HEAD, and PATCH actions should be idempotent. That means we should be able to call this any number of types for the same resources. E.g. First DELETE will return as 204(No contents) and subsequent delete will return 404(Not found). Head is used for partial contents.
       2. Use appropriate HTTP Status code Response. More details are added [here](https://github.com/amitbhilagude/userfullinks/wiki/HTTP-Status-codes)
       3. Support content negotiation: Request for content-type with specific format, Make it default format if not explicitly mentioned,
       4. Provide links to support HATEOAS-style: Add link in the response if you have APIs to get additional details. E.g. Customer response may have get order Get request link
       5. Support of Client Side caching: Send response header Cache-Control which gives information how long data can be cached e.g. Cache-Control: max-age=600, private
       6. Etag: An ETag is an opaque string that indicates the version of a resource; each time a resource changes the ETag is also modified. Client can send If-Match: ETag value, If it matched then next operation will be performed to handle the concurrency.
       7. Handle Large binary object using Chunks or compressed data by passing Accept-Encoding: gzip request header.
       8. Large numbers of object to support the paginations.e.g. https://www.adventure-works.com/api/orders?limit=30&offset=50
       9. Sending response back to the Client from Server options
          1. WebSocket
          2. Azure Signalr
          3. Azure Notification Hub
          4. Comet (Good for old browser, new browser has above option)
     3. **_Autoscaling_**
        1. Types: Horizontal and Vertical Autoscaling. 
        2. Scale in and Scale-out: Decrease the instance and increase the instance.
        3. VM Autoscaling : Virtual Machine Scale Set
        4. Service Fabric Autoscaling : Virtual Machine Scale Set
        5. Azure App Service: has built-in autoscaling with rules.
        7. Azure Monitor Autoscale: provides a common set of autoscaling functionality for virtual machine scale sets, Azure App Service, and Azure Cloud Service. Scaling can be performed on a schedule, or based on a runtime metric, such as CPU or memory usage.
 
        
4. Design Architecture
    1. Refer reference architecture
      1. https://docs.microsoft.com/en-us/azure/architecture/browse/?filter=reference-architecture
4. Design Principles
    1. 10 Design principles to make application scalable, resilient, and Manageable
      1. https://docs.microsoft.com/en-us/azure/architecture/guide/design-principles/
5. Cloud Design Patterns
    1. https://github.com/amitbhilagude/userfullinks/wiki/Cloud-Design-Patterns
6. Best Practices
    1. https://docs.microsoft.com/en-us/azure/architecture/best-practices/index-best-practices
7. Security Best Practices
    1. https://docs.microsoft.com/en-us/security/compass/applications-services
8. Quality Pillars
    1. Pillars in Microsoft Well-Architected Framework
    2. https://github.com/amitbhilagude/userfullinks/wiki/AZ-305-:-Build-great-solutions-with-the-Microsoft-Azure-Well-Architected-Framework