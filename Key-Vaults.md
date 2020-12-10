1. Overview
   1. Used for storing Keys, Secrets, or Certificates.
   2. Usecases
      1. Data Protection
         1. Data in Rest needs to be encrypted with Key
         2. Data is Transit needs to be encrypted with Key
      2. Encryption
         1. Client-Server communication should be encrypted using an SSL certificate
      3. Application Security
         1. Store secrets in one place instead of config file
         2. Certificate storage in one place and easy to renew
2. Storage Account Management
    1. Create a new Key Vault of type Standard or Premium plan. The premium plan will give access to Hardware Security Model(HSM)
    2. Grant Access Principal Permission to Storage account types permission to the newly created instance of Key Vault. That means the new Key vault instance should be able to perform an operation on the storage account with the permission mentioned.
    3. Create a role assignment with Key vault application Id, Role definition name, and scope as Storage account id.
    4. Add Key Vault as a Managed storage account. Here we will be adding more details like which is active key(Primary key), regenerate key after x days
3. Role-Based Access Control (RBAC)
    1. Create contributors, Owners and Readers roles. The difference between contributors and Owners is Contributor can't assign a role to any user
      