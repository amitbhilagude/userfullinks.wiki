1. Nuget package download for clean Architecture template
      https://github.com/ardalis/CleanArchitecture
2. Clean architecture overview
     1. Solution contains 3 main projects
        1. Core Project
           1. Most of the business logic and domain model is implemented here
        2. Infrastructure Project
           1. DB connectivity and implementation is here
        3. API or Web Project
           1. Front-end application that contains endpoint and interacts with the core project. Controllers in this project are very small as all business logic is reside in the Core project.
     