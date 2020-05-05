1. IdentityServer3 Overview
     1. It works using Katana API.
     2. Uses custom framework called IdentityServerServiceFactory for Inmemoryclients, scopes and Users
2. IdentityServer4 overview
     1. Use Serilog for logging
     2. Only call of Services.UseIdentityServer() takes of injecting all dependencies
     3. Use addsigningcredentials() for signing token. It requires certificate. Use tempsigningcredentials during development.
     4. Two Scopes only. IdentityResource and API resources. Clients Registration to define Granttype, secrets etc. Allowed scope in Client registration has defined API resource or Identity resources.
     5. Grant type is recommended as hybrid in Browser based application and avoid access token in browser.
   
  
