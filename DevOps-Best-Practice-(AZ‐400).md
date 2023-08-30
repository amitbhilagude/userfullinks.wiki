1. Analysing Metrics
   1. Create a Dashboard and Check Metrics in Azure Monitor
   2. Set Application Health Endpoints into Azure Application Insights Availability test. Further, Create alerts or Actions on those tests
   3. Create baseline metrics. The best way to start the Baseline metrics is to go though Azure Monitor Insights, E.g. Application that has an App insights dashboard, Go through individual resources, etc. 
   4. Use the above baseline Metric for performance testing to see the difference.
   5. Azure Monitor and App insights allow you to set a different alert. Those alerts can be static and dynamic. Static alert has a fixed value e.g. CPU goes higher with % trigger the alert however dynamic uses Machine learning and detects automatically when to set the alert. 
   6. Azure Monitor also has smart detection feature to give a recommendation based on the machine learning
   7. Azure Application insights support dependency map can help to find out all calls from different system and failure rate 
2. Source Control Strategy
   1. Two Options Github and TFVC. Recommended is Github
   2. Repository sharing with Submodules: Submodules is best option in case you need to reused another repo e.g. Build script is one repo and every repo needs it then you create submodule
3. Branching strategy
   1. Policies must be set in terms reviewer, restrictions etc.
   2. Three options for Branching strategy: Trunk based, Feature(Task) based and release based. First one is used for small team, second one is good for CI\CD and medium size, third one is good for large team which different code per customer.
5. Repository Strategy
   1. Handling Large repository
   2. Branch policies and Security
   3. Branch lock and restrictions
   4. Rollback or reset is reset particular commit which will overwrite all above commits and you will never see them again in history
   5. If the branch is deleted, you can restore it but the only way to restore it to search with the exact name.
6. Versioning Strategy
   1. Use of semantic versioning Major.Minor.patch-tag
7. Build Pipeline Automation
   1. Recommended tools for security scanning checkmark or Snyk or WhiteSource Bolt or Black duck
   2. Test automation Unit testing, functional testing e.g. Individual microservice, Integration testing and UI testing using salenium
   3. Code coverage. Available in Visual studio as well as task in Build pipeline in C#. Alternate option is sonarqube

   