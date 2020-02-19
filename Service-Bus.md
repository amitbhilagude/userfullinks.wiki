	1. Types 
		a. Queue
		b. Topics and Subscriptions 
		c. Event hub?
		d. Relay?
	2. Implementation options 
		a. Azure portal 
		b. .net SDK
		c. Rest APIs
		d. Monitoring through Visual Studio 
			i. Install Azure SDK
			ii. Service bus explorer
	3. Shared access policy and configuration 
	4. NameSpaceManager class
		a. CreateQueue with QueueDescription
		b. Create Topics with Topics description 
		c. Create Subscription with Subscription description 
	5. Brokered message ( vs Relay message?)
		a. BrokeredMessage Class
		b. Message contains Header and Body
		c. Header will have predefined property, option override and create custom property 
		d. Body can have serialize object or binary stram for file, image etc. Need to assign initially. Recommended approach is to use json serialisation and send string messages 
		e. Message Header and body size?
		f. Message can send sync or async method 
		g. Process and receive bulk message 
		h. Duplicate message detection with MessageId set
	
	6. Topics And Subscriptions 
		a. Message route with Filter property 
		b. Filter property can have TSQL or correlation syntax. Correlation can have equal only.
		c. Message filter with Sessionid
	7. Wire Tap pattern
		a. Create dummy subscription to receive all messages 
		b. For service Queue also, recommend to covert into topics and subscriptions and create one subscription for monitoring 
	8. Two way communication (Request- response)
		a. ReplyToSession Id
		b. Sessionid
	9. Fault handling 
		a. Retry policy 
		b. Deadlatter and poison message 
Message Expiration

        10. Performance Testing for premium plan
             https://github.com/Azure-Samples/service-bus-dotnet-messaging-performance/tree/b33bde54adf83ae38fc64d09cdceb7c5819f6e87