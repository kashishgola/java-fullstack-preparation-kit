# Event & Reminder Management System

> A beginner-friendly Spring Boot REST API project built with Java 21,
> Spring Boot, Spring Data JPA, and MySQL.

## 1. Project Overview

The **Event & Reminder Management System** allows users to create, view,
update, delete, search, and track important events and reminders.

### Example use cases

-   Birthday reminder
-   Office meeting
-   Job interview
-   Assignment submission
-   Important personal event

### Planned features

  Feature         Description
  --------------- ----------------------------------------------
  Create Event    Add a new event
  View Events     View all events or one event by ID
  Update Event    Change event details
  Delete Event    Delete an event
  Event Status    Track `PENDING`, `COMPLETED`, or `CANCELLED`
  Search Event    Search events by title
  Filter Events   Filter by date or status

## 2. Technologies

  Technology        Purpose
  ----------------- -------------------------------------
  Java 21           Programming language
  Spring Boot       Build the backend application
  Spring Web        Create REST APIs
  Spring Data JPA   Simplify database access
  Hibernate         JPA implementation / ORM
  MySQL             Store application data
  Maven             Dependency and build management
  Postman           Test REST APIs
  Git & GitHub      Version control and project hosting

## 3. Project Folder Structure

A typical Spring Boot project structure looks like this:

``` text
event_reminder/
├── .github/                         # GitHub workflows and configuration
├── .mvn/                            # Maven Wrapper configuration
├── .vscode/                         # VS Code workspace settings
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/kashish/event_reminder/
│   │   │       └── EventReminderApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/                    # Test classes
├── target/                          # Generated build output (not edited manually)
├── .gitattributes                   # Git file-handling rules
├── .gitignore                       # Files Git should ignore
├── HELP.md                          # Generated project help
├── mvnw                             # Maven Wrapper script (Unix/macOS)
├── mvnw.cmd                         # Maven Wrapper script (Windows)
└── pom.xml                          # Maven project configuration
```

> Exact folders can vary depending on the dependencies and options
> selected when the project is generated. For example, `static/` and
> `templates/` may not exist until needed.

### Important folders and files

#### `src` --- Source code

Contains the application's source code. It has two important folders:

-   `main` --- application code and resources.
-   `test` --- automated tests.

#### `src/main/java` --- Java code

Contains Java source files and classes. As the project grows, we will
create packages such as:

  Package        Responsibility
  -------------- ----------------------------------------------------
  `controller`   Receives HTTP requests and returns responses
  `service`      Contains business logic
  `repository`   Communicates with the database through Spring Data
  `entity`       Java classes mapped to database tables
  `dto`          Objects used to receive or return API data

These packages will be created as we implement the application; they may
not be present in the initial project.

#### `EventReminderApplication.java`

This is the main entry point of the Spring Boot application. The
`main()` method calls `SpringApplication.run()` to start the
application.

#### `src/main/resources`

Stores configuration files and other application resources.

**`application.properties`** is used for application configuration, for
example:

-   Database URL, username, and password
-   Server port
-   JPA and Hibernate settings

Never commit real passwords, API keys, or other secrets to a public
GitHub repository. Use environment variables or a local, ignored
configuration file for sensitive values.

**`static/`** stores static files such as CSS, JavaScript, and images.

**`templates/`** stores server-side HTML templates when using a template
engine such as Thymeleaf.

This project is currently a backend REST API, so `static/` and
`templates/` are not required at this stage.

#### `src/test`

Contains test classes used to verify application functionality.

#### `target`

Maven creates generated build files here when compiling or packaging the
project. Normally, we do not write application code inside this folder.
It is usually excluded from Git.

#### `pom.xml`

POM stands for **Project Object Model**. This file contains Maven
project information, dependencies, plugins, and build configuration.

For example, Spring Boot, Spring Web, Spring Data JPA, and the MySQL
driver are declared as dependencies in this file.

