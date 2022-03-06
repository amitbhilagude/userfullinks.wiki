1. Cloud Adaption Framework(CAF) is a guide for organizations to move into Cloud. https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/get-started.
2. Starting your cloud journey
   1. What objective do we want to achieve to migrate into clouds. Document them as this is the key to the cloud adaptions.
   2. Motivations to migrating to Cloud
       1. Examples
          1. Reduced the CAPex cost and operational overhead.
          2. Business grows exponential and needed supported infrastructure setup 
          3. Increased agility
          4. Improve technical Ability.
          5. Better integrations between systems and reduce Maintainance.
      2. Expected Business Outcome after migrating into Cloud examples
          1. Increase sales
          2. Improve Customer relationship
          3. Mobile access to customers
      3. Identify Stakeholders
         1. It is important to identify stakeholders and team who needs to be involved
         2. Input from the team and adapting them is important.
      4. Measure success
        1. Define metrics on this and validate it with expected and actual.
   2. Defining Migration Strategy
      1. Technical team needs to create a plan before its migration.
      2. Review Digital Estate
         1. Analyse all existing infrastructure like servers, storage, networking, OS, etc., and document it well.
      3. Who is responsible for what, Create metrics and built a team.
      4. Identify the skills gap and create a plan.
      5. Engage with Microsoft Partner
      6. Create Tasks and manage them through tools like Azure DevOps. Iterate them and do the T-shirt sizing.
      7. Perform data audit to type of data and storage required.
   3. Choose your right first Project
      1. 1st Project is an exercise project which will help to learn and adapt to the plan.
      2. Consider end-to-end migration of this project including data and up and running in cloud dev environment.
3. Becoming Azure Ready
   1. Organising Resources
      1. Create Resource Management Hierarchy in Azure 
         1. Management Group
         2. Subscriptions
         3. Resource Group
      2. Set the Naming standards for resources with ops and business naming conventions
      3. Use of Resource tag to support query or billing details 
      4. Adding policy to restrict creating some resources or location etc.
      5. Use Role-based access control
      6. Cost management
         1. Analyse cost
         2. Budget and configure alerts
         3. Optimise resources using recommendations
         4. Invoice and planning
      7. Monitoring
         1. Azure monitor
         2. Azure Service health
         3. Azure Advisor: Provides recommendations on performance, security, etc.
         4. Azure Security center
         5. Application insight
4. Begining your Azure Migration
     1. Migrations Patterns
         1. Re-host: Lift and shift scenario where on-prem applications are hosted in Azure VMs.
         2. Refactor: Minimal code changes e.g. Support cloud DB may require some development on DB connection
         3. Rearchitect: Rearchitect some functionalities to support and improve it. 
         4. Rebuild: Build everything from scratch.
     2. Azure Migrate
         1. Cloud offering which has a collection of migration tools to assess(Discovery phase) and help the migration.
         2. It will assess the existing on-prem resources and give the recommendation on cloud offering along with the calculated cost associated with it.
         3. Tools in Azure Migrate
             1. Servers - importing on-prem server configuration in standard template and tool will analyze the existing resource and give the VMs recommendation along with the cost.
             2. Databases - Available to in Azure Migrate is Azure Migrate Database assistance and Azure migration service
             3. WebApps
             4. Databox - Azure offering with offline or online options.
             5. VDI
         4. Create a project in Azure migrate in the above tool then it gives the option to asses or Performs migration
4. Innovate
5. Govern
6. Organise
7. Secure
8. Manage          
9. Cloud Adaption Scenerios
   1. Choose your scenario
      1. Hybrid and Multi-Cloud scenario
         1. Hybrid(On-Prem or On-Prem Cloud) and Multi-Cloud(Solution is different cloud like Azure and AWS) with minimum vendor lock-in
         2. Hybrid cloud e.g. Edgework and public cloud
         3. Multi-cloud gives the flexibility to choose service offerings from any region of any cloud provider with pricing.
      2. Modern Application Platform scenario
      3. SAP Adapton scenario
      4. Desktop Virtualization
      5. Cloud Adapton for the retail industry
   2. Cloud Adapton Anti-pattern (To be done)
      1. Pattern should we avoid
   3. Align Foundations (To be done each foundation)
      1. Base to prepare before adapting to the cloud
   4. Accelerate Adoption (To be done each detail)
      1. Option to accelerate the adoption as it will be a new change
   5. Improve Control (To be done each detail)
      1. These guides help you align people and improve operations to develop your cloud operating model.
   6. Establish Team
      1. Setup different teams to establish the Cloud Adoption Framework


