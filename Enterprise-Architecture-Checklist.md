Gathering Information

	1. Identify dependency 
		a. Dev team members 
			i. Availablity capacity: 100%?
			ii. Technical capabilities? Need to consider some time in new learning
			iii. Estimation based on levels considering unit testing, deployment etc. Recommended to estimate seperately and then combine.
			iv. Any planned time off
		b. Support team
			i. Security team available 
			ii. DB admins
			iii. Ops team
			iv. Testing need
				1) On-board as early as possible.
	2. Delivery model
		a. Agile delivery 
			i. Close backlogs in each sprint
		b. Requirements needs to captured and have walkthrough to them first.
	3. Governance and Compliance
		a. Country specific policies 
			i. Data store
			ii. Any additional approval 
		b. Organisational policies about technology stack
	4. Access and Identity Management 
		a. Authentication and Authorisation
		b. Azure AD
		c. Tenant Isolation
		d. Federated Identify 
			i. Access with personal accounts like gmail, FB, LinkedIn 
			ii. Acess with other Azure AD uses 
		e. MFA
		f. Legal documents and AIP
	5. Data Migration to Azure
		a. One way sync or Replication or one time push
		b. Data retention policy
	6. Exception handling
		a. Generic message to end user and detailed exception in logs
		
		
		
		Gathering Non-Functional Requirements
	1. Performance consideration
		a. Busy Database
			i. Request and responses in DBs
			ii. Concurrent requests
			iii. Single DB with huge data to be seeprated
		b. Busy Frontend
			i. Request and Response time
			ii. Browser caching
			iii. Async operations
		c. Improper Instantiations
			i. Thread safe classes
			ii. Unnecessary exceptions
			iii. Single tone pattern with threads
	2. High availability considerations
		a. Azure Availability zones in same region
		
		
