1. **IdentityServer3 Overview**
     1. It works using Katana API.
     2. Uses custom framework called IdentityServerServiceFactory for Inmemoryclients, scopes and Users
2. **IdentityServer4 overview**
     1. Use Serilog for logging
     2. Only call of Services.UseIdentityServer() takes of injecting all dependencies
     3. Use addsigningcredentials() for signing token. It requires certificate. Use tempsigningcredentials during development.
     4. Two Scopes only. IdentityResource and API resources. Clients Registration to define Granttype, secrets etc. Allowed scope in Client registration has defined API resource or Identity resources.
     5. Grant type is recommended as hybrid in Browser based application and avoid access token in browser.
3. **OpenIdconnect and Concepts**
     1. OpenIdConnect is extended version of OAuth 2 and recommended for web based application for Authentication and Fetch access token
     2. After retrieved ID token for IDP, Browser creates Claims identity and stores in Cookie and all upcoming request will have cookies sent as Identity so it is called Cookie based authentications.
     3. Endpoints: 
        1. Authorisation endpoints: Used for retrieving authcode or token
        2. Redirecation\Callback endpoints: Used for delivering request infor: authcode or token
        3. Token endpoints:  Deliver token based on authcode or refresh token
        4. UserInfo endpoints: User providing users claims. This can be included as part of above endpoint by configuring app registration properties however this we become very big token and challange or URI lengeth if redirecting back this info through URI
     4. Public Clients and Confidential clients:
        1. Public Client: Client which cannot store secret information e.g. Browser, WPF or MObile applications
        2. Confidential Clients: Client which can store secret information like client secret e.g. Server to server communication
     5. OpenIDConnect Flows (Grant types)
        1. Authorisation code flow (Token from token endpoints)
           1.  Used for Confidential clients
           2.  Get access Token and refresh token from Token endpoints and used for long lived access.
           3.  Authorisation code grant with PKCE protection is best practice. PKCE protection avoid Authorisation Code injection attack.
           4.  Authorisation code with PKCE
               1. SHA256 code is created at the client side and ask for code challange. When it is verified then Authorisaion code flow will start.
        2. Implicit flow (Token from Authorisation endpoints)
           1.  Used for public client
           2.  Get Id token and access token from Authorization endpoints and used for short lived access.
        3. Hybrid flow (Token from Authorisation end points and Token endpoint for confidential clients)
           1.  Used for confidential clients earlier but with new security approach, it can be now used for Public clients. This is recommended for browser based clients.
      6. Additional OAuth Flows
          1. ResourcePasswordCredentials : Login screen in app. Should be avoided.
          2. Client Credentials: CLient id and secrets. Server to server communication. No user environment.
      6. Response Types with Flow mapping(Grant type)
         1. Response Type: code  -> Authorization Code flow
         2. Response Type:  id_token  -> Implicit Code flow
         3. Response Type:  id_token token  -> Implicit code Flow
         4. Response Type: code id_token   -> Hybrid flow
         5. Response Type:  code token  -> Hybrid flow
         6. Response Type:  code id_token token  ->Hybrid Flow  
      7. Token delivery options 
         1. Front channel communication (Response mode for Browser based applications) 
              1. Redirect Uri or Formpost
         2. Backchannel communication (server to server communication)
              1. Token endpoint response mode
      8. Logout Functionality
         1. Application logout needs to have delete cookie for that application.
         2. Needs to logout from Identityserver provider.
      9. Id Token overview 
          1. Sub: Subject claim as user's identitifier
          2. Iss: Issuer of the identity token (Identity provider uri)
          3. Aud: Intended the audience for the token (Client Application id)
          4. iat: Token issued at
          5. exp: Token expiry time
          6. amr: Array to indicate authentication method e.g. pwd: is for password, option option is one time password or MFA etc.
          7. nonce: Number only once. Generated at client side and send it during request. Used to avoid cross side attack.
      10. Access Token overview
          1. Aud: Intented audience for the token. API Application ID and optional value https://identityserver/resources
          2. client_id: application which requested token. this is Iss value in Id token.
          2. Scope:  Same scopes requested
      10. Authorisation options
           1. Role based : Read claims from Authorisation and decide.
           2. Attibute based: This is important for restrict API call for specific role
           3. Authorisation Policies: Create custom policies based on roles

**4. Microsoft .net core libraries functionalities**
   1. AddCookie:
        1. CookieAuthenticationDefaults.AuthenticationScheme Used to indicate cookie based authentication. E.g. For logout from application we can use httpcontext.signoutAsync(CookieAuthenticationDefaults.AuthenticationScheme)
        2. OpenIdConnectDefaults.AuthenticationScheme Used to indicate OpenIdconnect authentication. E.g. For logout from Identity server we can use httpcontext.signoutAsync(CookieAuthenticationDefaults.OpenIdConnectDefaults.AuthenticationScheme)
        3. Options.accessdeniedpath: Custom access enied page error
  
   2. AddOpenIDConnect(OpenIdConnectDefaults.AuthenticationScheme) options
      1. Options.Signscheme:  Cookieauthenticationdefaults
      2. Authority: Identity server url
      3. ClientID:  Client ID
      4. Responsetype:  e.g "code"
      5. Scope.add()   e.g add scopes
      6. Options.ClaimsActions.remove or add
      7. Savetoken:  ?
      8. Client Secret
      6. TokenValidationparamters: Validate token and map jwt claims with .net roles
   3. AddAuthentications(Identityserverauthenticationdefault.Authenticationscheme)
      1. Used for API authorisation with bearer token.
      2. .AddIdentityserver().   Authority: Name of identity provider
      3. .AddIdentityserver().   API name: Resource API name
      
**5. IdentityServer4 functionalities**
   1.  Model/Account/AccountOptions:  Configurable account related functionalities. e.g. AutomaticRedirectAfterSignOut = true will redirect back to application home page and then will redirect to login page again.
   2.  Manage Claims : Option to delete or configure claims using JWTsecurityhandlers class.
          
           
            

  
