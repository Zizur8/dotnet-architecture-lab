# .NET Architecture & Design Patterns Lab

A hands-on engineering repository focused on software design patterns, domain modeling, modular architecture, and concurrency handling in C# / .NET.

Each module follows a **Naive vs. Refactored** approach:
1. **Naive:** A quick implementation showing coupling, rigid conditionals, or concurrency flaws.
2. **Refactored:** A clean solution applying the target pattern or architectural boundary.
3. **Tests:** Automated xUnit tests verifying behavior and edge cases.

## Roadmap

- [ ] **01 - Strategy & Factory Patterns:** Dynamic venue pricing and extra-hour rules without nested conditionals.
- [ ] **02 - Rich Domain & Value Objects:** Encapsulating booking invariants and time-slot validation.
- [ ] **03 - Hexagonal Architecture:** Isolating domain rules from ASP.NET Core and EF Core.
- [ ] **04 - Modular Monolith:** Enforcing module boundaries with separate schemas and NetArchTest.
- [ ] **05 - Concurrency & Idempotency:** Preventing double bookings and duplicate payment processing.
- [ ] **06 - Transactional Outbox:** Reliable event publishing within a single SQL transaction.