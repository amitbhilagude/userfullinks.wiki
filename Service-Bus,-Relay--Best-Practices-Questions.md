1. Is Service bus Premium Tier? How many messaging units are crating?
   start with 1 or 2 and decide based on CPU usage.
2. Have we also scale down or up based on Primitive or reactive scaling?
3. have we closed or reopened client objects for each message?
4. Are these concurrent operations? are all calls async? e.g send.async and receive
5. Is send operations with batch.async call or send.async call? Batching has default delay which can be changed.
6. Batch store is enabled default for send message. delay of 20 ms. Have we disabled EnableBatchedOperations property?
7. Have we enable PreFetch count for receive caching?
8. Have we created one queue for each application? Dedicated sender and receiver?
9. EnableFilteringMessagesBeforePublishing is false? Only recommended to true in dev environment.
10. Settings based on required throughput. (at last). How many senders and Receivers?
    https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-performance-improvements
11. Have we done disaster recovery? Enable another azure service bus and enable replics.
    https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-outages-disasters
12. Throttling mitigations : retry logic
    alternate option enable partitioning to reduce the probability. check limitation after partitioning
    https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-throttling
13. Security
    Recommended option is Azure AD authentication else SAS with rules
14. Monitoring using Log analytics, application insights and azure monitor
    https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-end-to-end-tracing
    https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-metrics-azure-monitor
    https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-diagnostic-logs
15. Transfer file using Service Bus > 1 MB
     Use claim check pattern. Option with Service bus and Blob or Event grid with Blob
     https://docs.microsoft.com/en-us/azure/architecture/patterns/claim-check

----------------------------------------------------
**Azure Relay* 

1. Which Azure relay feature is used? Hybrid connection or WCF relay(Service bus relay)? .net core doesn't support WCF relay. More understanding and extensions with wcf routing https://www.integration-playbook.io/docs/azure-service-bus-relay
2. Is it HTTP or web socket implementation in .net?
3. Monitoring done using Azure Monitor?
4. On-prem scenerio and how listeners and senders are running in service relay? Architecture best practices? It should be hosting as .net service
5. how to auto scale this? performance testing? Adding multiple listener and uses round robin.
6. How to access it in Vnet?

  
 
