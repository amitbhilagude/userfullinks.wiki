	1. Public Azure DNS Zone
		a. Need to purchase domain name register
		b. Create Azure DNS zone with Purchased domain name
		c. Create CNAME record inside Azure DNS to map public  IP address.
		d. Update Name servers created in Azure DNs into Domain Name register
		e. Testing: Ping with Azure DNS.
		
	2. Private Azure DNS Zone
		a. Need to purchase domain name register
		b. Create Azure Private DNS zone with Purchase domain name
		c. Create virtual network 
		d. Link Virtual network with Azure Private DNS
		e. Create CNAME record inside Private DNS to map VM IP address.
		f. Update Name servers created in private Azure DNS into Domain Name register
		g. Testing: Ping VM with CNAME Record
		
	3. Scenarios
		a. Create custom DNS records for Web app
		b. Alias Traffic manager
			i. Traffic manager created custom Domain
			ii. Will register traffic manager DNS with Domain name provider
Register custom domain with WebApp