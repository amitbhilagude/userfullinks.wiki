1. ACID Property Overview
   1. Atomicity: Either All or None. Any transaction failure then will roll back to the original state. E.g. If transaction commit didn't succeed then can we rollback the transaction
   2. Consistency: Keep consistency always E.g. Money deducted from one account then it should also credit from another account
   3. Isolation: Each transaction is in isolation event there are running in shared memory and CPU.
   4. Durability: DB needs to be durable by taking backup so that we can't data loss. 
2. Why No-SQL DB not a choice if you want to maintain ACID property
Let us first understand and appreciate the features provided by RDBMS and NOSQL databases. This will help you understand things in the right perspective.

RDBM (Relational Database Management System) supports transaction processing which is supported by ACID (Atomicity, Consistency, Isolation, Durability) properties. An RDBMS stores all its data over a single machine which makes the system Consistent and Available all the time. (We will revisit and contrast these 02 guarantees later when we discuss CAP theorem in context of NOSQL databases)

Since an RDBMS can only be scaled vertically, there is a limit on the maximum volume of data it can store and process.

This was a major limitation as the growth of internet and internet based businesses led to a generation of voluminous data systems which need to store and process volumes of data which cannot be handled by a single system. This is the time Big Data was born.

A distributed database which stores the data across multiple nodes in a cluster in a distributed fashion was the solution as it was horizontally scalable. For example, if a table has 100 records and the database has 10 nodes then it may store 10 records on each node. This process of dividing the data across multiple nodes in a distributed fashion is called partitioning or sharding.

A NOSQL database (or non-relational databases) is a distributed database which do not support transaction processing and hence ACID properties do not come into picture. It is also called a network shared data system.

In order to understand how a network shared data system is designed, we have to understand CAP theorem.

C stands for Consistency

A stands for Availability

P stands for Partition Tolerance

The CAP theorem states that a network shared data system can either guarantee consistency or availability in case of a network partition failure.

Note: It provides both consistency and availability if there is now network partition failure. Remember that I mentioned that RDBMs provide Consistency and Availability. This is because an RDBMS is not a network shared data system and hence there is no scope of partition tolerance.

A network shared data system can divided into 02 types based on the guarantees they provide:

CP - Consistent And Partition Tolerant
In case of a network partition failure, all nodes in the system will provide the most recent successfull write or will fail to provide any data. It implements the Strong Consistency model.
AP - Available And Partition Tolerant
In case of a network partition, all nodes in the system will always provide the data but will not guarantee the data to be the most recent successfull write. It implements the Eventual Consistency model.
NOSQL databases are also classified based on the above 02 types of gurantees they provide.

Eric Brewer who came up the CAP theorem has proposed BASE properties (instead of ACID properties) which describe the NOSQL database functioning:

BA - Basically Available,

S - Soft-state,

E- Eventual consistency.

Brewer contrasts ACID with BASE in the following way:

An application works basically all the time (basically available), don’t have to be consistent all the time (soft-state) but will be in some known state eventually (eventual consistency) in contrast ACID properties provide strict consistency. Strict consistency means that all read operations must return the same data from the latest completed write operation. Such a strict consistency cannot be achieved together with availability and partition tolerance according to the CAP theorem.

To conclude, since network partition failure is a possibility in a NOSQL database it is not possible to provide Consistency and Availability guarantees at the same time which is essential for a transactional processing system like an RDBMS.


CAP Theorem