https://docs.microsoft.com/en-us/azure/architecture/patterns/	

1. Ambassador Pattern
		a. Helper Service on-behalf of application to send request 
		b. Used monitoring, routing, logging, security 
		c. Works as Proxy
		
		d. Disadvantage 
			i. Network lattency
	2. Anti-corruption Layer systems 
		a. Communicate multiple systems using this layer, irespective of technology is used
		b. Good for if there any future migration plan any systems 
	3. Asynchronous Request and response patter
		a. Rest APIssync call but front end clear response 
	4. Backend for front end pattem
		a. Create separate backend services which is consumed by front service 
	5. Bulkhead Pattern
		a. One instance fail, have back up on another instance 
	6. Cache aside pattern
Load data in cache to improve performance 
        7. CQRS Pattern: (Command and query responsibility seggrations)

        8. SAGA Pattern