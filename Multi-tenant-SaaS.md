1. Tenancy Patterns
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
      1. It combination of pattern 4 and 5.
      2. Gives flexiblity to move any tenant from pattern 4 or 5 or vice cersa

 