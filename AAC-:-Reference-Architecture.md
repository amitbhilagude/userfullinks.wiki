1. Multi-region load balancing with Traffic Manager and Application Gateway
   1. Scenario: Web Application contains Web Tier, Business Tier, and Data Tier hosted in VMs with the requirement of high availability.
   2. Solution deployment into 2 regions with Active-Active or Active-Passive Strategy.
   3. Traffic manager routes traffic between two regions based on Backend Service Health. The traffic manager does the routing based on DNS queries. Actual traffic never routes through the traffic manager like another load balancer. Once the client gets DNS it creates a connection directly with that service. Azure Front Door is an alternate option here as it HTTP traffic.
   4. Application gateway is deployed in all 3 zones. Note: Each region has VMs deployed in all 3 zones. WAF is enabled for the app gateway. 
   5. VMs are created using VMSS one for each tier and deployed in a separate subnet.
   6. Application Gateway load balances traffic for Web Tier VMs. Then it reaches the Internal L4 Standard Load balancer, which load balances traffic to the Business Layers. Then it again reaches Internal L4 Standard Load balancers which load balances Traffic to the Data layer.
   7. SQL on VMs is deployed in the Data layer. They are in an availability group and use a distributed network name (DNN) to route traffic to the [availability group listener](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-overview) for load balancing. This is particularly used for SQL on VMs,
     