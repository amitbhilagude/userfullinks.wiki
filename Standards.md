1. Architectural Principles: Set some team-level architectural principal while designing any solution e.g. as below.
   1. Design for Simplicity
      1. Simple solutions avoid lot much complexity for better maintainable solutions e.g. Polling mechanism over Signal R
   2. Build for Flexibility
      1. Build solutions that can extend easily with future requirements
   3. Lo0se Coupling
      1. Decouple architecture which will help to reduce dependency.
   4. Focus on Core IP over generic functionality
      1. Focus on building business uses cases instead of building a generic framework e.g. Logging as it will be readily available as open source.
   5. Prefer PaaS based Solution
   6. Azure First
   7. Design for multi-tenancy
      1. Will help to isolate workload and solve the noisy neighbor problem
   8. "Just Enough" Architecture
      1. Build architecture that will give clear boundaries and guidance to the team and start building the solutions.
   9  Documentation is Key
      1. Document all solutions, design decisions, and reasons for change for future reference.
2. Code Quality Analysis
   1. Sonarqube will be used for Code Quality Analysis
   2. Sonarqube support many languages for code quality analysis. You can enable it based on the requirement e.g. C#, Javascript
   3. Quality Profile. You can define set of standard rule for each Quality profile.
      1. Bug: Code that passes compilation but may cause issues at runtime
         1. E.g. "=+" should not be used instead of "+=". Sonarqube will raise an issue when there is space between two operators
      2. CodeSmell: Code that may cause maintainability issues, go against coding standards or may be difficult to understand
         1. E.g. "async" and "await" should not be used as identifiers to avoid any confusion.
      3. Vulnerability: Code that may cause security Vulnerability.
         1. "HttpOnly" should be set on cookies. The HttpOnly cookie attribute tells the browser to prevent client-side scripts from reading cookies with the attribute, and its use can go a long way to defending against Cross-Site Scripting (XSS) attacks. Thus, as a precaution, the attribute should be set by default on all cookies set server-side, such as session-id cookies.
      4. Security hotspot: Code that is sensitive from a security perspective as it may introduce vulnerabilities depending on the context and usage. 
         1. E.g. Username and password hard-coded in a code
   4. Azure DevOps Integration
      1. Service Connection
      2. Use of DevOps Tasks in Build Pipeline
         1. Prepare Analysis for Sonarqube: Create Project if not exist
         2. Run Code Analysis
         3. Publish Quality gates
    5. Code Analysis during Development
      1. Sonarlint
          
      
 
   