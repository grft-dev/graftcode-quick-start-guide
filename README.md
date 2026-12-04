# Graftcode Quick Start Guide

Hands-on tutorials that take you from zero to working Graftcode integration - each one self-contained, each completable in minutes.

## What is Graftcode?

Graftcode lets you connect frontends, backends, and services without writing APIs, generating SDKs, or maintaining client layers.

Instead, you:
- **Write** public methods in your language of choice.
- **Run** them on Graftcode Gateway - it discovers and exposes your methods automatically.
- **Install** a strongly-typed client (called a **Graft**) in any other app using a regular package manager command.
- **Call** remote methods as if they were local code.

Behind the scenes, communication is handled through Graftcode's Hypertube protocol - native runtime integration with binary messaging. No REST, no gRPC, no generated wrappers. In benchmarks, it processes calls up to 70% faster than traditional web services and uses a fraction of the CPU compared to REST or gRPC.

On top of that, Graftcode also:
- **Exposes MCP automatically** - every hosted service gets a [Model Context Protocol](https://modelcontextprotocol.io/) endpoint out of the box, so AI agents can call your methods directly. If your project already has a REST API, it stays intact - Graftcode adds this new layer alongside it.
- **Lets you use modules from any language** - install a module from Python, Java, .NET, or JavaScript into any project through your package manager and call it like a native import.
- **Switches between monolith and microservices** - run a module in-process or as a remote service, and move between the two by changing one configuration value. No rewrite, no new clients, no new endpoints.

> Watch the short intro video to see Graftcode in action:

<iframe src="https://share.descript.com/embed/xDrYh06ZJfd" width="640" height="360" frameborder="0" allowfullscreen></iframe>

## Tutorials

Each tutorial is **self-contained** - pick the scenario that interests you and follow it from start to finish. No previous tutorial is required. Every tutorial is available in multiple languages - choose the one that matches your stack.

| # | Tutorial | What you'll do | Languages |
|---|----------|----------------|-----------|
| 1 | [**Connect Frontend to Backend**](/quick-start/connect-frontend-to-backend) | Call a live backend service from a frontend app using a Graft - no REST client, no DTOs. | [React](1-connect-frontend-to-backend/react.md) · [Vue](1-connect-frontend-to-backend/vue.md) · [Angular](1-connect-frontend-to-backend/angular.md) · [Next.js](1-connect-frontend-to-backend/nextjs.md) · [VanillaJS](1-connect-frontend-to-backend/vanillajs.md) · [Svelte](1-connect-frontend-to-backend/svelte.md) · [SolidJS](1-connect-frontend-to-backend/solidjs.md) · [Preact](1-connect-frontend-to-backend/preact.md) · [Astro](1-connect-frontend-to-backend/astro.md) · [Qwik](1-connect-frontend-to-backend/qwik.md) · [WebAssembly](1-connect-frontend-to-backend/webassembly.md) |
| 2 | [**Expose a Backend Service**](/quick-start/expose-backend/) | Turn a class or module into a remotely callable service with Graftcode Gateway and Docker. | [JavaScript](2-expose-backend/javascript.md) · [.NET](2-expose-backend/dotnet.md) · [Python](2-expose-backend/python.md) · [Java](2-expose-backend/java.md) · [PHP](2-expose-backend/php.md) · [Ruby](2-expose-backend/ruby.md) |
| 3 | [**Connect Microservices**](/quick-start/connect-microservices/) | Connect one backend service to another by installing a Graft and calling remote methods like local code. | [JavaScript](3-connect-microservices/javascript.md) · [.NET](3-connect-microservices/dotnet.md) · [Python](3-connect-microservices/python.md) · [Java](3-connect-microservices/java.md) · [PHP](3-connect-microservices/php.md) · [Ruby](3-connect-microservices/ruby.md) |
| 4 | [**Use Modules from Any Technology**](/quick-start/use-modules-from-any-technology/) | Use a module from another language directly in your service - no REST wrapper, no rewrite. | [JavaScript](4-use-modules-from-any-technology/javascript.md) · [.NET](4-use-modules-from-any-technology/dotnet.md) · [Python](4-use-modules-from-any-technology/python.md) · [Java](4-use-modules-from-any-technology/java.md) · [PHP](4-use-modules-from-any-technology/php.md) · [Ruby](4-use-modules-from-any-technology/ruby.md) |
| 5 | [**Expose MCP for AI**](/quick-start/expose-mcp/) | Make your service callable by AI agents through the Model Context Protocol. | [JavaScript](5-expose-mcp/javascript.md) · [.NET](5-expose-mcp/dotnet.md) · [Python](5-expose-mcp/python.md) · [Java](5-expose-mcp/java.md) · [PHP](5-expose-mcp/php.md) · [Ruby](5-expose-mcp/ruby.md) |
| 6 | [**Switch Between Monolith and Microservices**](/quick-start/switch-between-monolith-and-microservices/) | Run a module in-process, then extract it as a separate microservice - by changing one config value. | [JavaScript](6-switch-between-monolith-and-microservices/javascript.md) · [.NET](6-switch-between-monolith-and-microservices/dotnet.md) · [Python](6-switch-between-monolith-and-microservices/python.md) · [Java](6-switch-between-monolith-and-microservices/java.md) · [PHP](6-switch-between-monolith-and-microservices/php.md) · [Ruby](6-switch-between-monolith-and-microservices/ruby.md) |

### Prerequisites

All tutorials require:

- [Docker](https://docs.docker.com/get-docker/) installed and running
- No Graftcode account needed - everything works locally out of the box

Depending on the language you choose, you'll also need one of:

- [Node.js](https://nodejs.org/) - for JavaScript, React, Vue, Angular, Next.js, VanillaJS, Svelte, SolidJS, Preact, Astro, Qwik, and WebAssembly tutorials
- [.NET SDK](https://dotnet.microsoft.com/download) - for .NET tutorials
- [Python](https://www.python.org/downloads/) - for Python tutorials
- [JDK 21](https://adoptium.net/) and [Maven](https://maven.apache.org/download.cgi) - for Java tutorials
- [PHP](https://www.php.net/downloads/) and [Composer](https://getcomposer.org/) - for PHP tutorials
- [Ruby](https://www.ruby-lang.org/en/downloads/) and [Bundler](https://bundler.io/) - for Ruby tutorials

## Learn More

- [graftcode.com](https://graftcode.com/) - product overview, features, and how-it-works walkthrough
- [Quick start](https://docs.graftcode.com/quick-start) - these tutorials on the docs site
- [Quick start courses](https://docs.graftcode.com/reference/quick-start-courses) - index of every course and runtime
- [graftcode-documentation](https://github.com/grft-dev/graftcode-documentation) - source mirrored by the docs portal

## After this tutorial

Local tutorials run without accounts or call credentials. Two rules matter when you publish a real service:

**Invocation authentication.** A Project Key identifies the gateway and the registry. It does not authorize a call. Pass a token as a method argument, or as a header through the generated helpers (`GraftConfig` / `setHeaders`), before the first call, and validate it inside the Receiver method before any business effect. See [Authenticate graft calls](https://docs.graftcode.com/how-to-guides/authenticate-graft-calls) and [Authentication and authorization operations](https://docs.graftcode.com/operations/authentication-and-authorization-operations).

**Plain DTOs.** Keep the public callable surface to primitives, strings, and plain DTOs whose fields are those types. Framework types, streams, and many generic collections can be public in source and still break package generation (HTTP 422). See [Public surface vs implementation](https://docs.graftcode.com/core-concepts/public-surface-vs-implementation) and [Callable surface](https://docs.graftcode.com/core-concepts/callable-surface).

> Ready? Pick a tutorial above and start building.