#### Other project files

  File / folder      Purpose
  ------------------ ---------------------------------------------------------
  `.github`          GitHub-related configuration, such as Actions workflows
  `.mvn`             Maven Wrapper configuration
  `.vscode`          Project-specific VS Code settings
  `.gitignore`       Lists files and folders Git should not track
  `.gitattributes`   Git attributes such as line-ending rules
  `HELP.md`          Help information generated with the project
  `mvnw`             Maven Wrapper script for Unix-like systems
  `mvnw.cmd`         Maven Wrapper script for Windows
  `pom.xml`          Maven dependencies and build configuration

## 4. How the Application Works

The basic request flow will be:

``` text
User / Postman
      |
      | HTTP request
      v
Controller
      |
      | Calls a service method
      v
Service
      |
      | Calls repository methods
      v
Repository
      |
      | JPA / Hibernate
      v
MySQL Database
```

### Layer responsibilities

1.  **User / Postman:** Sends an HTTP request, such as a request to
    create an event.
2.  **Controller:** Receives the request, reads input, and returns an
    HTTP response.
3.  **Service:** Executes business rules and application logic.
4.  **Repository:** Performs database operations through Spring Data
    JPA.
5.  **MySQL:** Stores event data permanently.

The response travels back through the application to the client.

## 5. Development Roadmap

We will build the project in this order:

1.  **Project setup:** Check the generated project, dependencies, and
    configuration.
2.  **Database setup:** Create a MySQL database and connect Spring Boot
    to it.
3.  **Entity:** Create an `Event` Java class to represent event data.
4.  **Repository:** Create the repository interface for database
    operations.
5.  **Service:** Implement business logic.
6.  **Controller:** Create REST API endpoints.
7.  **Postman testing:** Test requests and responses practically.
8.  **Validation and exception handling:** Handle invalid input and
    missing records.
9.  **Search and filtering:** Add title search, date filters, and status
    filters.
10. **Testing and documentation:** Add automated tests and document the
    APIs.

## 6. Useful REST API Concepts

A REST API allows a client, such as Postman or a frontend application,
to communicate with the backend over HTTP.

Common HTTP methods:

  Method     Typical use                   Example
  ---------- ----------------------------- ---------------------
  `GET`      Read data                     Get all events
  `POST`     Create data                   Create an event
  `PUT`      Replace/update a resource     Update an event
  `PATCH`    Partially update a resource   Change event status
  `DELETE`   Delete data                   Delete an event

Common HTTP status codes:

  Status code                   Meaning
  ----------------------------- -----------------------------------------
  `200 OK`                      Request succeeded
  `201 Created`                 A resource was created
  `204 No Content`              Request succeeded with no response body
  `400 Bad Request`             Request data is invalid
  `404 Not Found`               Requested resource was not found
  `500 Internal Server Error`   Unexpected server-side error

## 7. Interview Questions and Answers

### Project and Spring Boot

**Q1. What is your Event & Reminder Management System?**

**Answer:** It is a backend application developed using Java and Spring
Boot. It allows users to create, view, update, delete, search, and track
events. We use MySQL to store event information and expose REST APIs to
communicate with clients.

**Q2. Why did you choose Spring Boot?**

**Answer:** Spring Boot simplifies Spring application development. It
provides auto-configuration, starter dependencies, and an embedded
server, so we can build and run applications with less manual
configuration.

**Q3. What is the role of `EventReminderApplication.java`?**

**Answer:** It is the main class of the application. It contains the
`main()` method and uses `SpringApplication.run()` to start the Spring
Boot application.

**Q4. What is dependency injection?**

**Answer:** Dependency injection is a technique in which the framework
provides the objects a class depends on, instead of the class creating
those objects itself. It reduces tight coupling and makes code easier to
test and maintain.

**Q5. What is the purpose of `pom.xml`?**

**Answer:** It is Maven's project configuration file. It defines
dependencies, plugins, project details, and build settings.

**Q6. What is the difference between Maven and Spring Boot?**

**Answer:** Maven is a build and dependency management tool. Spring Boot
is a framework used to create Java applications, including REST APIs.
Maven can build a Spring Boot project and download its dependencies.

