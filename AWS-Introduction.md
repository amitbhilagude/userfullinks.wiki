1. Core Resources
   1. AWS Management Console(Azure Portal)
   2. AWS CLI(Azure CLI or PowerShell)
      1. Access key can be generated in AWS Management Console and it is used AWS CLI. Azure doesn't have this option. Instead, Azure AD App is used.
      2. CLI will have a profile with this access key and for every Azure CLI call, is passed.
   3. AWS Software Development KIT(SDK)
2. User Types
   1. Root user: First user which is creating while activating AWS subscription and selected the support plan during the activation process.
   2. IAM User: