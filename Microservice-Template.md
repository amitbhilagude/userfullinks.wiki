1. Overview
   1. This microservice template is built to tackle complex subsystems, or microservices derived from the knowledge of domain experts with ever-changing business rules. The architecture patterns used in this template are based on domain-driven design (DDD) and Command and Query Responsibility Segregation (CQRS).
2.  API Layer
    1. It exposes Swagger-UI using Swashbuckle to provide a rich discovery and documentation experience for testing. 
    2. Without proper documentation in the Swagger UI, the consumer lacks knowledge of what types are being returned or what HTTP codes can be returned. That problem is fixed by adding Microsoft.AspNetCore.Mvc.ProducesResponseTypeAttribute, so Swashbuckle can generate richer information about the API return model and values e.g.  [ProducesResponseType(typeof(IEnumerable<OrderSummary>), StatusCodes.Status200OK)] in Controllers\OrderController. It also allows you with all possible error codes. e.g. [ProducesResponseType(StatusCodes.Status404NotFound)]
    3. Rules
       1. Command should be idempotent. A command is a special kind of Data Transfer Object (DTO), one that is specifically used to request changes or transactions.
       2. Use Asynchronous Communication between Microservices
       3. Use IHttpClientFactory to implement resilient HTTP requests and use of polly for retry.
       4. Implement Health Checks using Microsoft.Extensions.Diagnostics.healthchecks and use of watchdog to monitor the health checks
     
