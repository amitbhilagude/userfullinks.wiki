	1. Basics
		a. Network Scenarios 
			i. Acess site over internet 
			ii. Geographical Location organisations use common network 
			iii. On-prem and cloud connection 
		b. Public IP
			i. To acess service over network 
			ii. DNS: Friendly name map with public IP
			iii. Machines in organisations 
				1) Public IP is not required if don't want to acess over network 
				2) Assign private IP range
				3) NAT is used for internet acess, Similar to application gateway 
		c. DMZ
			i. Group of machine exposed over internet 
		d. Routing
	2. Vnet
		a. Range IP address
                     1. Virtual network IP Range uses CIDR notation. e.g. 10.2.1.0/24 will allow all ip rages 10.2.1.0 to 10.2.1.255
                     2. Commonly used ranges 
                         1. 10.0.0.0 to 10.255.255.255.255 (10/8 Prefix)
                         2. 172.16.0.0 to 172.31.255.255 (172/16 Prefix) 
                         3. 192.168.0.0 to 192.168.255.255 (192.168/16 Prefix)
                     3. No of available IPS(Azure reserves some IPs)
                         1. /24-  255 
                         2. /25-  128
                         3. /26-   58
                          4./29-     8 
		b. Subnet is segment of vnet
	3. Connectivity
		a. Full connecivity in subnet of same vnet
		b. Vnet within region require vnet peering (Allowed upto 500)
		c. vnet cross region require backbone setup called Global Vnet Peering
		d. Spoke to spoke communication. each vnet should connect to all other Vnet. it is not best practice however it is possible using Global vNet peering, Site to Site VPn, express route or Network Virtual Appliance(NVA)
	4. Network Security Group
		a. Allow traffice between Vnets
		b. Options to allow traffice
			i. IP address
			ii. Protocal type
			iii. NSG tags
	5. Application Gateway 
		a. Redirect traffic to specific listener 
		b. Front End Tab:  Front end IP address. Option set WAF here.
		c. Backend Tab : App service, VM etc.
		d. Configuration: Create to rules to mapping between Front end and backend e.g Add HTTP setting and app service
		e. Required separate subnet for application gateway
	6. Load balancer
		a. Internal
		b. External
	7. Traffic Manager
		a. Configuration
		b. Endpoints
		c. Types
			i. Geographical
				1) It can have nested endpoints, as it will be only one end points in one region can be redirected with another traffic manager to redirect another cities in same region
			ii. Weightage
			iii. Round Robin
	8. Azure Front door
		a. Good for without DNS and alternative for http
	9. Service Endpoint
	10. Layer 7  Concept
	11. Azure CDN
	12. Site to Site VPN
		a. On-prem to azure connection
		b. Need to purchase on-prem VPN gateway device
		c. Azure VPN gateway configured
		d. Traffice goas over internet but encrypted format
		e. Forced Tunniling
	13. Azure WAN
		a. Multiple on-prem(office in different locations) connect to Azure
	14. Express Route
		a. Point to Point ethernet with exchange provider
		b. Any to Any
		c. Forced Tunneling
		d. Cost involved
			i. Expressroute
			ii. Express route gateway
			iii. Egress
			iv. Service provider
		e. Route filter
               https://azure.microsoft.com/en-in/blog/expressroute-or-virtual-network-vpn-whats-right-for-me/
	15. Network monitoring
		a. Azure Monitor
		b. Azure Network watcher
			i. Enable region specific
			ii. Add as extension for service
			iii. Good Option to validate connection, allow specific ip etc.
Topology