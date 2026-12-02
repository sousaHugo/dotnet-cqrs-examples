# dotnet-cqrs-examples

CQRS (Command Query Responsibility Segregation) implementations in .NET, **with and without MediatR**, side by side.

> **Status:** 🚧 Work in progress. This repository currently contains only documentation. The sections below describe the planned scope; nothing listed under [Roadmap](#roadmap) is implemented yet.

## Overview

CQRS is often presented as inseparable from MediatR. It is not. CQRS is a pattern about **separating the models and code paths that change state (commands) from those that read state (queries)**. MediatR is just one way to dispatch a request to its handler.

This repository aims to show, with the same business scenario implemented twice:

1. **CQRS without MediatR** — explicit handlers injected directly, plus an optional small hand-written dispatcher.
2. **CQRS with MediatR** — the same use cases using `IRequest` / `IRequestHandler` and pipeline behaviors.

The goal is to make the trade-offs visible so you can decide which approach fits your project, instead of adopting a library by default.

## What is CQRS?

| Aspect | Command | Query |
|---|---|---|
| Intent | Change state (create, update, delete) | Read state |
| Return value | Nothing, an identifier, or a result/error | Data (DTO / read model) |
| Side effects | Yes | No |
| Validation | Business rules and invariants | Input/filter validation only |
| Typical model | Domain model / aggregates | Flat, read-optimized projections |

Key ideas:

- A **command** expresses an intention: `CreateProduct`, `ChangeProductPrice`.
- A **query** asks a question: `GetProductById`, `ListProducts`.
- Each has exactly one **handler**.
- CQRS does **not** require separate databases, event sourcing or messaging. Those are optional, independent decisions. This repository starts with a single data store.

```mermaid
flowchart LR
    Client -->|POST / PUT / DELETE| CMD[Command]
    Client -->|GET| QRY[Query]
    CMD --> CH[Command Handler]
    QRY --> QH[Query Handler]
    CH --> WM[(Write model)]
    QH --> RM[(Read model)]
    WM -. same store initially .- RM
```

## Planned Approaches

### 1. Without MediatR

Two variants, from simplest to more structured:

**a) Direct handler injection** — endpoints depend on the concrete handler they need. No abstraction, no reflection.

```csharp
app.MapPost("/products", async (
    CreateProductCommand command,
    CreateProductHandler handler,
    CancellationToken ct) =>
{
    var id = await handler.HandleAsync(command, ct);
    return Results.Created($"/products/{id}", new { id });
});
```

**b) Custom dispatcher** — minimal `ICommandHandler<TCommand, TResult>` / `IQueryHandler<TQuery, TResult>` interfaces, registered in the built-in DI container, with decorators for cross-cutting concerns (logging, validation).

```csharp
public interface ICommandHandler<in TCommand, TResult>
{
    Task<TResult> HandleAsync(TCommand command, CancellationToken cancellationToken);
}

public interface IQueryHandler<in TQuery, TResult>
{
    Task<TResult> HandleAsync(TQuery query, CancellationToken cancellationToken);
}
```

### 2. With MediatR

The same use cases implemented with MediatR:

```csharp
public sealed record CreateProductCommand(string Name, decimal Price) : IRequest<Guid>;

public sealed class CreateProductHandler : IRequestHandler<CreateProductCommand, Guid>
{
    public async Task<Guid> Handle(CreateProductCommand request, CancellationToken cancellationToken)
    {
        // ...
    }
}

app.MapPost("/products", async (CreateProductCommand command, ISender sender, CancellationToken ct) =>
{
    var id = await sender.Send(command, ct);
    return Results.Created($"/products/{id}", new { id });
});
```

Cross-cutting concerns are implemented with `IPipelineBehavior<TRequest, TResponse>`.

## Comparison

| Criterion | Direct injection | Custom dispatcher | MediatR |
|---|---|---|---|
| External dependency | None | None | MediatR package |
| Discoverability ("go to definition") | Excellent | Good | Weaker (indirection via `Send`) |
| Boilerplate | Minimal | Low | Low |
| Cross-cutting concerns | Manual | Decorators | Pipeline behaviors |
| Notifications / pub-sub | Manual | Manual | Built-in (`INotification`) |
| Learning curve | Lowest | Low | Low–medium |
| Licensing | N/A | N/A | Check current terms (see below) |
| Performance overhead | None | Negligible | Small (reflection/DI resolution) |

### Licensing note

Starting with version 13 (2025), MediatR is distributed under a commercial license model with a free tier for certain users (e.g. small companies, non-profits, education). Always check the [current license terms](https://mediatr.io/) before adopting it in a commercial project. This is one of the reasons the "without MediatR" approach is presented first.

## When to use CQRS

Good fit:

- Read and write workloads have different shapes or scaling needs.
- Complex business rules on the write side, simple projections on the read side.
- You want small, focused, independently testable use cases.

Probably not worth it:

- Simple CRUD with little business logic.
- Very small applications where the extra types add noise.
- Teams that would introduce it only "because it is best practice".

## Planned Technologies

- .NET 10 / C#
- ASP.NET Core Minimal APIs
- Entity Framework Core (provider to be defined: SQL Server and/or PostgreSQL)
- MediatR (only in the MediatR sample)
- xUnit for tests
- Scalar for API documentation

## Planned Project Structure

Subject to change once implementation starts:

```text
dotnet-cqrs-examples/
├── src/
│   ├── WithoutMediatR/       # Direct injection + custom dispatcher
│   └── WithMediatR/          # Same use cases using MediatR
├── tests/
│   ├── WithoutMediatR.Tests/
│   └── WithMediatR.Tests/
└── README.md
```

Each sample will use a feature-oriented (vertical slice) layout, for example:

```text
Features/
└── Products/
    ├── CreateProduct/
    │   ├── CreateProductCommand.cs
    │   ├── CreateProductHandler.cs
    │   └── CreateProductEndpoint.cs
    └── GetProductById/
        ├── GetProductByIdQuery.cs
        ├── GetProductByIdHandler.cs
        └── GetProductByIdEndpoint.cs
```

## Roadmap

- [ ] Define the sample business domain and use cases
- [ ] CQRS without MediatR — direct handler injection
- [ ] CQRS without MediatR — custom dispatcher with decorators (logging, validation)
- [ ] CQRS with MediatR — requests, handlers and pipeline behaviors
- [ ] Unit tests for handlers and business rules (xUnit)
- [ ] Integration tests for HTTP endpoints
- [ ] Separate read model / projections example
- [ ] Benchmarks comparing dispatch overhead
- [ ] CI with GitHub Actions

## Getting Started

There is no code to run yet. Once the samples are added, this section will describe prerequisites (.NET 10 SDK) and how to run each sample and its tests.

## References

- Martin Fowler — [CQRS](https://martinfowler.com/bliki/CQRS.html)
- Greg Young — [CQRS Documents](https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf)
- Microsoft Learn — [CQRS pattern](https://learn.microsoft.com/azure/architecture/patterns/cqrs)
- [MediatR on GitHub](https://github.com/jbogard/MediatR)

## License

This project is licensed under the [MIT License](LICENSE).
