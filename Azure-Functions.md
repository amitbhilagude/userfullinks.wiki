1. Overview
   1. Run a small piece of code without worrying about infrastructure.
   2. Serverless Application
   3. Supports multiple langauges C#, Java,Javascript, Python, Powershell
   4. Pay per code run. e.g. Consumption plan pricing model
   5. Protect HTTP trigger function with OAuth by integrating with Azure AD etc. 
   6. Support Stateful serverless architecture e.g. Durable function
   7. Function runtime is opensource and available at Github
2. What can I do with the Functions
   1. HTTP: Run code based on HTTP requests
   2. Timer: Schedule code to run at predefined times
   3. Azure Cosmos DB: Process new and modified Azure Cosmos DB documents
   4. Blob storage: Process new and modified Azure Storage blobs
   5. Queue storage: Respond to Azure Storage queue messages
   6. Event Grid: Respond to Azure Event Grid events via subscriptions and filters
   7. Event Hub: Respond to high-volumes of Azure Event Hub events
   8. Service Bus Queue: Connect to other Azure or on-premises services by responding Service Bus queue messages
   9. Service Bus Topic: Connect other Azure services or on-premises services by responding to Service Bus topic messages
3. Function Plans
   1. Consumption Plan: Pay for code run time
   2. Premium Plan: Keep prewarmed instanced and pay for them. Any additional resource require will pay based on their code run
   3. App Service Plan:  Run your functions just like your web apps. If you use App Service for your other applications, your functions can run on the same plan at no additional cost.