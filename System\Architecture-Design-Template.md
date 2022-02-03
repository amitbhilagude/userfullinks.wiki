1. Capture Requirements
    1. Functional
    2. Non-Functional
       1. Performance efficient, Operational Excellence, Cost optimised, Reliable and secured
       2. Storage requirements: Current and Forcast( Includes Replications/DR mechanism)
    3. Any Goverence compliance required for country-specific requirements.
    3, Identity Access Managements
2. Best Patterns:  Domain-Driven Design or Model-Driven Design
    1. Domain-Driven Design:
       1. BoundedContext, Entity, Aggregate, repositories, etc.
3. Architecture Style: Monolith or Microservices or Event-driven etc.
4. Architecture Pattern: Layers or Clean Architecture
     1. Layer(UI, Business Layer, Data Layer)
     2. Clean Architecture(Web, Core, Infrastructure, SharedKernel)
     3. Architecture Pattern Implementation 
        1. Deep-dive in each Project
        2. Web: Define API Endpoints.
        3. Core: Business logic. We will have a more detailed class diagram, Relationships, etc.
        4. Infrastructure: Finalasing Storage 
        5. SharedKernel: Logging Framework, Authentication Implementation, Guard Clauses, Extensions
        5. Design Patterns: Strategy pattern, Repository pattern, Adapter pattern, State pattern.
        6. SOLID Principles
4. Cloud Architecture
     1. Storage Options
        1. Database: Structured DB: SQL, Non-Structured DB: Cosmos DB. 
     2. Hosting
        2. Hosting Service: Paas Service like App service, Azure function, Service Fabric, AKS.
        3. Load balancing: Application Gateway, Azure Front-door, Standard Load balancer, Traffic Manager.
        4. Security: WAF, Authentication\Authorisations(OpenIdConnect, OAuth 2.0).
      3. Monitoring
         1. App Insights
5. API endpoints and Object-Oriented design
     1. Top-down approach
     2. Bottom-Up approach: Objective Oriented design follows up the bottom-up approach.
     3. the First step is the find the Actors in the design.
     4. Define the Classes, Inheritance, Interfaces and Design patterns
5. Security
6. Deployment 
      1. Build and Release pipeline
7. Code Quality
      1. Code review
      2. Unit Testing Automation
      3. Integration Testing Automation
      4. Functional Testing Automation
      5. Security Checks and Quality Gates as part of Build pipeline e.g. Sonarqube
8. Production Readiness
      1. Pen Testing
      2. Load/performance Testing
9. Capture Documents
      1. HLD
      2. LLD
      

        
