## Project Name: BrewMug API
 
**1. Overview**
       The BrewMug API is a RESTful web service built using .NET Core. It has Http GET operation to provide Brew Coffee information. 
 
**2. Architecture**
     ![](https://github.com/Anjan-source/ReadyTech.BrewMug/blob/d768578eaf98fd45a26551efdd17663bc07d1ac5/ReadyTech.BrewMug.Api/BrewMug-Api.png)

     ![](https://github.com/Anjan-source/ReadyTech.BrewMug/blob/5d978e18fd4cdd49c3bf4a0ac6990eefe6106d9d/ReadyTech.BrewMug.Api/BrewMug-V2.png)
**2.1. Layered Architecture** 
 
       The API follows a layered architecture pattern, which includes: 
 
**Presentation Layer (Controllers):** This layer handles HTTP requests and responses. It includes controller classes which use the [ApiController] attribute and routing. 
 
**Application Layer (Commands/Queries):** This layer contains the commands (write operations) and queries (read operations) of mediator pattern. It communicates with services in the domain layer to retrieve data, perform business calculations and return the results. 
 
**Domain Layer (Models and business logic):** This layer contains Entity models and business logic in the service classes and interacts with Data layer. 

 
**Data Layer (Repository):** This layer interacts with the database using Dapper/Entity Framework Core. It includes classes that handle CRUD operations. 
 
**Database (SQL Server):** NA. 
 
**2.2. Design Patterns** 
 
   The API uses several design patterns: 
     > **Mediator Pattern:** This behavioural pattern reduces the coupling between the classes that communicate with each other instead of classes communicate directly they communicate indirectly with mediator object. 

 
**Resilience** 

 **> Polly:** Polly is a .NET resilience and fault-handling library and used to implement Retry, Circuit Breaker patterns. 

 **> Retry:** Retry http client call if any failure occurs. 

 **> Circuit Breaker:** If a particular API call is failing then wait for an interval of time and retry, if it succeeds then proceed with other request otherwise fail 

 
**- Repository Pattern:** NA. 
**- Dependency Injection:** .NET Core's built-in DI container is used to manage dependencies. 
 
**3. API Endpoints** 

    The API provides the following endpoints: 
 
       - **GET /api/brew-coffee:** Returns the message with UTC datetime stamp. 
 
 
       json format 
        { 
          "message": "Your piping hot coffee is ready", 
          "prepared": "2021-06-16T11:56:24+0900” 
        } 
 
**4. Error Handling** 

      The API uses consistent error responses and includes the status code, error message, and additional details (if any). 

**5. Security** 

      NA. 

**6. Testing** 

      Unit tests are written using mUnit and Moq. Integration tests. 

**7. Deployment** 

      NA. 