3.  Application Layer
    1. Rules
       1. This layer is kept thin. It does not contain business rules or knowledge, but only coordinates tasks and delegates work to collaborations of domain objects in the next layer down.
    1. API Project contains an Application layer that divides the System into Two Categories Commands and Queries. Microservice has split the queries and ViewModels i.e. Model and Query Folder (data models especially created for the client applications) from the commands, domain model, and transactions following the CQRS pattern. i.e. Commands Folder This approach keeps the queries independent from restrictions and constraints coming from DDD patterns that only make sense for transactions and update operations.
    2. Microservice implements the straight queries using a micro ORM light framework called [Dapper](https://github.com/DapperLib/Dapper) which allows you to implement any query based on SQL statements to get the best performance e.g. Query\OrderQueries.cs. All view Models should be DTO classes which will map to the query result and will be returned in the API response. All View Models should be defined as Record Type which are immutable. e.g. Queries\OrderViewModel.cs
    3. Solution Structure 
       1. Validations Folder: Contains all command-level validations implemented using the Fluent Validation library. it is registered as a SingleTone and each file has an abstract validator with the command name
       2. DomainEventHandlers Folder: Handles events raised by Domain Layer and takes a decision of calling other aggregate roots or infrastructure layer or Raising Integration events for Other Microservices. The event is inherited from INotification from [MediatR Library](https://www.nuget.org/packages/MediatR/) and the handler is inherited from IAsyncNotificationHandler 
       3. Queries Folder: Get queries and view model
       4. Model Folder: Update queries model
       5. Commands Folder: All Commands inherited from IRequest and have a Contract to serialize\deserealize from request. It also contains all Commands Handlers. All properties of commands are read-only. It uses IdentifiedCommandHandler and IdentifiedCommand to find the idempotency. Mediat R scanned RequestHandler<T> to register the command handlers. 
       6. Behaviors Folder: It contains Validation Behaviour which registers Validations runtime using Fluet Validation Library.

4.  Domain Layer
    1. Rules
       1. The domain model classes should be Plain Old Class Objects, or POCO, classes.
       2. This layer will not have any dependency on Other layers
       3. This layer must completely ignore data persistence details however domain entities should be aligned with the possible entity object model that will be used for the Persistent by Infrastructure layer.
       4. Domain entities should not have any direct dependency (like deriving from a base class) on any data access infrastructure framework like Entity Framework
       5. Entity that can be uniquely identified as with Identity, will have attributes and Methods for operations and logic. e.g. Order. cs in OrderAggreagate. There could be a possibility that entities don't have any methods which are called the anemic domain model.
       6. Value Object will not have any identity and Entity will be used to perform short-term business logic. They are immutable which means all properties are read-only.
       7. Aggregates are groups of entities that work together during the domain flow. Each aggregate will have Aggregate Root which should be the only entry point for updates to the aggregate through methods or operations in the aggregate root class. Aggregate can have a single Aggrarate Root or Aggregate Root and child entities, Value objects, etc.
       8. Entity properties should not have public setters. they will have a private set; to avoid setting them outside the aggregation root. If some properties required to be accessible outside but need to be read only then can be possible to use IReadOnlyCollection
       9. All child entities' properties and methods should be not exposed outside the Aggregation root to set them directly.
       10. Interface for All repositories will be declared under the domain layer in the relevant aggregate roots
       11. Use enumeration classes instead of enum types and inherit from the IEnumaration Base class
       12. Domain-level validation should Throw exceptions during validation so that all previous properties getting set will become invalid. It should have two-level validations. Use field-level validation at the command and domain-level validation inside your entities using [FlueValidation Library](https://docs.fluentvalidation.net/en/latest/). You can do this by returning a result object instead of exceptions in order to make it easier to deal with the validation errors. These are server-side validation however client should validate to avoid a round trip to the server. 
       13. Instead of dispatching to a domain event handler immediately, a better approach is to add the domain events to a collection and then dispatch those domain events right before or right after committing the transaction. So Entity Base class has added a domain event in the collection but it will be dispatched dynamically by MediatLibrary e.g. _mediator.DispatchDomainEventsAsync(this); all the event handlers implement the IAsyncNotificationHandler interface, the code then just searches for those types and registers all the event handlers
       13. Communication between domains will be done using Domain Events. A domain event is something that happened in the domain that you want other parts of the same domain (in-process) to be aware of. The notified parts usually react somehow to the events. The handler of domain events could be multiple and act accordingly.DomainHandler takes care of calling other aggregates or infrastructure layers.
       14. Define one repository per aggregate in Infrastructure

    2. Solution Structure
       1. AggreagateModel Folder contains All Aggregates which has a folder per Aggregates
       2. SeedWork folder contains custom base classes that you can use as a base for your domain entities and value objects, so you do not have redundant code in each domain’s object class.
           1. Entity Base class is an abstract class that contains Id, equality operator, and support of domain events.
           2. Value object base class is an abstract class that doesn't contains identity and domain events. 
           3. Enumaration base class
       3.  In Each Aggregate folder contains AggreagateRoot, Child Entity, Value Object, Repository Contract, and Enumeration Class. Entity Class is inherited from Entity base class and IAggregateRoot. That interface is an empty interface, sometimes called a marker interface, that is used just to indicate that this entity class is also an aggregate root. This class will have all possible methods required as it is an entry point class. Repository contract keeping it here to make sure that there is only one Repository per aggregate. The base class for IRepository is also aggregated from IAggregateRoot. If EF core is used and it is a single DB context per DB, Both aggregated repository patterns can be combined with the Unit of Work pattern
       4. Events Folder: Contains all domain events raised. Inherited from INotification from MeadiatR and all properties are read-only
       
5.  Infrastructure
     1. Rules
        1. DBContext in EF Core should be scoped which is by default if not explicitly mentioned. It will make sure the unit of work pattern, will allow the share the objects between multiple Repositories. Also, Repositories scope should be Scoped. Both scopes should be the same.
        2. Use a Query Specification pattern where you can put the definition of a query with optional sorting and paging logic.e.g.https://github.com/dotnet-architecture/eShopOnWeb/blob/main/src/ApplicationCore/Specifications/BasketWithItemsSpecification.cs
        3. Use of resilient EF core connection by adding maxretrycount and maxretrydelay in AddDBContext
        4. For Automicity and consistency between multiple transactions use EF Core ResilientTransaction custom class e.g. CatalogIntegrationEventService contains SaveEventAndCatalogContextChangesAsync method
     2. Solution Architecture
        1. EntityConfigurations Folder: Standard EF Core Entities configuration. Conversation of Domain Model into EF Data Model.
        2. Repositories Folder: Repositories per Aggregates which interact with Context class.
        3. OrderingContext: Class Inherited from DBContext referred in Repositories folder. It has Entity Classes of type DBSet. it uses configuration from EntityConfigurations Folder applies under the OnModelCreating method.
  



     