### Project architecture

**Q7. What is the role of a controller?**

**Answer:** A controller handles incoming HTTP requests, calls the
appropriate service methods, and returns responses to the client.

**Q8. What is the role of the service layer?**

**Answer:** The service layer contains business logic. For example, it
can validate event dates, check whether an event exists, and decide
whether an update is allowed.

**Q9. What is the role of a repository?**

**Answer:** The repository layer handles database access. With Spring
Data JPA, we can use methods such as `save()`, `findById()`,
`findAll()`, and `deleteById()`.

**Q10. What is an entity?**

**Answer:** An entity is a Java class mapped to a database table. In
this project, an `Event` entity will represent event records in MySQL.

**Q11. What is a DTO? Why might we use one?**

**Answer:** DTO stands for Data Transfer Object. It carries data between
application layers or between the API and client. DTOs help us control
which fields clients can send or receive, rather than exposing the
entity directly.

**Q12. Why separate controller, service, and repository layers?**

**Answer:** Separation of responsibilities makes the application easier
to understand, maintain, test, and extend. Each layer has a clear
purpose.

### Database and JPA

**Q13. What is JPA?**

**Answer:** JPA stands for Java Persistence API. It is a Java
specification for mapping Java objects to relational database tables and
managing persistence.

**Q14. What is Hibernate?**

**Answer:** Hibernate is an ORM framework and a popular implementation
of the JPA specification. Spring Data JPA commonly uses Hibernate as its
JPA provider.

**Q15. What is ORM?**

**Answer:** ORM stands for Object-Relational Mapping. It maps Java
objects and classes to relational database tables and rows.

**Q16. What is Spring Data JPA?**

**Answer:** Spring Data JPA makes database access easier by providing
repository abstractions. It reduces the amount of repetitive
database-access code we need to write.

**Q17. What is the difference between JPA and Spring Data JPA?**

**Answer:** JPA defines the persistence standard and its APIs. Spring
Data JPA builds on JPA and provides repository interfaces and convenient
methods to reduce boilerplate code.

**Q18. What is a primary key?**

**Answer:** A primary key uniquely identifies each row in a database
table. In our event table, an event ID can act as the primary key.

### REST API and HTTP

**Q19. What is a REST API?**

**Answer:** A REST API is an interface that allows systems to
communicate using HTTP. It commonly uses resources, URLs, and HTTP
methods such as GET, POST, PUT, and DELETE.

**Q20. What is the difference between GET and POST?**

**Answer:** GET is generally used to retrieve data. POST is generally
used to submit data and create a new resource.

**Q21. What is the difference between PUT and PATCH?**

**Answer:** PUT is generally used to replace a resource, while PATCH is
used to apply a partial update. The exact behavior depends on how the
API is designed.

**Q22. What is the difference between `@Controller` and
`@RestController`?**

**Answer:** `@Controller` is commonly used for MVC controllers that
return views. `@RestController` combines `@Controller` and
`@ResponseBody`, so returned values are written directly to the HTTP
response body, commonly as JSON.

**Q23. What is `@GetMapping`?**

**Answer:** `@GetMapping` maps HTTP GET requests to a controller method.

**Q24. What is `@PostMapping`?**

**Answer:** `@PostMapping` maps HTTP POST requests to a controller
method, commonly used to create a resource.

**Q25. What is Postman used for?**

**Answer:** Postman is an API development and testing tool. We can send
HTTP requests, provide JSON request bodies, inspect responses, and
verify status codes.

### Java and application quality

**Q26. What is an exception?**

**Answer:** An exception is an event that interrupts the normal flow of
program execution. Java provides exception-handling mechanisms such as
`try`, `catch`, `finally`, and `throw`.

**Q27. Why is validation important?**

**Answer:** Validation checks incoming data before the application
processes or saves it. For example, an event title should not be blank
and a required event date should be provided.

**Q28. What is the purpose of `@Valid`?**

