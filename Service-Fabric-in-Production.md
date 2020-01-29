1. Cluster security
    1. Node-to-Node Security
        1. Use of x.509 Certificate and needs to install on every node. Use Azure Key Vaults.
    2. Node-to-Client Security
    3. Network Security
        1. Create Isolated environment and use reverse proxy for public network communication
    4. Application Security
2. Recommendation
    1. Not to use azure portal for Cluster creation but ARM Template
    2. Create new resource group
    3. Use Azure Key Vault for certificate
    4. Separate vNet
3. Steps
    1. Scripts download https://github.com/aloneguid/pluralsight-using-azureservicefabric-in-production
    2. Install Microsoft Service fabric SDK, PowerShell, Visual Studio code with Azure Resource Manager Tool and Powershell extensions.
    3. Run Scripts from M2 folder. m2.ps1 
         1. Checks if azure account is already logged in. If not, Run Azure-rm-account to login.
         2. Checks if Resource group is already exist, If not, It create new resource group. Update resource group name.
         3. Checks if Key vault is already created, if not new Key vault will be created.

