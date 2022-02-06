1. Site Recovery
    Process of recovering site in secondary  region.
2. Site Recover Service
     Azure service which helps to provision  VMs into Secondary Regions.
3. Recover Point Objective(RPO) and Recovery Time Objective(RTO)
     RPO- Objectives from which point data is restored. E.g If RPO is set to 12 hours and if we are able to restore data 10 hour old from time it is failed then this Objectives is achieved.
    RTO- Objectives to achieve site up and running in secondary Regions.
4. Tool to analyze migration of .net Framework to .net is Portability Analyzer. Which identifies the list of assemblies not supported.
https://docs.microsoft.com/en-us/dotnet/standard/analyzers/portability-analyzer
5. Choose the right cost for Blob
    1. Hot access Tier: Highest storage costs but lowest access costs. Good for accessing often.
    2. Cool access tier: Lower storage costs and higher access costs compared to hot storage. Good for data storing for 30 days.
    3. Archive access tier: Lowest storage cost and highest data retrieval costs compared to hot and cool storage. Good for rarely accessed and stored for at least 180 days.
6. Type of Automation Testing Strategy
    1. Unit testing
    2. Smoke Testing: Quick testing and test the component interactions
    3. Integration Testing: Deep testing of each component and it's integrations
    4. Acceptance Testing by below ways in automation
         1. Blue-Green Deployment: Create a new version\environment and start redirecting traffic to another and then decommission the old.
         2. A/B testing: Similar to blue-green but this may have % user redirect to one version.
         3. Canary deployment: Feature flag. new feature available to specific groups e.g pilot users.
    5. Stress Testing\Load Testing
    6. Fault Injection:
         1. Introduce fault to the infrastructure and service. Test it if the application behaves as expected.
    7. Security Testing/Pen Testing/Ethical hacking
7. Edge Computing
    1. Edge is a strategy to extend a uniform environment all the way from the core data center to physical locations near users and data.
    2. Just as a hybrid cloud strategy allows organizations to run the same workloads both in their own data centers and on public cloud infrastructure.
         

         