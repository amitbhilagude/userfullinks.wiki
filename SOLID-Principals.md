1. Single Responsibility Principal
   1. Each class needs to have a single responsibility. e.g. Logging class will only take care of logging functionality.
   2. Coupling, Cohesion, and Concerns
      1. Tight Coupling is bound with lots of details together and hard to manage.
      2. Loose coupling is splitting the work into multiple classes. e.g. DI mechanism
      3. Separation of concern is each program is separated into distinct sections. E.g. Web API layer, Database layer etc.
      4. Cohesion: Relationship within classes is called cohesion. Class with multiple fields has been accessed by a lot of methods then it is called highly cohesive. Having multiple relationships will create a lot of challenges. Use decoupling for this case.
2. Open Close Principal
   1. Class should be open to extend and close to modify that means for any additional functionality you should be able to extend the class easily without impacting existing functionality.
   1. Options to follow the principal
      1. Implement Inheritance so that you can extend as many derived classes without impacted the existing
      2. Dependency injections: Give responsibility to other classes in Inject
      3. Extensions method: Use of extension method to extend existing class functionality
      4. Using Abstract class or Virtual methods
     
    
    