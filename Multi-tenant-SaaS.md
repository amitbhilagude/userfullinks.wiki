1. Tenancy Patterns: https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns
   1. Standalone single-tenant app with single-tenant database
      1. Each app instance is installed in a separate Azure resource group.
      2. Each tenant database is deployed as a single database
      3. Separate isolation of app and database
   2. Multi-tenant app with database-per-tenant
      1. One app instance is installed
      2. Database per tenant is created
      3. Provides database isolation and flexibility of changing schema per tenant.
      4. Elastic pool is the best option for this scenario.
   3. Multi-tenant app with multi-tenant databases
      1. One app instance is installed
      2. Multiple databases are created however there is no isolation of Tenant per DB
      3. Row-level security is used to make sure specific tenant data is retrieved
   4. Multi-tenant app with a single multi-tenant database
      1. One app instance is installed
      2. One Database is created
      3. Row-level security is used to make sure specific tenant data is retrieved
   5. Multi-tenant app with sharded multi-tenant databases
      1. one app instance is installed
      2. Multiple databases are created and isolation is managed through database shard.
      3. Each tenant will have one shard.
      4. Additional application catalog Database is required to map tenant and Shard
   6. Hybrid sharded multi-tenant database model
      1. It combination of patterns 4 and 5.
      2. Gives the flexibility to move any tenant from pattern 4 or 5 or vice versa
2. Best Practices Multi-tenant app with a single multi-tenant database
   1. Use of Elastic pool with Autoscale feature enabled.
   2. Automatate all Database management tasks e.g. Tenant or DB provisioning
   3. Provisioning Database and schema will be done using the Elastic Database Client Library
   4. One dedicated database for Catalog DB. It can have details about the Tenant, the Plan associated with it, Performance we would be having. Schema change versions.
   5. Monitoring and Alerting of Database and App will be done using Azure Monitor
   6. Geo distributed tenant DBs
   5. Auto-provisioning Elastic pool if we reach the 500 DB
   6. Pre provisioning DB. Reserve some DB so that tenant onboarding will have less latency
   7. Managing Schema change using Elastic job
   8. Point In Time Restore(PITR): Recover specific tenant data for any failure
   9. Tenant Self service where restore data from the specific date for a specific date using the self-service option
   10. Disaster recovery and restoring a large number of DBs from the Geo-replication region
   11. Cross Tenant Analytics: Query across cross tenants and ETA
   12. Tenant Database connection via the catalog. To avoid database bottleneck use Elastic Database client library which will cache connection string per location and avoid a round of DB per location. Scenario explained here https://www.youtube.com/watch?v=jjNmcKBVjrc&t=1 at 59 minutes.
   13. Use of custom ARM template to provision Tenant and DB in a few mins.
2. Multitenant App with Database per Tenant Overview
    1. Catalog database is going to be a bottleneck and it also needs to have isolated information for each tenant. It needs to be implemented using the Elastic pool client library and RLS.  A more detailed understanding is here:https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-elastic-tools-multi-tenant-row-level-security. It also has sample example and entity framework implementation. It uses session context and also needs to apply RLS.. There is also more details about Elastic client pool library and Entity framework integration  is here https://docs.microsoft.com/en-us/azure/azure-sql/database/elastic-scale-use-entity-framework-applications-visual-studio
    2. To implement the above change to all tables there is a best practice guideline as mentioned here https://techcommunity.microsoft.com/t5/sql-server/apply-row-level-security-to-all-tables-helper-script/ba-p/384360
    3.Tenant will require below additional features. All Details are mentioned here https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-dbpertenant-wingtip-app-overview
       1. Provision new tenant and register that tenant in Catalog DB
       2. Restore a single tenant
       3. Manage DBschema
       4. Manage and Monitor DB Performance.
    4. There are few more features but not a high priority for now
       1. Cross tenant query for reporting
       2. Extract Data from tenant
     5. Elastic pool library details
https://docs.microsoft.com/en-us/azure/azure-sql/database/saas-dbpertenant-provision-and-catalog
   
 

 

 