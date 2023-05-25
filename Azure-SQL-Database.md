1. IaaS vs PaaS
   1. IaaS as SQL Server on VM. Where we managed that instance, apply patches and so on. This option usually choose if you are migrating on-Prem DB into Cloud and you wish to do lift and shift operations without any changes in Database. 
   2. PaaS is Azure SQL Database where we don't have to worry about underline infrastructure and it's maintainance. It is DB as a Service model with pay-as-a-go options. It has additional features like Auto scaling, Business Intelligence and so on.It also have another option called Azure SQL Managed Instance and it is closer to the on-prem database.
2. SQL Server on VM
   1. Select SQL Server on VM option which provides options to select SQL Server Version and VM size.
3. Azure SQL Database
   1. Purchasing Model
       1. Database Transaction Unit(DTU) Based: Fixed resources(CPU, Memory and Hardware) get assigned. Need clear understanding of how much DTU is needed for your requirement. There is also a DTU calculator. It is a linear increase of CPU and Memory.
       2. vCore Based: Option to choose Hardware, Memory and CPU. This will be a straight forward model for on-prem shifting as we can choose same CPU and Memory as on-prem. This is recommended option from Microsoft. Azure SQL Managed instance will only support this model.
   2. Service Tier
      1. General Purpose \ Standard
      2. Business critical \ Premium
      3. Hyperscale
   3. Logical Server
      1. This server needs to be created when we create Single DB or Elastic pool.
      2. This is bit different thatn SQL Server as we don't have any control except servername, username and password. Which is used for connecting DB.
      3. It is important have all Single DB under one logical server for elastic pool offering.
   4. Deployment Options
       1. Single DB: Single DB Instance
       2. Elastic Pool: Collection of single DB Instance with shared memory and CPU
   5. Security
       1. Encrypted in transit and Rest. If you have a customer-managed key for Rest then the key will store in the key vault.
       2. TLS
       3. Encrypted disk
       4. Firewall rules to allow IP or Vnet
       5. Private Endpoint
       6. Threat detection
       7. Row level Security
       8. Integration with Azure AD
4. Azure SQL Managed Instance
    1. PaaS offering which gives 100% compatiblity with On-Prem Azure SQL DB version
    2. It is mid offering between Azure SQL DB and Sql server on VMs. which offers more Azure features than Sql Server on VM.
    3. Only drawback it has is it takes hours to provision or delete this instance.
5. Azure SQL Backup
    1. Automated backup mechanism of Azure with three types:
       1. Full Backup: Taken every week
       2. Differential Backup: Taken every 12 hours
       3. Transaction Log backup: Taken every 5-10 mins
    2. Backup get stored in RA-GRS blob storage
    3. Backup transit in Secured as well as blob storage
6. Retention Period
    1. Point in time(Short Term)- 7-35 days. Default is 7 days
    2. Long Term retention- Up to 10 years - This option is not available in SQL Managed Instance. Alternative option to run SQL Agent to copy backup into Blob.
7. Database restoring is basically restoring new database and not replacing the existing one.
8. Scheduled Job
    1. Elastic Pool Schedule
       1. Supports SQL databases as well as Elastic pool
       2. Schedule T-SQL scripts to query data from single DB, Elastic Pool, Subscriptions, Regions etc.
       3. Implementation Flow
           1. Create Job DB: Blank DB to store Job definitions and logging
           2. Create Target: Target could be any Single DB, Elastic Pool or SQL Data Warehouse
           3. Create Job agent: to set Target
           4. Schedule it
     
    2. SQL Agent Schedule
       1. Supported SQL Managed Instances
9. SQL Data Sync
     1. Use cases
         1. Create identical database to manage workload
         2. Sync On-prem DB with Azure DB
         3. Sync data into multiple Regions
     2. This is not recommended option for below requirements
         1. DR: We should use the Geo Replication feature. It replicates data into a selected region. The primary endpoint has read-write and secondary has Read only.
         2. Read only: we should use replica feature
         3. Migration of on-prem to Azure DBs:  Azure Migration Service
10. Application-Specific Feature
     1. Columnar Store: allow store data in columns instead of row
     2. In Memory: Data store in memory to avoid round trip with DB
11. Dynamic data Masking
     1. Mask sensitive data so that only privileged uses can access it.
13. Security Feature
     1. Firewall settings 
     2. Data encryption in Rest is called Transparent Data Encryption(TDE). Option available in the blade.
     3. Auditing and Threat Detection Service: Option available in the Blade. In this option, you can choose the type of service that should be considered e.g. SQL Injection, anomalous login, etc.
14. Best practices for Large Database schema and Tables
     1. [Useful link](https://www.bytebase.com/blog/how-to-handle-database-schema-change/)
     2. [Data sync feature](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-data-sync-update-sync-schema?view=azuresql)

 