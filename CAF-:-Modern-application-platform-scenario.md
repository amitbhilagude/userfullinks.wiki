1. Azure has many offerings to host Modern Applications. Decisions need to be taken based on below strategic question.
   1. Does your application require Custom Runtime or Cloud Runtime? Runtime is based on an underline framework required to run your application e.g. ASP.Net Core runtime. Custom runtime is an option to choose or set up your runtime e.g. VMs in Kubernetes or container have the flexibility to choose your custom runtime however App services will have cloud runtime which is predefined to select during creation.
   2. Does the application require the custom operation or Operations provided is the cloud is preferred? Custom operation where your responsibility to monitor or deploy it. When it is Cloud preferred is called CloudOps then the Cloud provider will have features to monitor it. e.g App Services.
   3. At which location, the application needs to be hosted? Will it be public cloud, private cloud, or at edge location e.g.Azure App service only available in the public cloud?
   4. How workload is shared? Does it require a dedicated workload or shared? 
2. Azure offering to host the Modern Applications. All have different features based on the above questions. Detailed comparison is [here](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/aks/azure-products)
   1. Azure App Service
   2. Azure Stack HCI
   3. Azure Stack HCI for AKS
   4. Azure Kubernetes Service (AKS)
   5. Azure Arc for Kubernetes
   6. Azure App Service on Kubernetes with Azure Arc
3. Strategy
   1. Use CAF Strategy Methodology. [Link](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/strategy/)
   2. Use [strategy and plan template](https://raw.githubusercontent.com/microsoft/CloudAdoptionFramework/master/plan/cloud-adoption-framework-strategy-and-plan-template.docx) template