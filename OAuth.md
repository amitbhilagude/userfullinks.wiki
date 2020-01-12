1. JWT
https://jwt.io/introduction/
2. Oauth
	a. Acessing resources using acesstoken without passing credentials.
3. Grant type
	a. Authorisation code
		i. Get acess token in user context e.g. Web
			
	b. Client credentials i.e.client secret
		i. Get acess token on behalf user e.g in webapi using client secret 
	1. Authorisation Flow with grant type is Authorisation code
		a. Popup browser send user to sign in
		b. User enters credentials and concent for permission 
		c. Returns Authorisation code using api oauth2/authorise. 
		d. Request Oauth bearer token providing Authorisation code
		e. Returns acess token and refresh token using oauth2/ token
		Parameter: grant_type: Authorisation code and validate acess token
		f. Call webapi with acess token
		g. If acess token expires, request it using refresh token oauth2/token
		Grant type:refresh token
		h. Important parameters 
			i. Azure app id(client id)
			ii. Redirect Uri
			iii. Response type as code
	2. Authorisation flow using Open ID connect 
		a. Flow same as above. It returns ID token at point c along with Authorisation code and it requires validation and set session cookie
		b. Important parameters ( web applications)
			i. Response type as Id_token
			ii. Scope openid
			iii. Nonce
		c. Important parameters ( web applications and get acess token for webapi)
			i. Response type as Id_token + code
			ii. Scope openid
			iii. Nonce
		d. Id token
			i. Contains user claims e.g name, email, roles etc.
		e. Session cookie 
			i. Stores Id_token in session and help to manage state less sessions on browser.
	3. Oauth 1.0 vs 2.0
		a. 2.0 is transport dependent and security is relying on TLS\HTTPS
		b. 2.0 Simplified approach
	4. TLS vs SSL
		a. TLS is next version of SSL
		b. Certificate are independent of this so we can still use same certificate
	5. OSI Model
	https://www.checkmarx.com/2016/02/04/application-layer-security-within-osi-model/
	6. Azure Securityhttps://docs.microsoft.com/en-us/azure/security/fundamentals/overview
