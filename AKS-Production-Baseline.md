1. AKS Private Cluster
   1. Private clusters will not allow access to Kubernetes APIs. Which will provide high-level security.
   2. This will require additional implementation on deploying the application. e.g. We may need to set up DevOps Agent in VM which is part of the same event.
   3. Alternate option is to create a public cluster but put Firewall restrictions e.g. DevOps IP Address
2. Hub and Spoke Network Topology
   1. In this topology Hub vnet will have Azure Firewall, Azure Baston and VPN Gateway for on-Prem Connectivity.
   2. All other vents will have peered with Hub. which is called Spoke.
   2. One Spoke will have AKS cluster setup, it includes
      1. One subnet with App gateway which is accessible publicly.
      2. one subnet with an Internal load balancer where app gateway will route the traffic.
      3. One subnet will have an AKS cluster.
   3. End-to-end traffic flow 
      1. Inbound traffic will route the App gateway with WAF->ILB->Cluster
      2. Outbound traffic will route to the Azure Firewall.