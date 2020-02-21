1. Create namespace
   1. Pricing Tier
   2. Through Put input
   3. Zone Redundancy
2. Create Event hub
   1. Partition count
   2. Automatic Capture storage (Optional) supports Blob or Data Lake. Other option to use stream analytics
3. Create and Receive event
   1. VS 2019, .Net core 3.0, C# 8.0 includes new features of Event hub
4. Create dedicated cluster with no ingress limit
5. Stream Analytics for ingesting in Power BI
   1. Create Stream analytics job to ingest data from Event hub to other storage provider like Power BI.
6. Data move into SQL Data ware house
   1. Using capture blob, Event Hub, Event grid, Azure function, SQL data warehouse
      https://docs.microsoft.com/en-us/azure/event-hubs/store-captured-data-data-warehouse
7. Stream data into data brick
      https://docs.microsoft.com/en-us/azure/azure-databricks/databricks-stream-from-eventhubs?toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fevent-hubs%2FTOC.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json
8. Event Publisher/Producer - Entity sends events to Events Hub
9. Partition Key - Must match with Publisher so that publisher policy can create different folder structure for each publisher. Partition cannot be changed laters so plan accordingly. We can have max 32 partitions. Can increase using support team.
10. Partition Key and through put should be 1:1 match.
11. SAS Token with send permission for Event publisher and SAS Token with read permissin for consumer.
12. Event Hub is reactive processing so it will be delivered to consumer when they are available.
13. Consumer Group: Grouping of all events in single container\view so that application can read them.It will be also used as long term storage. There is default consumer group already created however we can have more. Recommended to have one receiver per consumer group.
14. Offset: used for reading events from partition from specific point .e.g timestamp. Need to manage programtically
15. Checkpoint: Track the receive status and make sure only non received are delivered next time.
16: Event processing
     1. Use latest sdk which has event processor .net object


   