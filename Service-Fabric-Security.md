1. Cluster and server certificate (required)
   1. This is required to communicate nodes securely.
   2. It uses Primary and Secondary(Optional) certificate.
   3. Authentication with management endpoint or Service fabric explorer same certificate will be used.
   4. Subject field used in certificate cluster must be common name or Certificate's Subject Alternative Name(SAN)
   5. The certificate must contain a private key. These certificates typically have extensions .pfx or .pem
   6. The certificate must be created for key exchange, which is exportable to a Personal Information Exchange (.pfx) file.
   7. Certificate's subject name must match the domain that you use to access the Service Fabric cluster.
2. Application certificates (optional)
   1. Encryption and decryption of application configuration values
   2. Encryption of data across nodes during replication.
3. Client authentication certificates (optional)
   1. Any number of additional certificates can be specified for admin or user client operations. The client can use this certificate when mutual authentication is required. Client certificates typically are not issued by a third-party CA. Instead, the Personal store of the current user location typically contains client certificates placed there by a root authority. The certificate should have an Intended Purposes value of Client Authentication.
   2. By default the cluster certificate has admin client privileges. These additional client certificates should not be installed into the cluster, but are specified as being allowed in the cluster configuration. However, the client certificates need to be installed on the client machines to connect to the cluster and perform any operations