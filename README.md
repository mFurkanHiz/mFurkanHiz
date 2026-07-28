# Mert Furkan Hız

**Backend Software Engineer | .NET / C# | APIs, integrations and operational systems**

I build backend-heavy products where business rules, integrations and operational workflows matter more than the storefront. My recent production work includes B2B/B2C travel systems, background workers, approval flows, payment and partner integrations, encryption pipelines, and SQL-backed operational modules.

Based in Istanbul, Türkiye. Open to remote backend roles and relocation opportunities.

## Selected work

### [OpsCommerce](https://github.com/mFurkanHiz/opscommerce-showcase)

An operations-first, multi-tenant commerce platform covering guarded order lifecycles, deposit payments, warehouse inventory with Available-To-Promise calculations, courier fulfillment, returns, production orders and a replayable audit trail.

- ASP.NET Core on .NET 10, EF Core and SQL Server
- Explicit state machines and business-rule enforcement
- Atomic stock reservations and overselling protection
- 85+ tests in the full project; public domain tests run in CI
- Docker Compose, GitHub Actions, Nginx and Cloudflare
- [Live demo](https://opscommerce-demo.rapidconfigs.com)

The full application is private; the public repository contains a reviewable domain core, tests, architecture documentation and selected service-layer highlights.

### [FieldGuard](https://github.com/mFurkanHiz/fieldguard)

Two small .NET packages for authenticated field-level encryption using AES-256-GCM.

- Versioned payload format
- Key rotation without an immediate table rewrite
- Tamper detection and explicit failure modes
- EF Core `IsEncrypted(...)` integration
- 36 tests, including corrupted payloads, retired keys and rotation scenarios

### [GeoGuess](https://github.com/mFurkanHiz/GeoGuess)

A backend API for a GeoGuessr-style game, with Haversine distance calculations, an exponential scoring curve and per-player panorama allocation. The companion [GeoAddr](https://github.com/mFurkanHiz/GeoAddr) Chrome extension collects Street View locations.

### Earlier learning projects

- [food-order](https://github.com/mFurkanHiz/food-order) — MERN full-stack ordering app with Redux, Express, MongoDB and Stripe
- [ETrade](https://github.com/mFurkanHiz/ETrade) — seven-project ASP.NET Core MVC solution exploring repositories and Unit of Work
- [BloggieWeb](https://github.com/mFurkanHiz/BloggieWeb) — ASP.NET Core MVC blog using repositories and EF Core many-to-many relationships
- [champions-league-simulator](https://github.com/mFurkanHiz/champions-league-simulator) — constraint-aware group-stage draw and match simulation

These repositories are kept public as an honest record of progression. Their READMEs describe both what works and what remains incomplete.

## Production background

Most recently, I worked on a production travel-tech platform serving B2B partners and B2C customers. My responsibilities included backend ownership for a corporate platform, entitlement and usage logic, approval workflows, route control, background automation, encryption, push notifications, and third-party integrations.

## Core stack

`C#` `ASP.NET Core` `.NET 8/9/10` `EF Core` `SQL Server` `REST APIs` `Background Workers` `Docker` `Linux` `Nginx` `GitHub Actions` `React` `Next.js` `Node.js` `MongoDB`

## Contact

- [LinkedIn](https://www.linkedin.com/in/mertfurkanhiz)
- [Email](mailto:mertfurkan.hiz@gmail.com)
