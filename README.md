# Module 02 – ASP.NET Core and Web API Development

This module teaches you to build enterprise HTTP APIs with ASP.NET Core. You will create a Web API, follow a request through the pipeline, and add middleware, dependency injection, validation, authentication, authorization, versioning, background work, real-time updates, and health checks.

## Learning objectives

- Create and run an ASP.NET Core Web API.
- Explain the request processing pipeline.
- Add custom middleware and dependency injection.
- Choose singleton, scoped, and transient lifetimes correctly.
- Build controller and Minimal API endpoints.
- Bind and validate incoming models.
- Handle errors globally and write structured logs.
- Configure applications with the Options pattern.
- Secure APIs with JWT authentication and role-based authorization.
- Version APIs and publish OpenAPI documents.
- Run background services, SignalR hubs, and health checks.

## Prerequisites

- C# fundamentals from Module 01, or equivalent experience with classes, interfaces, async, and exceptions.
- Ability to send HTTP requests with a browser, curl, or an API client.

## Required software and technology

- .NET 10 SDK
- Git
- Visual Studio 2022, Visual Studio Code, or another C# editor
- An HTTP client such as curl, Postman, or the REST Client extension

Confirm the SDK:

```powershell
dotnet --version
```

The version must start with `10.`.

## Labs

1. [Creating Your First ASP.NET Core Web API](Labs/01-Creating-First-ASPNETCore-Web-API.md)
2. [Understanding ASP.NET Core Request Processing Pipeline](Labs/02-Understanding-Request-Processing-Pipeline.md)
3. [Implementing Custom Middleware](Labs/03-Implementing-Custom-Middleware.md)
4. [Implementing Dependency Injection and IoC](Labs/04-Implementing-Dependency-Injection-And-IoC.md)
5. [Understanding Singleton, Scoped and Transient Lifetimes](Labs/05-Understanding-Service-Lifetimes.md)
6. [Implementing Controllers and REST Endpoints](Labs/06-Implementing-Controllers-And-REST-Endpoints.md)
7. [Implementing Minimal APIs](Labs/07-Implementing-Minimal-APIs.md)
8. [Implementing Model Binding and Validation](Labs/08-Implementing-Model-Binding-And-Validation.md)
9. [Implementing Global Exception Handling](Labs/09-Implementing-Global-Exception-Handling.md)
10. [Implementing Logging and Structured Logging](Labs/10-Implementing-Logging-And-Structured-Logging.md)
11. [Managing Application Configuration and Options Pattern](Labs/11-Managing-Configuration-And-Options-Pattern.md)
12. [Implementing JWT Authentication](Labs/12-Implementing-JWT-Authentication.md)
13. [Implementing Role-Based Authorization](Labs/13-Implementing-Role-Based-Authorization.md)
14. [Implementing API Versioning and OpenAPI](Labs/14-Implementing-API-Versioning-And-OpenAPI.md)
15. [Implementing Background Services](Labs/15-Implementing-Background-Services.md)
16. [Implementing SignalR Real-Time Communication](Labs/16-Implementing-SignalR-Real-Time-Communication.md)
17. [Implementing Health Checks](Labs/17-Implementing-Health-Checks.md)

## Recommended learning sequence

Follow the labs in the order listed above. Each lab creates its own project and sample data.
