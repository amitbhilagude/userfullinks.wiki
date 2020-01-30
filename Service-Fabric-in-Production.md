1. Cluster security
    1. Node-to-Node Security
        1. Use of x.509 Certificate and needs to install on every node. Use Azure Key Vaults.
        2. Recommended option is RBAC.
    2. Node-to-Client Security
        1.  Recommended option is RBAC.
    3. Network Security
        1. Create Isolated environment and use reverse proxy for public network communication
    4. Application Security
2. Recommendation
    1. Not to use azure portal for Cluster creation but ARM Template
    2. Create new resource group
    3. Use Azure Key Vault for certificate
    4. Separate vNet
    5. Use of ARM templates. Use powershell if not possible with ARM templates.
3. Steps
    1. Scripts download https://github.com/aloneguid/pluralsight-using-azureservicefabric-in-production
    2. Install Microsoft Service fabric SDK, PowerShell, Visual Studio code with Azure Resource Manager Tool
        (display ARM template as Tree) and Powershell extensions.
    3. Run Powershell Scripts from M2 folder. m2.ps1  
         1. Checks if azure account is already logged in. If not, Run Azure-rm-account to login.
         2. Checks if Resource group is already exist, If not, It create new resource group. Update resource group name.
         3. Checks if Key vault is already created, if not new Key vault will be created.
         4. Create self-signed certificate and upload in Key-vaults (Only recommended for Dev and Test).
            Need to purchase from certificate authority for Prod. It will upload certificate in Key vaults.
         5. Invokes ARM Templates minimal.json to create resources. (Use only for Single node)
              1. Creates Virtual Machine Set
               2. Creates storage accounts for logging and dignosis.
               3. Creates Virtual network for cluster.
               4. Creates load balancer
              5. Creates Public IP address.
              6. Create cluster with single node.
         6. Validate Cluster is created. Manual check and Run script to check. 
     4. Plan Cluster Capacity
         1. Durability and Reliability types
             1. Need to decide during cluster creation.  It has types Silver, Bronze, Gold and Platinum. 
                 It has predefined nodes count.
             2. Decide based on basic testing and keep 20% more.
            3. Decide node types and Number of Nodes.. Recommended to have multiple node types in Prod.
                 Node types: identical machine with similar CPU, hardware and memory.
     5. Run Powershell and Minimal.json from M3 folder for Silver Durability and Reliability plan.  (5 nodes)
     6. Test application
             1. Download Test application from 
                         https://github.com/aloneguid/pluralsight-using-azureservicefabric-in- 
                   production/tree/master/TestApp/Pluralsight.SfProd 
              2. Run testapp.ps1 to deploy application in cluster.
      7. Create reverseproxy to enable external access.
              1.  Use Traefik Router to enable. It is another application needs to host in Service Fabric.
                      Download Traefic router package (officially supported by microsoft.
              2.  Update latest package under 
                        https://github.com/aloneguid/pluralsight-using-azureservicefabric-in- 
                      production/tree/master/Traefik/TraefikPkg
               3. Run traefik.ps1 from root path and it will deploy application in service fabric. 
                     Application can open using ports mentioned Service fabric.
                4. Update load balancer rule in mimimal.jsonto allow this application.
                5. Update servicemenifest.xml in test application. It allows to create entry in Traefic application.
                6. Run application to check if it works.


       8.  RBAC
              1. Download latest AAD tool and copy it https://github.com/aloneguid/pluralsight-using-azureservicefabric-in-production/tree/master/M4
              2. Run prepare app script from M4 to register apps in Azure AD. prepareapps.ps1
              3. Add users in Admin and users roles for cluster app.
              4. Update ARM template under M4. refer onenode.json for single node. 
                     Refer Production.json which has everything configured for PROD.
       
4. Cluster Monitoring
           1. Cluster Monitoring using log analytics
             Update existing ARM template for deploying log analytics. Refer onenode.oms.json from M6 folder.
           2. Update Windows update monitoring in log analytics.
           3. Check service fabric performance and open log analytics for further query drill down
5. Application Monitoring using Application Insights
6. Scaling
    1. Manual Scaling of Virtual Machine Scale Sets
    2. Auto scaling of Virtual machine scale sets.

               