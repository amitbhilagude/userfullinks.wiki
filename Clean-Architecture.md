1. Nuget package download for clean Architecture template
      https://github.com/ardalis/CleanArchitecture
2. Clean architecture overview
     1. Solution contains 3 main projects. it is alternative for n-tier architecture
        1. Core Project
           1. Most of the business logic and domain model is implemented here
        2. Infrastructure Project
           1. DB connectivity and implementation is here
        3. API or Web Project
           1. Front-end application that contains endpoint and interacts with the core project. Controllers in this project are very small as all business logic is reside in the Core project.
3. Principals
     1. Separation of Concerns.
          1. Separate code which has different responsibilities by creating folder or namespace etc.
     2. Single Responsibility from SOLID i.e. Avoid Guard Classes which does everything
     3. Don't repeat or duplications
     4. Dependency Inversion: Should talk using abstractions using Interfaces.
     