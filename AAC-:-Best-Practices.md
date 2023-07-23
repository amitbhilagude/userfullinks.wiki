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
          1. WebSocket/Server Sent Event/ Long Polling/gRPC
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
     4. **_Background Jobs_**
        1. Options to trigger Background Jobs
           1. Event-Triggered
           2. Scheduled
           3. API to give input which will initiate another task.
        2. Option to inform called that background job is done
           1. Introduce storage which will keep the status and other information to return. Polling to check the status
           2. Request-Response pattern in Service Bus
           3. Callback to the UI using Push notification or Webhooks
        3. Technology choice
           1. Web job : -> Not available in AWS. Need to go alternate options
                1. Run continuously to receive event trigger from queue e.g. Service bus.  
                2. Can run on Schedule
                3. Can set as a single-ton
                4. Recommended to choose separate app service and plan to avoid impact on existing app service.
           2. Azure function  -> Lambda.
                1. Trigger and schedule options for a short run.
           3. Virtual Machine  -> EC2
           4. Azure Batch  -> AWS Batch
                 1. Used for High-performance load
           5. AKS  -> EKS
                 1. Hangfire NuGet package for .net application
     5. _**Caching**_
           1. Private and Shared Cache: Private cache is the memory used of the same Application Server. A shared cache is an external Server that can be used by any other application. ASP.Net core supports the IMemoryCache interface to use a private cache. Redis cache is a shared cache.
           2. Cache expiry will support Absolute expiry(Upper bound) and Sliding expiry. If sliding expiry is set cache gets expiry if it is not accessed in sliding expiry time. If it is accessed then it will expire in the absolute expiry time.
           3. Cache uses fixed memory by plan choose, if it gets exceeded due to a lot of data, It follows Least Recently uses(LRU) policy to remove the key.
           4. If Client-side caching is used e.g. Brower then there is no way to expire it. The option here is to Use URI or versioning so it will point to the new one.
           5. Redis cache can be used to store ASP.Net core session or Html output.
           6. Redis cache supports Batch update or get. The update doesn't impact the performance due to the async nature.
           7. Redis cache support to fetch the recently accessed items. (Algo combination of LinkedList and HashSet)
           8. Redis cache support sorting mechanism.
           9. Redis cache supports pub-sub pattern.
           10. AWS Elastic cache supports Cache for Redis and in-memory cache
           
   
     6. **_CDN_**
           1. Versioning: New version of the release can be managed by adding a different folder in a container so that URI will be changed or set the TTL
           2. Performance can be improved by additional caching features like compressions
           3. Security can be managed by enabling CORS
           4. CDN authentication to allow trusted web app can access to it using Token authentication system. Access token retrieves from web app is passed to CDN endpoint for every request.

     7. **_Data Partitioning_**
           1. Designing Partition
               1. Horizontal Partition: It is called sharding. Each partition is sub-data. E.g. SQL Server Sharding where Two tenants' data are single table but isolated with shard map and row-level security. 
               2. Vertical Partition: Each partition is a subset of fields E.g. Tables is split into tables with frequent access data in one table
               3. Functional Partition: Separate tables based on entities E.g. Customer and Order in two different tables if not required in a single query.
           2. Benefits: Used to separate data can be stored in different stores if they don't in a single query. Easy to scale out if it grows.
           3. SQL Server Partitioning
               1. e.g. Multi tenanted architecture with sharding uses a single database for multiple tenants and with the help, Elastic database Client Library and ShardMap managed request is routed. Option to store small size tenant into single DB and Large tenant into dedicated DB with future migration support. The partition key is Tenant Id here
           4. Azure Table Storage Partitioning -> Dynamodb in AWS
               1. Partition key is PartitionKey and Row key which is unique within Partition.
               2. To support the scalability by adding another Azure Table.
           5. Azure Blob Storage Partitioning  -> S3 in AWS
               1. Partition key is account name + container name + blob name
               2. If your naming scheme uses timestamps or numerical identifiers, it can lead to excessive traffic going to one partition, limiting the system from effectively load balancing. Instead, consider prefixing the name with a three-digit hash
               3. Types of Blob
                  1. Block Blob: Used for Large binary objects. Use block blobs in scenarios when you need to upload or download large volumes of data quickly. Block blob can have any block of size from 64 KB to 100 MB. It will also allow in GBs
                  2. Page BLob: Used page blobs for applications that require random rather than serial access to parts of the data. Blob size will be 4 MB only.
                  3. Append BLob: An append blob of the same size as Block blob is composed of blocks and is optimized for append operations. When you modify an append blob, blocks are added to the end of the blob only.e.g add logs will have only spend this is best.. Blob Size from 64 KB to  4 MB.
           6. Azure Storage Queue Partitioning  -> Simple Queue Service(SQS)
               1. Azure Storage queue partitioning based on Queue name. 
               2. An Azure storage queue can handle up to 2,000 messages per second. If you need to process messages at a greater rate than this, consider creating multiple queues
           7. Azure Service Bus Partitioning   -> Simple Notification Service(SNS)
               1. Azure Service partitioning can be enabled by EnablePartitioning property
               2. Enable partitioning will help to use separate message stores and message brokers. By Default, each queue or topic uses a single message broker. The service bus takes care of managing fragments for each message and which store and broker to use. Service bus identifies it based on SessionId, PartitionKey, and MessageId. the same id is sent to the same fragment.
          8. Cosmos DB partitioning  -> DynamoDB
               1. Based on Partition Key per collection
               2. Fixed-sized container with same partition key data has a max of 20 GB of data. If required max size, Create unlimited container. But always define the correct partition key to exceed the limit.
          9. Azure Search Partition (Elastic Search)
               1. Azure Search can be divided into 1, 2, 3, 4, 6, or 12 partitions, and each partition can be replicated up to 6 times. The product of the number of partitions multiplied by the number of replicas is called the search unit (SU). A single instance of Azure Search can contain a maximum of 36 SUs (a database with 12 partitions only supports a maximum of 3 replicas). Search unit is used for cost unit calculations
          10. Redis cache partitions
               1. Partitioning a Redis data store involves splitting the data across instances of the Redis service. Each instance constitutes a single partition. Azure Cache for Redis abstracts the Redis services behind a façade and does not expose them directly. The simplest way to implement partitioning is to create multiple Azure Cache for Redis instances and spread the data across them.
          11. Partitioning Service Fabric  (AWS Mesh)
               1. Mostly used for the reliable collection data store.
          12. Partitionong Azure Event Hub
               1. It is used for massive events and can be partitioned per publisher. Each consumer only reads a specific partition of the message stream.
     8. **_Messaging Encoding Format_**
          1. Message sends through service but supports the different formats. Type of message sent by Sender receives deserialize it with multiple options.
              1. Metadata in Message: The message payload itself have details about the type of each field so that receiver can deserialize it based on it.
              2. Schema: Message models will be defined in sender and receiver or Shared schema will be stored in a shared place and Payload has the URL to fetch it.
          2. Required versioning mechanism for the schema to avoid breaking changes.
          3. Messaging format commonly used JSON, CSV, Apache Avro, and MessagePack.
      9. **_Monitoring and diagnostics guidance_** 
           1. Common scenarios
              1. Ensuring that the system remains healthy
              2. Tracking the availability of the system
              3. Maintaining performance to ensure that the throughput of the system does not degrade
              4. Guaranteeing that the system meets any service-level agreements (SLAs)
              5. Protecting the privacy and security of the system, users, and their data.
              6. Tracking the operations that are performed for auditing or regulatory purposes.
              7. Monitoring the day-to-day usage of the system and spot trends.
              8. Tracking issues that occur, from the initial report.
              9. Tracing operations and debugging software releases.
      10. **_Retry Guidance for the Services_** 
           1. Azure Active Directory
              1. Azure Active Directory retrieves Status code with description in Authroise and Token Points to take action accordingly. 
              2. Built-in Retry mechanism in MSAL library.
           2. Cosmos DB
              1. CosmosDBClient has a built-in retry mechanism which is passed as CosmosClientOptions. It option to how many times retry and time to retry after x seconds.
              2. Cosmos DB retry attempt can be captured in logs by enabling TraceListener in Appsettings.json
           3. EventHub
              1. EventHubClient class has RetryPolicy property
           4. Azure Cache for Redis
              1. StackExchange.Redis has multiple retry options.
           5. Azure Search
              1. SearchServiceClient and SearchIndexClient has SetRetryPolicy.
           6. Azure Service Bus
              1. Azure service bus implements retry policy using RetryPolicy class.
              2. It is supported by Microsoft.Azure.ServiceBus(client library for .NET Standard) and WindowsAzure.ServiceBus( client library for NET Framework 4.5.2)
              3. Need to attach an event listener to view the retry attempts logs. 
           7. SQL DB using ADO.Net
              1. No built-in support but Polly library can be used.
           8. SQL DB using EF Core
              1. Support of IExecutionStrategy for retry mechanism.
           9. Blob, Queue, and Files
              1. ClientOptions Class for retry mechanism.
           10. REST
              1. Use of Polly
              2. Decision-based on status code

      11. **_Transient fault handling Guidelines_** 
            1. Retry mechanism with built-in SDK or external mechanism using status code or use Polly
            2. Determine operation is suitable for retrying. Not all method needs to retry it may go endless
            3. Determine the appropriate retry count and interval
            4. Avoid antipatterns
                1. Sequential services are getting called each will try the retry. it may not necessary so need to option which service can try to retry.
                2. Never retry endless but use circuit breaker pattern
            5. Test the retry strategy by injecting fault into Service
            6. If you have retry based on Status codes then use the Fidler Core library to change the status runtime.
            7. Log and track transient and nontransient faults.
            8. Manage operations that continually fail using DR strategy.
      12. Best practices book
            1. https://dotnet.microsoft.com/en-us/learn/dotnet/architecture-guides
      

           
        
       