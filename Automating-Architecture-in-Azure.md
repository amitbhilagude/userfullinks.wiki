1. Azure Automation Service
   1. Service to automate the Tasks, and Processes in Azure and On-Prem.
   2. It is supported by Cross cloud(Azure, AWS, etc.), Cross Environment(Azure, On-Prem, Hybrid), Cross Platform(Windows, Linux), Cross Language(Powershell, Python, Bash)
   3. Step to create this service is to create an Automation account first. It is a top-level resource. Account should be closer to or same region as other Azure resources. This account will be as classic(This type will use ASM APIs) or Run as(This type will use ARM APIs)
   4. Azure Automation service can be used to update the IaaS activity e.g. VM patches
2. Azure Automation Runbook
   1. Host the scripts like Powershell can schedule it.
   2. It can have parent-child relationships
3. Assets
   1. Shared artifacts can be used across Runbook
4. Credential and Certificates
   1. Keep the credentials and Certificates to be used by Runbook for integrating with another service
5. Connections
   1. Used to create a connection with another service e.g. Any other Azure resource will have a connection created using a Service Principal
6. Webhooks
   1. Can be triggered based on HTTP endpoint. 
   2. you can also trigger runbook using Webhook by configuring it in certain alert conditions.