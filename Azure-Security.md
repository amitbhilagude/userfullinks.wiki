	1. Web Application Security best Practiceshttps://docs.microsoft.com/en-us/azure/security/develop/secure-aad-app
	2. Decision for Load balancing solutionshttps://docs.microsoft.com/bs-latn-ba/azure/architecture/guide/technology-choices/load-balancing-overview
	3. Http, Https, TLS 1.2 and 1.3
	4. Database security 
		a. Acess
		b. Masking
	5. Tenant Isolation
	https://docs.microsoft.com/en-us/azure/security/fundamentals/isolation-choices
		a. Azure AD Tenancy Isolation
			i. New AD
		b. Compute Isolation
			i. Isolated VMs
		c. Storage Isolations
			i. Blob
			ii. SQL
		d. Networking Isolation
		
	6. Azure Security function Areashttps://docs.microsoft.com/en-us/azure/security/fundamentals/overview
		a. Operations
			i. Security and Audit Dashboard
			ii. Azure Resource Manager(ARM)
				1) ARM Templates
			iii. App Insights
			iv. Azure Monitor
			v. Azure Advisor
			vi. Azure Security center
		b. Application
			i. Azure app service scanning using Intergration Tinfoil securityhttps://azure.microsoft.com/en-us/blog/web-vulnerability-scanning-for-azure-app-service-powered-by-tinfoil-security/
			ii. Penetration testinghttps://docs.microsoft.com/en-us/azure/security/fundamentals/pen-testing
			iii. Web Application Firewall
			iv. Authentication and Authorisation using Azure AD
			v. Layered Security using Vnet and NSG
			vi. Web Server and Application diagnostics
		c. Storage
			i. Role based Access Control (RBAC)
			ii. Shared Access Signature
			iii. Encryption in Transit
				1) Transport level encryption
					a) Use of https and TLS 1.2 
					b) SAS
				2) Wire Encryption (File share)
			iv. Encryption in Rest(at stored space)
				1) Storage service Encryption
					AES Encryption (Advanced Encryption standard)
						i) Microsoft managed key
						ii) Customer managed key
				2) Client Side encryption
					a)  CEK( Content encryption key Store in key value and use .net SDK
				3) Disc Encryption
					a) Uses bit locker feature
			v. Storage Analytics
				1) Analysise data with successful request
			vi. Enable browser based clients using CORS
		d. Networking
			i. Network layer control like vnet or Subnet
			ii. Network security group
			iii. Route control and Forced tunneling
			iv. VPN Gateway
			v. Express route
			vi. WAF
			vii. Traffic manager
			viii. Azure Load balancer
			ix. Azure DNS
			x. Azure Monitor
			xi. Security center
		e. Compute
			i. Antimalware and Antivirus
			ii. Azure Key Vaults
			iii. VM Backup
			iv. Azure Site recovery
			v. SQL VM TDE
		f. Identity and Access Management
			i. Authentication and Authorisation
			ii. MFA
			iii. B2B and B2C
Application proxy

https://docs.microsoft.com/en-us/azure/security/fundamentals/overview

1. Web Application Security Flaws
   1. Injection
   3. Broken authentication and session management
   4. Cross-site scripting
   5. Insecure direct object references
   6. Security misconfiguration
   7. Sensitive data exposure
   8. Missing function-level access control
   9. Cross-site request forgery
   10. Using components with known vulnerabilities
   12. Unvalidated redirects and forwards