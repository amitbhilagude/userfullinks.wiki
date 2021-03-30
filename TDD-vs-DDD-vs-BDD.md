1. Overview
      1. TDD (Test Driven Development) – first come tests and then the code. The minimal piece of code is written in order to pass the designed test. In other words, it is the process of testing the code before its accrual writing. If the code passes the test, then we can proceed to its refactoring.

      2. DDD (Domain Driven Design) is the way of creating complex systems by developing the separate parts of it. At first, the domain (a set of functionality) is defined and described as before creating something it is necessary to understand what exactly it will be. In other words, it is the process of being informed about the domain before code writing.

      3. BDD (Behavior Driven Development) is a customer-focused process. It is based on the full and clear understanding of the system or module behavior but in the terms of business/client. We can say that BDD is the implemented TDD with some aspects of DDD.
2. TDD
     1. TDD approach followed by Red-Green-Refactor cycle. You implement the unit test case which will fail then you implement the Actual code to make that test case green and then refactor the code based on needs. E.g. Here you write the unit test first. Then add underline models and methods to make that test Green. Then refactor the code like moving that model to actual project and get test cases are working again.
3. DDD
    1. Overview
       1. DDD is used to simplify business logic and solve the problem of complex applications.
       2. Keep note that it is only applicable to the business logic layer. It doesn't support performance improvement or Big data problems.
       3. It is a top-down approach and needs to understand the business first before taking Technology Decision.
    2. Every software design there are two main Tools
       1. Strategic Context: This is used for building software and create a strategy for it.
           1. BoundedContext: Defined a subdomain and create a boundary for this and a clear definition of each submodel. Every context has its own roles and responsibilities.
           2. Context Map: Relationships between subdomain.
           3. DomainModel: Each subdomain will have a different model defined and they are a domain model. It differs in bounded context.
           4. Ubiquitous Language: Having the same term language used by dev, tester, domain expert, analyst, etc.
       2. Tactical Context
          1. Here we focus on Design patterns. 
          2. Model-Driven design.
          3. Creating layers.


