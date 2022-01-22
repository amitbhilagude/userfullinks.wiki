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
    3. Archive access tier: Lowest storage cost and highest data retrieval costs compared to hot and cool storage. Good for rarely accessed and stored for at least 180 days,