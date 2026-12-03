---
title: ".NET"
description: "Turn a .NET class into a remotely callable backend service with Graftcode Gateway - no controllers, no REST routes, no OpenAPI specs. Any public method becomes instantly available to call from any language."
---

## Goal

Turn a .NET class into a remotely callable backend service using Graftcode Gateway - no controllers, no REST routes, no OpenAPI specs needed.

### What You'll See

- Create a small .NET class library with public methods.
- Host it through Graftcode Gateway using Docker.
- Explore the exposed methods in Graftcode Vision - your service is now accessible from any app as a strongly-typed client.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [.NET SDK 9](https://dotnet.microsoft.com/download) installed locally (matches the `sdk:9.0` Docker image used below)

## Step 1. Create a project folder

Create a new .NET class library project targeting `net9.0` (required so the project matches the Docker SDK image; a newer local SDK would otherwise create `net10.0`):

```bash
dotnet new classlib -n EnergyService -f net9.0
cd EnergyService
```

## Step 2. Write a .NET class with public methods

Delete the auto-generated `Class1.cs` and create a file `EnergyPriceCalculator.cs`:

```csharp
namespace EnergyService;

public class EnergyPriceCalculator
{
    public static int GetPrice()
    {
        return new Random().Next(100, 105);
    }
}
```

This is a plain C# class - no attributes, no frameworks, no special annotations. Any public method you write here will automatically become available for remote consumption once hosted through Graftcode Gateway.

## Step 3. Host it with Graftcode Gateway

**If `dotnet publish` fails with NU1301.** A NuGet config outside this project is adding a feed this restore cannot reach. The tutorial still works. The image build publishes inside a clean SDK container, which does not read that config. To publish on your machine, add `nuget.config` in this folder. `<clear />` drops inherited feeds. Listing nuget.org without it leaves the broken feed in place.

Create `nuget.config`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
  </packageSources>
</configuration>
```

Create a `Dockerfile` in the project root:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0

WORKDIR /usr/app

COPY . /usr/app/

RUN dotnet build
RUN dotnet publish -c Release -o /usr/app/

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 80

CMD ["gg", "--modules", "EnergyService.dll"]
```

The key line is the last one - `gg` (Graftcode Gateway) analyzes your `EnergyService.dll`, discovers all public methods in your assembly, and exposes them automatically. The **`--port` listener (default `80`) carries WebSocket traffic** (for example `ws://localhost:80/ws`) **and serves HTTP** for Graftcode Vision, MCP, and `/status` on the **same TCP port** (for example `http://localhost:80/GV`). Gateway also starts a **second HTTP listener on `--httpPort`** (default `81`); you can map that in Docker too, but one host port is enough for this tutorial.

<collapsible title="🐳 Understanding the Dockerfile - click to see what each line does">

- **FROM mcr.microsoft.com/dotnet/sdk:9.0** - Uses the official .NET 9 SDK image as the base, which includes everything needed to build and run .NET applications.
- **COPY . /usr/app/** - Copies your project files (including `EnergyPriceCalculator.cs` and the `.csproj`) into the container.
- **RUN dotnet publish -c Release -o /usr/app/** - Builds and publishes the project in Release mode, outputting the compiled assembly to `/usr/app/` (the container working directory, so Gateway finds `EnergyService.dll` there).
- **RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb** - `curl` downloads the installer, `dpkg -i gg.deb` installs Graftcode Gateway, and `rm gg.deb` removes the package.
- **EXPOSE 80** - The default `--port`: WebSocket for Graft calls **and** HTTP for Vision (`/GV`), MCP (`/mcp`), and `GET /status` on the same listener.
- **CMD ["gg", "--modules", "EnergyService.dll"]** - Runs Graftcode Gateway. `--modules` points Gateway at the published assembly to analyze; it discovers public methods and makes them callable. `--modules` is optional when the same directory as `gg` contains only one target DLL.

</collapsible>

Build and run the container:

```bash
docker build --no-cache --pull -t myenergyservice-dotnet:test .
docker run -d -p 80:80 --name graftcode_demo_dotnet myenergyservice-dotnet:test
```

Your .NET service is now running and exposed through Graftcode Gateway.

## Step 4. Explore the service in Graftcode Vision

Open [http://localhost:80/GV](http://localhost:80/GV) in your browser.

Gateway startup logs often print that Graftcode Vision is available on **`http://localhost:80`** — that matches this tutorial's single port mapping (`-p 80:80`).

You will see all public methods from your .NET class - their names, parameter types, and return types. Graftcode Vision also provides:

- A **"Try it out"** button to call methods live, directly from the browser.
- A **package manager command** (npm, NuGet, PyPI, etc.) to install this service as a strongly-typed client in any other application.

## Step 5. Run with a Project Key (recommended for real-world usage)

Everything above works without any account - perfect for learning and local development. When you're ready for real-world usage, create a free account at [portal.graftcode.com](https://portal.graftcode.com), set up a project, and copy its **Project Key**.

Then pass the key when starting your gateway:

```dockerfile
CMD ["gg", "--modules", "EnergyService.dll", "--projectKey", "YOUR_PROJECT_KEY"]
```

A Project Key gives you:

- **Stable registry URL** - consumers always find and update your Graft through a permanent address, so install commands don't change when you redeploy.
- **Portal visibility** - see all your gateways and exposed services in one place at [gateways.graftcode.com](https://gateways.graftcode.com/).
- **Access control** - decide who can download your Grafts using package manager authentication and permissions.
- **Call credentials** - a Project Key does not authorize an individual call. Pass a token as a method parameter or through the generated header helpers (`SetHeaders` / `setHeaders`), and reject a missing or invalid token in the Receiver before any business effect. See [Authenticate graft calls](https://docs.graftcode.com/how-to-guides/authenticate-graft-calls) and [Authentication and authorization operations](https://docs.graftcode.com/operations/authentication-and-authorization-operations).
- **Public types** - primitives, strings, and plain models built from those fields belong on the callable surface. Framework types the engine cannot parse (for example `List<T>`, `Stream`, `System.Type`) fail package generation with HTTP 422. See [Public surface vs implementation](https://docs.graftcode.com/core-concepts/public-surface-vs-implementation) and [Callable surface](https://docs.graftcode.com/core-concepts/callable-surface).
- **MCP endpoint** - Graftcode Gateway automatically exposes an [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) endpoint alongside your service, making your methods callable by AI agents and LLM-based tools out of the box.

## Step 6. Call it from another app

Your service is now accessible from any application. From Graftcode Vision, select your target package type - for example `NuGet` - and copy the generated install command. That installs a **Graft**: a strongly-typed client that lets any app call your service methods directly.

```csharp
using graft.nuget.energypricecalculator;

var price = await EnergyPriceCalculator.GetPrice();
Console.WriteLine(price);
```

No REST clients, no request/response models, no endpoint URLs in your code. When you add or update a public method, consumers update their Graft with a single package manager command.

<collapsible title="Old Way vs New Way">

### Without Graftcode

Exposing backend logic for remote consumption typically requires:

- Designing and implementing REST or gRPC endpoints for each operation
- Defining request and response DTOs / schemas
- Writing or generating an OpenAPI / Protobuf spec
- Building or generating client SDKs for each consumer technology
- Maintaining and versioning the API contract over time
- Updating all clients whenever the backend changes

### With Graftcode

- Write your business logic as plain public methods - no controllers, no routes, no specs
- Run it on Graftcode Gateway with one Dockerfile
- Consumers install a typed Graft via their package manager and call methods directly
- When you add or change a method, consumers update with one command - like any other dependency

> Your .NET class is now a fully accessible backend service - with one Dockerfile and two commands. Any public method you add is instantly discoverable and callable from any language and any platform. No endpoint design, no client SDK maintenance, no integration code.

![Old Way vs Graftcode](../assets/BackendOldWayNewWay.png)

</collapsible>
