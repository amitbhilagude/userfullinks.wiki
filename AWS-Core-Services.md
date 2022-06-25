1. Core Resources
  1. AWS Management Console(Azure Portal)
  2, AWS CLI(Azure CLI or PowerShell)
     1. Access key can be generated in AWS Management Console and it is used AWS CLI. Azure doesn't have this option. Instead, Azure AD App is used.CLI will have a profile with this access key and for every Azure CLI call, is passed.
  4. Elastic BeanStock ->Azure App Service
  5. AWS Lambda -> Azure Function
  6. CDN and Networking
  7. Virtual Private Cloud -> Vnet in azure
  8. Direct Connect -> Express Route
  9. Route 53 -> Azure DNS and Traffic manager

AWS Software Development KIT(SDK)
2. User Types
   1. Root user: First user which is creating while activating AWS subscription and selected the support plan during the activation process.
   2. IAM User:
3. Compute Services
   1. Amazon EC2(Elastic compute2) ->VMs into Azure
      1. Instance Type
         1. General-Purpose -> Same in Azure
         2. Compute, Memory, and Storage Optimised -> Same in Azure
         3. Accelerated computing -> GPU in Azure
         4. Amazone Machine Image(AMI) -> OS Image in Azure
      2. Purchase Option
         1. VMs configuration is based on vCore(CPU), Memory and OS Type(Linux or Windows) e.g. T, M, I and P series
         2. On-demand(Create when necessary charge based on hours running), Reserved(Reserve instance for 1-3 years), Saving plan(Similar to Reserved but applicable not on only VMs but other cloud offering like BeanStack and Lambda, Spot(Cheapest option with biding option) and dedicated options(Dedicated instances)
   2. BeanStack  -> App services in Azure
      1. Advantages
         1. PaaS offering
         2. No operation overhead
         3. Built-in deployment and monitoring capabilities
   3. Lambda -> Azure Function in Azure
      1. Serverless offering with pay-as-go.


