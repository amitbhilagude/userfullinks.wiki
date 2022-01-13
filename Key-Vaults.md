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
    1. This feature is not for storing keys but managing storage account key renewal etc.
    2. Create a new Key Vault of type Standard or Premium plan. The premium plan will give access to Hardware Security Model(HSM)
    3. Grant Access Principal Permission to Storage account types permission to the newly created instance of Key Vault. That means the new Key vault instance should be able to perform an operation on the storage account with the permission mentioned.
    4. Create a role assignment with Key vault application Id, Role definition name, and scope as Storage account id.
    5. Add Key Vault as a Managed storage account. Here we will be adding more details like which is active key(Primary key), regenerate key after x days
3. Role-Based Access Control (RBAC)
    1. Create contributors, Owners, and Readers roles. The difference between contributors and Owners is Contributor can't assign a role to any user
4. Key Vaults Objects
    1. Keys
       1. Keys are used to store Key like Encryption key for harddisk
       2. Creating key will require input as Key name, Key Vault Id, Expiry, Operations so on.
       3. Newly added key will have version and URI. URI format includes KeyVaultID, KeyName, and Version.
       4. Store key of any Azure Resource e.g. Storage connection which will allow key to perform operation on behalf. if Key vault has permission to do this.
    2. Secrets
       1. Secrets are unstructured strings or text which require to store secretly e.g. Application config, Certificate thumbprint, etc.
       2. Creating Secrets will require input as Secret Name, Secret value, Key Vault Id, Expiry, Operations and so on
       3. Newly added secret will have a version and URI. Clicking on secret should be able to see the secret.
       4. Setting up access policy should access the secrets in other azure services like a web app.
       5. It is container to store the any secrets.
    3. Certificates
       1. Used for storing certificates. It also has the option to get it signed from CA and then change the status to completed
       2. Uploading certificate required details like Issuer, Subject name, Thumbprint, serial number, etc.
      