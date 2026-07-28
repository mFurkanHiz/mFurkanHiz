## Mert Furkan Hız

Backend developer, mostly .NET. I like the part of a system that nobody sees on the
storefront: what happens to an order after the payment goes through, who reserves the stock,
what the state machine is allowed to do next.

### What I am building

**[OpsCommerce](https://github.com/mFurkanHiz/opscommerce-showcase)** is the project I spend
my time on. It is an operations-first commerce platform: order lifecycle, deposit payments,
per-warehouse inventory with Available-To-Promise numbers, courier fulfillment, returns and
production orders, all multi-tenant and all written to an audit trail you can replay.

ASP.NET Core on .NET 10, EF Core, SQL Server, Next.js 15 on the front, Docker Compose and
GitHub Actions behind it. The full platform is private; the public repository is a curated
showcase with the domain core, its tests running in CI, and the architecture docs. There is
a [live demo](https://opscommerce-demo.rapidconfigs.com).

**[FieldGuard](https://github.com/mFurkanHiz/fieldguard)** came out of that work. Encrypting a
database column is easy; the parts nobody writes about are rotating the key a year later
without rewriting the table, and noticing when a stored value has been edited. It is two small
packages around .NET's AES-GCM, with a versioned payload format so the algorithm can change
later, and 36 tests that are mostly about the failure cases.

### Other things here

The rest of the repositories are older and smaller, and I have left them up on purpose. They
are where I learned this stuff.

- **[GeoGuess](https://github.com/mFurkanHiz/GeoGuess)** — a GeoGuessr-style game API.
  Haversine distances, an exponential scoring curve, and a
  [Chrome extension](https://github.com/mFurkanHiz/GeoAddr) I wrote to collect the locations
  because doing it by hand was unbearable.
- **[food-order](https://github.com/mFurkanHiz/food-order)** — MERN, my first full-stack
  project. React and Redux, Express, MongoDB, Stripe checkout.
- **[ETrade](https://github.com/mFurkanHiz/ETrade)** — a seven-project layered solution.
  Built it to find out what actually changes when you put a repository and a unit of work
  between the controller and the database.
- **[champions-league-simulator](https://github.com/mFurkanHiz/champions-league-simulator)** —
  a group stage draw that has to respect pot and country constraints, which turns out to be
  the hard part.

Each README says what the project does not do as well as what it does. That part is usually
more useful.

### Working with

`C#` `ASP.NET Core` `EF Core` `SQL Server` `JavaScript` `React` `Next.js` `Node.js`
`Express` `MongoDB` `Docker` `GitHub Actions`
