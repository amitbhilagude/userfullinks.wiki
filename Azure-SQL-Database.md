1. IaaS vs PaaS
   1. IaaS as SQL Server on VM. Where we managed that instance, apply patches and so on. This option usually choose if you are migrating on-Prem DB into Cloud and you wish to do lift and shift operations without any changes in Database.
   2. PaaS is Azure SQL Database where we don't have to worry about underline infrastructure and it's maintainance. It is DB as a Service model with pay-as-a-go options. It has additional features like Auto scaling, Business Intelligence and so on.
2. Deployment Options
   1. Single DB: Single DB Instance
   2. Elastic Pool: Collection of single DB Instance with shared memory and CPU
   3. Managed Instance: Set of Databases used together. Closer to the IaaS services offering and good for on-prem migration.
3. Purchasing Model
   1. Database Transaction Unit(DTU) Based: Fixed resources(CPU, Memory and Hardwares) get assigned. Need clear understanding of how much DTU is needed for your requirement. There is also DTU calculator.
   2. vCore Based: Option to choose Hardware, Memory and CPU. This will be straight forward model for on-prem shifting as we can choose same CPU and Memory as on-prem. This is recommended option from Microsoft.