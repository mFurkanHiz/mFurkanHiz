# Mert Furkan Hız

**.NET Backend Software Engineer | APIs, integrations, background workers and operational systems**

I build backend-heavy products where business rules, integrations, data integrity and operational workflows matter. My recent production experience includes B2B/B2C travel systems, corporate platform ownership, approval flows, payment and partner integrations, data protection, background automation and SQL-backed operational modules.

Based in Istanbul, Türkiye. Open to remote backend roles with Türkiye-based and international teams, and to relocation opportunities.

## Featured work

### [OpsCommerce](https://github.com/mFurkanHiz/opscommerce-showcase)

An operations-first, multi-tenant commerce platform covering guarded order lifecycles, deposit payments, warehouse inventory with Available-To-Promise calculations, courier fulfillment, returns, production orders and a replayable audit trail.

- ASP.NET Core on .NET 10, EF Core and SQL Server
- Explicit state machines and business-rule enforcement
- Atomic stock reservations and overselling protection
- 85+ tests in the full project; public domain tests run in CI
- Docker Compose, GitHub Actions, Nginx and Cloudflare
- [Live demo](https://opscommerce-demo.rapidconfigs.com)

The complete application is private. The public repository contains a reviewable domain core, automated tests, architecture documentation and selected service-layer highlights.

### [FieldGuard](https://github.com/mFurkanHiz/fieldguard)

Two small .NET packages for authenticated field-level encryption using AES-256-GCM.

- Versioned encrypted payloads
- Key rotation while retaining access to data written with older keys
- Tamper detection and explicit failure modes
- EF Core `IsEncrypted(...)` integration
- 36 automated tests covering corruption, missing keys and rotation scenarios

### [ResilientWorkerKit](https://github.com/mFurkanHiz/ResilientWorkerKit)

A reliability layer for .NET background jobs: you keep writing plain jobs, the kit owns scheduling, retries, checkpoints, idempotency and execution history.

- Targets .NET 8 and .NET 10; in-memory and EF Core stores proven against one shared contract test suite, SQL Server included
- Crash-safe handling of planned runs (lease-based claims), failure classification and health checks
- CI on Linux and Windows, about 86% line coverage, versioned releases

### [JourneyOS](https://github.com/mFurkanHiz/journeyos-showcase)

A door-to-door multimodal trip planner that composes whole journeys (walks, rides, flights, trains, ferries, waits, hotel nights) and scores them for fastest, cheapest and balanced profiles.

- .NET 10 and React with Vite
- Deterministic mock providers behind swappable adapter seams
- Unit, integration and end-to-end tests in CI

## Engineering focus

`C#` `ASP.NET Core` `.NET 8/9/10` `EF Core` `SQL Server` `REST APIs` `Background Workers` `Integrations` `Docker` `Linux` `Nginx` `GitHub Actions`

I am particularly interested in backend systems with complex domain rules, external integrations, asynchronous processing, data consistency and production operations.

## Contact

- [LinkedIn](https://www.linkedin.com/in/mertfurkanhiz)
- [Email](mailto:mertfurkan.hiz@gmail.com)
