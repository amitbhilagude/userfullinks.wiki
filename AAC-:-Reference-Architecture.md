1. Reference Architectures
   1. [Web](https://learn.microsoft.com/en-us/azure/architecture/browse/?azure_categories=web)
1. Multi-region load balancing with Traffic Manager and Application Gateway
   1. [Scenerio](https://learn.microsoft.com/en-us/azure/architecture/high-availability/reference-architecture-traffic-manager-application-gateway): Web Application contains Web Tier, Business Tier, and Data Tier hosted in VMs with the requirement of high availability.
   2. Solution deployment into 2 regions with Active-Active or Active-Passive Strategy.
   3. Traffic manager routes traffic between two regions based on Backend Service Health. The traffic manager does the routing based on DNS queries. Actual traffic never routes through the traffic manager like another load balancer. Once the client gets DNS it creates a connection directly with that service. Azure Front Door is an alternate option here as it HTTP traffic.
   4. Application gateway is deployed in all 3 zones. Note: Each region has VMs deployed in all 3 zones. WAF is enabled for the app gateway. 
   5. VMs are created using VMSS one for each tier and deployed in a separate subnet.
   6. Application Gateway load balances traffic for Web Tier VMs. Then it reaches the Internal L4 Standard Load balancer, which load balances traffic to the Business Layers. Then it again reaches Internal L4 Standard Load balancers which load balances Traffic to the Data layer.
   7. SQL on VMs is deployed in the Data layer. They are in an availability group and use a distributed network name (DNN) to route traffic to the [availability group listener](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-overview) for load balancing. This is particularly used for SQL on VMs.
2. Build secured, high-performance, and dedicated Tenant Web Application and deploy it securely.
   1. [Scenrio: ](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/apps/fully-managed-secure-apps)
   2. ASE is used which is a dedicated tenant hosted in virtual networking and ILB.
   3. Traffic coming from the internet will route to the App gateway with WAF and then route the internal load balancer.
   4. You can have subnets in one vnet with app gateway in one subnet, ASE in another, etc.
   5. To deploy an application that is part of Vnet, Azure DevOps Agents needs to be installed on one VM, which is part of the same subnet.
   6. You can extend on-prem connectivity using Express route or Site to Site with Azure Gateway and VPN gateway for the same vnet.
   7. Managing the certificate of ILB of ASE is challenging, you need to follow the recommendation mentioned in the above link.
3. Azure App Service and Azure Functions considerations for multitenancy
   1. [Scenerio:](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/service/app-service). Support of multi tenancy i.e. Different subdomains per tenant.
   2. This requires a decision about how tenants are getting hosted in App services. Possible options are
       1. Single App services and single code and decide route requests based on domain to identify the tenant.
       2. Multiple app services (one for each tenant) and shared plan. 
       3. Multiple app services and dedicated plan per app service.
   3. This will require a wildcard certificate to be used in the Azure front door or application gateway and the request will route to the backend services. For example, Azure Front Door can be configured to modify the request's Host header. The original Host header sent by the client is propagated through the X-Forwarded-Host header, and your application code can use this header to map the request to the correct tenant.
4. Multi-tenant options
    1. [Scenerio](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/map-requests) Approach to map multi-tenant applications.
    2. Possible options are
       1. Custom domain
       2. The URL path structure, such as https://app.contoso.com/tailwindtraders/.
       3. A query string in the URL, such as https://contoso.com/app?tenant=tailwindtraders.
       4. A custom HTTP request header, such as X-Tenant-Id: tailwindtraders.
    3. Performance issue
       1. Custom domain approach will have a performance issue as the options Azure Front door or Application gateway can route requests using Host.
       2. Other options required a Tenant mapping database. Which will impact performance if every request needs to be validated. An option could be the use of Highly scaled DB like cosmos, Introducing Redis cache, or Session affinity functionality where requests will be validated only once.
5. Connectivity SQL DB
    1. [Scenerio](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/private-web-app/private-web-app) Access SQL DB securely by App Services.
    2. Azure App Service Virtual Networking Features
       1. App Service endpoint is publicly available and you can use IP restriction here.
       2. App Service Virtual networking feature is used only to make outbound calls from your app into your virtual network. The virtual network integration feature has two variations:
          1. Regional virtual network integration
              1. When you connect to virtual networks in the same region, you must have a dedicated subnet in the virtual network you're integrating with.
          2. Gateway-required virtual network integration
              1. When you connect directly to virtual networks in other regions or to a classic virtual network in the same region, you need an Azure Virtual Network gateway created in the target virtual network.
    3. Access of DB by App Service you can use a private endpoint or service endpoint by choosing one of the above variations. Please note SQL by default has a firewall enabled and will not have access to DB so choosing a private endpoint or service endpoint will give access to DB from the app service.
6. Multi-tenancy in AKS
    1. [https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/service/aks](Scenerio) Isolate Tenant in AKS
    2. Options for isolating Tenant in AKS
       1. Control pane isolation using namespace
       2. Data plan Isolation
          1. Network Isolation
          2. Storage Isolation
          3. Node Isolation 

 
     