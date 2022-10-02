1. Basics
   1. Network Scenarios 
      1. Acess to site over the internet 
      2. Geographical Location organizations use common network 
      3. On-prem and cloud connection 
   2. Public IP
      1. To access service over a network 
      2. DNS: Friendly name map with public IP
      3. Machines in organizations 
	 1. Public IP is not required if you don't want to access the network 
	 2. Assign a private IP range
	 3. NAT is used for internet access, Similar to the application gateway 
   3. DMZ
      1. Group of machines exposed over the internet 
		
2. VNet
   1. Range IP address
      1. Virtual network IP Range uses CIDR notation. e.g. 10.2.1.0/24 will allow all IP rages 10.2.1.0 to 10.2.1.255
      2. Commonly used ranges 
         1. 10.0.0.0 to 10.255.255.255.255 (10/8 Prefix)
         2. 172.16.0.0 to 172.31.255.255 (172/16 Prefix) 
         3. 192.168.0.0 to 192.168.255.255 (192.168/16 Prefix)
      3. No of available IPS(Azure reserves some IPs)
         1. /24-  255 
         2. /25-  128
         3. /26-   58
         4. /29-     8 
  2. A subnet is a segment of vnet
3. Connectivity in Azure
   1. Full connectivity in the subnet of the same vnet
   2. Vnet within the region in the same subscription or different subscription requires VNet peering (Allowed up to 500). I 
Another option is to use VPN Gateway as a connection point for both VNets.This option will be used when there requirement for high bandwidth and low latency. It will result in more cost due to VPN Gateway pricing. 
   3. Vnet in cross-region requires a backbone setup called Global Vnet Peering. It will also support VPN Gateway same as Point 2. Note: Sometimes VPN Gateway is cheaper than Global VNet Peering for scenarios like you want to geo-replication in 2 regions and it is on schedule, Global VNet Peering cost is based on inbound and outbound traffic however VPN Gateway cost is based on hour and only for outbound traffic.
   4. There are many network topology types. One type spoke to spoke communication where each vnet should connect to all other Vnet. it is not best practice.
4. Network Security Group
   1. Allows filtering traffic between Vents
   2. Options to allow traffic
      1. IP address
      2. Protocol type
      3. Service tags
5. On-Prem Connectivity
   1. Point to Point
      1. Connection between App service and on-prem machine using Hybrid Connection Manager
      2. Traffic goes over the internet but in an encrypted format
   2. Site to Site VPN
      2. Need to purchase an on-prem VPN gateway device
      3. Azure VPN gateway configured on Cloud
      4. Traffic goes over the internet but in an encrypted format
   3. Point to Site VPN
      1. Single server/machine is used on On-Prem to connect to Azure. The on-Prem machine will communicate through that server only to Azure
      2. On-Prem VPN Gateway device is not required
      3. Good option when only a few on-prem servers required to communicate to Azure 
      4. Traffic goes over the internet but in an encrypted format
   4. Express Route
      1. Traffic never goes over the internet.
      2. High Speed and bandwidth connectivity.
   5. Azure WAN
      1. Multiple on-prem(office in different locations) connect to Azure
6. Application Gateway 
   1. Redirect traffic to specific listener 
   2. Front End Tab:  Front end IP address. Option set WAF here.
   3. Backend Tab: App service, VM etc.
   4. Configuration: Create to rules to mapping between Front end and backend e.g Add HTTP setting and app service
   5. Required separate subnet for application gateway
   7. L7 load balancer good for HTTP, session, cookie-based traffic
7. Load balancer
   1. Internal
   2. External
8. Traffic Manager
   1. Configuration. DNS-based load balancer. checks the health endpoint of the backend service.
   2. Endpoints
      1. Types
	 1. Geographical
	    1. It can have nested endpoints, as will be only one endpoints in one region that can be redirected with another traffic manager to redirect other cities in the same region
	 2. Weightage
	 3. Round Robin
         4. Priority
   3. Traffic monitoring can be done using the Traffic View feature. It shows how traffic flows geo graphically.
9. Azure Front door
	 1. Good for without DNS and alternative for HTTP. Global load balancer
9. Service Endpoint vs Private endpoint
10. Layer 7  Concept
11. Azure CDN
15. Network monitoring
    1. Azure Monitor
    2. Azure Network watcher
       1. Enable region specific
       2. Add as an extension for service
       3. Good Option to validate the connection, allow specific ip etc.
16. Network Topology
    1. Spoke to Spoke
    2. Hub and Spoke