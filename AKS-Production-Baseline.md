1. AKS Private Cluster
   1. Private clusters will not allow access to Kubernetes APIs. Which will provide high-level security.
   2. This will require additional implementation on deploying the application. e.g. We may need to setup DevOps Agent in VM which is part of same vnet.
   3. Alternate option is to create a public cluster but put Firewall restrictions e.g. DevOps IP Address