**Answer:** `@Valid` asks Spring to validate an input object using its
validation constraints, such as `@NotBlank` or `@NotNull`, when
validation is configured.

**Q29. What is the difference between compile time and runtime?**

**Answer:** Compile time is when source code is checked and converted
into bytecode. Runtime is when the application is executing.

**Q30. What is unit testing?**

**Answer:** Unit testing checks a small, isolated part of an
application, such as a service method, to verify that it behaves as
expected.

## 8. Project-Based Interview Questions to Prepare

These questions should be answered based on the features actually
implemented. Do not claim a feature is complete before it has been built
and tested.

1.  How do you create a new event?
2.  Which fields does your Event entity contain, and why?
3.  How does your application connect to MySQL?
4.  How do you handle an event ID that does not exist?
5.  How do you validate an event title and date?
6.  How do you update only an event's status?
7.  How do you search events by title?
8.  How do you filter events by status or date?
9.  How do you handle exceptions and return meaningful HTTP status
    codes?
10. How did you test your APIs in Postman?

### A simple project explanation for interviews

> I am developing an Event & Reminder Management System using Java 21,
> Spring Boot, Spring Data JPA, and MySQL. The application is designed
> to manage events through REST APIs. I am following a layered
> architecture with controller, service, repository, and entity
> packages. The planned features include CRUD operations, event status
> management, search, and filtering. I am also using Postman to test the
> APIs.

Update this explanation as the project progresses so it accurately
reflects what is completed.

## 9. Learning Resources

Prefer official documentation for accurate and up-to-date explanations.

### Java

-   [Dev.java --- Learn Java](https://dev.java/learn/)
-   [Java 21 Documentation](https://docs.oracle.com/en/java/javase/21/)
-   [Java Tutorials and Guides](https://dev.java/)

### Spring Boot and Spring

-   [Spring Boot Reference
    Documentation](https://docs.spring.io/spring-boot/reference/)
-   [Spring Guides](https://spring.io/guides)
-   [Building a RESTful Web
    Service](https://spring.io/guides/gs/rest-service)
-   [Accessing Data with
    JPA](https://spring.io/guides/gs/accessing-data-jpa)

### Database and tools

-   [MySQL Documentation](https://dev.mysql.com/doc/)
-   [Postman Learning Center](https://learning.postman.com/)
-   [Maven Documentation](https://maven.apache.org/guides/)
-   [Git Documentation](https://git-scm.com/doc)
-   [GitHub Docs](https://docs.github.com/)

### Practice topics

Study and practise these topics alongside the project:

-   Java basics, OOP, collections, strings, and exception handling
-   Java 8+ features: lambda expressions and Stream API
-   SQL: SELECT, INSERT, UPDATE, DELETE, JOIN, GROUP BY, and indexes
-   HTTP methods, status codes, JSON, and REST principles
-   Spring Boot annotations and dependency injection
-   JPA entities, relationships, and repository methods
-   Validation, exception handling, and unit testing
-   Git commits, branches, and README documentation

## 10. GitHub Notes

Before pushing the project to a public GitHub repository:

-   Do not commit database passwords or other secrets.
-   Keep generated folders such as `target/` out of version control.
-   Add clear commit messages describing each change.
-   Update this README when new features are implemented.
-   Include API request and response examples after the endpoints are
    ready.

### Example Git commands

``` bash
git init
git add .
git commit -m "Initial Event Reminder project setup"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the URL of your own GitHub
repository.

------------------------------------------------------------------------

## 11. Current Progress

Use this checklist to track the project:

-   [ ] Project setup and dependency review
-   [ ] MySQL database created
-   [ ] Spring Boot connected to MySQL
-   [ ] Event entity created
-   [ ] Event repository created
-   [ ] Event service implemented
-   [ ] Event controller implemented
-   [ ] Create and view APIs tested
-   [ ] Update and delete APIs tested
-   [ ] Validation and exception handling added
-   [ ] Search and filtering added
-   [ ] Automated tests added
-   [ ] GitHub README and API documentation updated
