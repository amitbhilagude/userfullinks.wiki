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
           1. Web job : 
                1. Run continuously to receive event trigger from queue e.g. Service bus.  
                2. Can run on Schedule
                3. Can set as a single-ton
                4. Recommended to choose separate app service and plan to avoid impact on existing app service.
           2. Azure function
                1. Trigger and schedule options for a short run.
           3. Virtual Machine
           4. Azure Batch
                 1. Used for High-performance load
           5. AKS