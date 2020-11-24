sample: https://github.com/ManojNair/letskube

1. Prerequisites for setting up Local Dev environment
    1. Docker Desktop
    2. Azure CLI or (Terraform and helm)
    3. Docker SDk
2. Prerequisites for Setting up dev environment in Azure. (Recommended)
      1. Bridge to Kubernates for setting up local environment. Azure Subscription with DevOps space was recommended setup network https://docs.microsoft.com/en-us/azure/dev-spaces/configure-networking but it will be expired in 2023. Extension is available here. https://marketplace.visualstudio.com/items?itemName=ms-azuretools.mindaro
      2. Azure CLI
      3. Helm 3
      4. Visual Studio 2019 with Azure development workload and container development tool.
             https://espressocoder.com/2019/04/03/debugging-an-asp-net-core-docker-container-in-windows-and-linux/
             https://espressocoder.com/2019/06/11/getting-started-with-docker-in-visual-studio-2019/    
      5. https://docs.microsoft.com/en-us/azure/dev-spaces/how-dev-spaces-works       
3. Available tools.
    1. Azure devOps : Versioning control and build pipeline
    2. AKS Dev cluster: Development debug and run
    3. Helm chart(Installed by terraform):  Image validation and upload into ACR
    4. ACR: Uploading image
    5. Terraform: Production Cluster provising
    6. Azure Policy: Policy for AKS cluster
    7. Application Insights: Application monitoring
    8. Log Analytics: Cluster monitoring, health and real time log analytics
    9. Azure monitor: Dev and production cluster monitoring




