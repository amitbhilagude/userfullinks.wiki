1. ACID Property Overview (It is called Data integrity Properties)
   1. Atomicity: Either All or None. Any transaction failure then will roll back to the original state. E.g. If transaction commit didn't succeed then can we rollback the transaction
   2. Consistency: Keep consistency always E.g. Money deducted from one account then it should also credit from another account
   3. Isolation: Each transaction is in isolation event there are running in shared memory and CPU.
   4. Durability: DB needs to be durable by taking backup so that we can't data loss. 
2. Relational
   1. An RDBMS stores all its data over a single machine\Data center which makes the system Consistent and Available all the time and it is choice of ACID Property (We will revisit and contrast these 02 guarantees later when we discuss the CAP theorem in the context of NoSQL databases)
   2. RDBMS can only be scaled vertically, there is a limit on the maximum volume of data it can store and process.
   3. Used for fixed schema
   5. Need to keep relations between schemas.
2. NoSQL
   1. A distributed database that stores the data across multiple nodes in a cluster in a distributed fashion that is horizontally scalable. For example, if a table has 100 records and the database has 10 nodes then it may store 10 records on each node. This process of dividing the data across multiple nodes in a distributed fashion is called partitioning or sharding.
   2. Distributed system doesn't guarantee ACID property
   3. This type of DB is called a Network Shared Data System.
   4. Used for unstructured data and you may not have same properties for each record.
3. Network Shared Data System
   1. CAP Theorem
      1. C stands for Consistency
      2. A stands for Availability
      3. P stands for Partition Tolerance
  2. The CAP theorem states that a network shared data system can either guarantee consistency or availability in case of a network partition failure.
      1. A network shared data system can divided into 02 types based on the guarantees they provide:
         1. CP - Consistent And Partition Tolerant
            1. In case of a network partition failure, all nodes in the system will provide the most recent successfull write or will fail to provide any data. It implements the Strong Consistency model.
        2. AP - Available And Partition Tolerant
           1. In case of a network partition, all nodes in the system will always provide the data but will not guarantee the data to be the most recent 
successful write. It implements the Eventual Consistency model.
  3. CAP theorem has proposed BASE properties (instead of ACID properties) which describe the NOSQL database functioning:
     1. BA - Basically Available
     2. S - Soft-state
     3. E- Eventual consistency.
  4. Comparision
     1. NoSQL databases typically support high availability and partition tolerance. Relational databases typically provide consistency and availability.
     2. NoSQL  : You have high volume workloads that require predictable latency at a large scale (e.g. latency measured in milliseconds while performing millions of transactions per second). SQL: Your workload volume generally fits within thousands of transactions per second
     3. NoSQL: Your data is dynamic and frequently changes. Relational: Your data is highly structured and requires referential integrity
     4. NoSQL: Relationships can be de-normalized data models.Relational: Relationships are expressed through table joins on normalized data models.
     5. NoSQL: Data retrieval is simple and expressed without table joins. Relational: You work with complex queries and reports
     6. NoSQL: Data is typically replicated across geographies and requires finer control over consistency, availability, and performance. Relational:	Data is typically centralized or can be replicated in regions asynchronously
     7. NoSQL :Your application will be deployed to commodity hardware, such as with the public cloud. Relational: Your application will be deployed to large, high-end hardware

