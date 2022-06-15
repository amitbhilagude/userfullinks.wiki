1. Core Resources
   1. AWS Management Console(Azure Portal)
   2. AWS CLI(Azure CLI or PowerShell)
      1. Access key can be generated in AWS Management Console and it is used AWS CLI. Azure doesn't have this option. Instead, Azure AD App is used.
      2. CLI will have a profile with this access key and for every Azure CLI call, is passed.
   3. AWS Software Development KIT(SDK)
2. User Types
   1. Root user: First user which is creating while activating AWS subscription and selected the support plan during the activation process.
   2. IAM User:
3. Compute Services
   1. Amazon EC2(Elastic compute2) ->VMs into Azure
      1. Instance Type
         1. General Purpose  -> Same in Azure
         2. Compute, Memory, and Storage Optimised  -> Same in Azure
         3. Accelerated computing  -> GPU in Azure
      2. Amazone Machine Image -> OS Image in Azure
   2. Elastic BeanStock ->Azure App Service
   3. AWS Lambda -> Azure Function
4. CDN and Networking
   1. Virtual Private Cloud -> Vnet in azure
   2. Direct Connect -> Express Route
   3. Route 53 -> Azure DNS and Traffic manager