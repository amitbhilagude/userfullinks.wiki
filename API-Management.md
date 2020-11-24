1. Azure API Management overview
   1. Works as Gateway for Backend APIs
   2. Developers can user developer portal for testing API using pages
   3. Integration with Azure AD for B2B and B2C
   4. Defining quotas for caller and throttling
   5. Usage reports and Monitoring
   6. IP filtering. mocking
   7. Set response cache for specific time either in built in APIM cache or External cache called Redis
   8. Azure API versioning
   9. Secure API using OAuth 2.0 and OpenIdConnect
2. Components
   1.  API Gateway
       1. Accepts Calls From Client and Redirect request to Backend API.
       2. Authentication Mechanism
       3. Usage quota and call rate limit
       4. Logs API call
       5. Usage reports and monitoring
   2.  Azure Portal
       1. Admin Portal for API Management
       2. Define or Import backend API schema
       3. Logical APIs packaging in Products
       4. Setup policies and quota(how different this with API gate quota)
Deployment
       2. Manage Users
       3. Monitoring
   3.  Developer Portal
        1. Subscribe to API key
3. APIs and Operations
4. Product
   1.  Open and Protected, Developers needs to subscribe.
5. Groups
   1.  Administrator
   2.  Developers
   3.  Guests
6. Pricing(Very expensive: Dev plan starts from 3K rs Per month)
   1. Consumption plan: Pay as go for number of request but very limited in feature e.g. No developer portal, no external cache or no AD intergation
   2. Developer portal: 
   3. Basic Plan
   4. Standard Plan
   5. Premium plan

  