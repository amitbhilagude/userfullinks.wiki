1. IdentityServer3 Overview
     1. It works using Katana API.
     2. Uses custom framework called IdentityServerServiceFactory for Inmemoryclients, scopes and Users
2. IdentityServer4 overview
     1. Use Serilog for logging
     2. Only call of Services.UseIdentityServer() takes of injecting all dependencies
     3. Use addsigningcredentials() for signing token. It requires certificate. Use tempsigningcredentials during development.
     4. Two Scopes only. IdentityResource and API resources. Clients Registration to define Granttype, secrets etc. Allowed scope in Client registration has defined API resource or Identity resources.
     5. Grant type is recommended as hybrid in Browser based application and avoid access token in browser.
3. OpenIdconnect and Concepts
     1. OpenIdConnect is extended version of OAuth 2 and recommended for web based application for Authentication and Fetch access token
     2. After retrieved ID token for IDP, Browser creates Claims identity and stores in Cookie and all upcoming request will have cookies sent as Identity so it is called Cookie based authentications.
     3. Endpoints: 
        1. Authorisation endpoints: Used for retrieving authcode or token
        2. Redirecation\Callback endpoints: Used for delivering request infor: authcode or token
        3. Token endpoints:  Deliver token based on authcode or refresh token
     4. Public Clients and Confidential clients:
        1. Public Client: Client which cannot store secret information e.g. Browser, WPF or MObile applications
        2. Confidential Clients: Client which can store secret information like client secret e.g. Server to server communication

  
