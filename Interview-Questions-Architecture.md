1. Explain your Project Architecture
   1. Explain your architecture styles. e.g. Microservices, N-Tier or Event-based
   2. Explain your design patterns are used e.g. Repository, Factory etc.
   3. Explain how Security is implemented.
   4. Explain where these applications are hosted
   5. Explain these applications are deployed
   6. Explain how these applications are monitored
   7. Explain how load balancers are used.
2. Talk about design patterns you have used in a project. Don't give only names but how did you use them.
   1. Difference between Factory and Abstract Factory pattern
3. Most common Diagrams you have created
   1. UML Diagram for class diagram  https://www.guru99.com/uml-relationships-with-example.html

   2. Sequence diagram 
   3. High-level design diagram using Azure Stencils
5. Why have you used Microservices and not monolithic?
6. Design Pattern -> architectural Pattern -> Architectural style
    1. Repository patterns(mode on code level)-> MVC pattern-> Microservices etc,
7. Dependency Injection and Inversion of Control(IOC)
    1. what is Dependency Injection
    2. How is it used
    3. Advantages of Dependency Injection
    4. IOC is a principle to define clear boundaries of classes and let that object do the activity e.g. IN DI, IServiceCollection takes of providing the object instance you want. The constructor who is referring doesn't have to worry about it.
8. SOLID Principal: 5 Letter acronym
    1. S- Single Responsibility Principle: One class should do only one thing at a time.
    2. O- Open Close Principal: If any class is used in many references so don't modify the class but extend that class write the functionality so there is less impact.
    3. L- Liskow Substitution Principal- Parent class should be work without any issue even it has child class and child class has some common method using polymorphism.
    4. I- Interface Segregation Principle - Clients should not be forced to depend upon interfaces that they do not use
    5. D- Dependency Inversion Principal - Loosely coupled architecture.principle to define clear boundaries of classes and let that object do the activity e.g. IN DI, IServiceCollection takes of providing the object instance you want. The constructor who is referring doesn't have to worry about it.
9. Coding Standards or Code quality
    1. Code Reviews
    2, Class naming conventions, etc.
10. WBS Estimation Technique
    1. Work Breakdown Structure
11. N-Layer\3-Tier Layer vs Clean Architecture
    1. N-Layer\3-Tier layer contains UI layer, Business Logic Layer and Data Layeer. There will be scenarios that any later may end up with interacting with data source layer.
    2. Clean Architecture Layer, New way of building application. Web Project, Test Project, Core Project(Domain model and Abstractions) and Infrastructure Project.
It has one infrastructure layer which interact with Data sources and this layer is can be plugged with any other approach. e.g Currently you are using SQL but may be replaced with Cosmos. Changing this layer will not impact any other area.

     
    
     
    

  