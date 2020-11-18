1. IaaS vs PaaS
   1. IaaS as SQL Server on VM. Where we managed that instance, apply patches and so on. This option usually choose if you are migrating on-Prem DB into Cloud and you wish to do lift and shift operations without any changes in Database.
   2. PaaS is Azure SQL Database where we don't have to worry about underline infrastructure and it's maintainance. It is DB as a Service model with pay-as-a-go options. It has additional features like Auto scaling, Business Intelligence and so on.
2. Deployment Options
   1. Single DB: Single DB Instance
   2. Elastic Pool: Collection of single DB Instance with shared memory and CPU
   3. Managed Instance: Set of Databases used together. Closer to the IaaS services offering and good for on-prem migration.