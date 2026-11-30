---
title: ".NET"
description: "Build two .NET classes in one project as a monolith, extract one into a separate module, then deploy it as a microservice with Graftcode — and switch freely between the two topologies with a single configuration change."
---

## Goal

Start with two .NET classes in a single project running as a monolith, extract one into its own module, then deploy it as a separate microservice using Graftcode. After that one-time setup, switch freely between monolith and microservice by changing a single configuration value — zero code changes.

### What You'll See

- Create two .NET classes in the same project — a price calculator and a billing service that calls it directly.
- Host both in a single container as a monolith.
- Extract the price calculator into its own project, turning the monolith into a modular monolith — two DLLs that still run together in one container.
- Deploy the price calculator into its own container as a standalone microservice.
- Update the billing service to use a Graft — the only code change in the entire tutorial.
- Switch between monolith and microservice by changing one environment variable — no code changes from that point on.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [.NET SDK 9](https://dotnet.microsoft.com/download) installed locally (matches the `sdk:9.0` Docker image used below)

## Step 1. Create a project folder

Create a new .NET class library project targeting `net9.0` (the same TFM as the Docker image):

```bash
dotnet new classlib -n EnergyPlatform -f net9.0
cd EnergyPlatform
```

## Step 2. Write the price calculator class

Delete the auto-generated `Class1.cs` and create `EnergyPriceCalculator.cs`:

```csharp
namespace EnergyPlatform;

public class EnergyPriceCalculator
{
    public static int GetPrice()
    {
        return new Random().Next(100, 105);
    }
}
```

## Step 3. Write the billing service

Create `BillingService.cs`:

```csharp
namespace EnergyPlatform;

public class BillingService
{
    public static int CalculateBill(int kwhUsed)
    {
        var price = EnergyPriceCalculator.GetPrice();
        return kwhUsed * price;
    }
}
```

A regular method call — the billing service references the price calculator directly within the same project. No Graftcode involved yet.

## Step 4. Host as a monolith

Create a `Dockerfile` in the project root:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0

WORKDIR /usr/app

COPY . /usr/app/

RUN dotnet publish -c Release -o /usr/app/publish

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 80

CMD ["gg", "--modules", "/usr/app/publish/EnergyPlatform.dll"]
```

Build and run:

```bash
docker build --pull -t dotnet-energy-platform:test .
docker run -d -p 80:80 --name energy_platform dotnet-energy-platform:test
```

`gg` (Graftcode Gateway) discovers both classes automatically and exposes all their public methods. The **`--port` listener (default `80`) carries WebSocket traffic** (for example `ws://localhost:80/ws`) **and serves HTTP** for Graftcode Vision on the **same TCP port** (for example `http://localhost:80/GV`). Gateway also starts a **second HTTP listener on `--httpPort`** (default `81`); you can map that in Docker too, but one host port is enough for this tutorial.

Open [http://localhost:80/GV](http://localhost:80/GV) and try calling `BillingService.CalculateBill` with a value like `250`. You'll see both `BillingService` and `EnergyPriceCalculator` listed with all their methods.

At this point, everything runs inside **one container** — both classes share a single process and a single DLL. This is your monolith.

### Host the monolith from the console

Publish the single-project DLL and listen on **port 8080**. Vision: [http://localhost:8080/GV](http://localhost:8080/GV).

```multi
#### PowerShell (Windows)

```powershell
dotnet publish -c Release -o ./publish
iwr https://grft.dev/get | iex
.\gg.exe --modules ./publish/EnergyPlatform.dll --port 8080
```

#### Bash (Linux)

```bash
dotnet publish -c Release -o ./publish
curl -fsSL https://grft.dev/get | sh
./gg --modules ./publish/EnergyPlatform.dll --port 8080
```

#### macOS (zsh or bash)

```bash
dotnet publish -c Release -o ./publish
curl -fsSL https://grft.dev/get | sh
./gg --modules ./publish/EnergyPlatform.dll --port 8080
```
```

## Step 5. Extract the price calculator into its own module

Before deploying the price calculator as a separate service, extract it into its own project. This turns the single-project monolith into a **modular monolith** — two assemblies that still run together in one container, but can be deployed independently.

From the `EnergyPlatform/` directory, restructure the project:

```bash
# Create a classic .sln (SDK 10+ defaults to .slnx — use -f sln so the Dockerfile path matches)
dotnet new sln -n EnergyPlatform -f sln

# Create the price calculator as its own class library
dotnet new classlib -n EnergyPriceCalculator -f net9.0
mv EnergyPriceCalculator.cs EnergyPriceCalculator/
rm EnergyPriceCalculator/Class1.cs

# Create the billing service as its own class library
dotnet new classlib -n BillingService -f net9.0
mv BillingService.cs BillingService/
rm BillingService/Class1.cs

# Add both projects to the solution
dotnet sln add EnergyPriceCalculator/EnergyPriceCalculator.csproj
dotnet sln add BillingService/BillingService.csproj

# The billing service needs to reference the price calculator
dotnet add BillingService/BillingService.csproj reference EnergyPriceCalculator/EnergyPriceCalculator.csproj

# Remove the old single-project file
rm EnergyPlatform.csproj
```

Your folder now looks like this:

```
EnergyPlatform/
├── EnergyPlatform.sln
├── Dockerfile
├── EnergyPriceCalculator/
│   ├── EnergyPriceCalculator.csproj
│   └── EnergyPriceCalculator.cs
└── BillingService/
    ├── BillingService.csproj
    └── BillingService.cs
```

The method calls stay the same. The only difference is they now compile into **separate DLLs**.

Update the `Dockerfile` to build the solution and load both modules:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0

WORKDIR /usr/app

COPY . /usr/app/

RUN dotnet publish EnergyPlatform.sln -c Release -o /usr/app/publish

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 80

CMD ["gg", "--modules", "/usr/app/publish/BillingService.dll,/usr/app/publish/EnergyPriceCalculator.dll"]
```

Rebuild and run:

```bash
docker stop energy_platform
docker rm energy_platform
docker build --pull -t dotnet-energy-platform:test .
docker run -d -p 80:80 --name energy_platform dotnet-energy-platform:test
```

Open [http://localhost:80/GV](http://localhost:80/GV) — everything works exactly as before. Both classes, same methods, same results. But now each module is its own DLL, ready to be deployed independently.

## Step 6. Update the price calculator namespace

Now that the price calculator lives in its own project, update its namespace to match the project name.

Update `EnergyPriceCalculator/EnergyPriceCalculator.cs`:

```csharp
namespace EnergyPriceCalculator;

public class EnergyPriceCalculator
{
    public static int GetPrice()
    {
        return new Random().Next(100, 105);
    }
}
```

Because the namespace and class share the same name, qualify the call in `BillingService/BillingService.cs`:

```csharp
namespace EnergyPlatform;

public class BillingService
{
    public static int CalculateBill(int kwhUsed)
    {
        var price = global::EnergyPriceCalculator.EnergyPriceCalculator.GetPrice();
        return kwhUsed * price;
    }
}
```

## Step 7. Deploy the price calculator as a separate microservice

Now let's say the price calculator needs to scale independently, or another team wants to own it. Because it's already its own project with its own DLL, we just need to host it on its own gateway.

Create `Dockerfile.priceCalculator` in the project root:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0

WORKDIR /usr/app

COPY . /usr/app/

RUN dotnet publish EnergyPriceCalculator/EnergyPriceCalculator.csproj -c Release -o /usr/app/publish

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 90
EXPOSE 91

CMD ["gg", "--modules", "/usr/app/publish/EnergyPriceCalculator.dll", "--httpPort", "91", "--port", "90", "--TCPServer", "--tcpPort=9092"]
```

Build and run the price calculator as a standalone service:

```bash
docker build --pull -f Dockerfile.priceCalculator -t price-calculator-dotnet:test .
docker network create graftcode_demo
docker run -d --network graftcode_demo -p 90:90 -p 91:91 -p 9092:9092 --name price_calculator price-calculator-dotnet:test
```

Open [http://localhost:90/GV](http://localhost:90/GV) — the price calculator is now an independent service with its own Graftcode Vision. You can see `EnergyPriceCalculator.GetPrice` listed with its return type. (This gateway uses `--port 90` for the primary listener and `--httpPort 91` for the second HTTP stack; Vision is also on **90** at `/GV`.)

### Host the price calculator from the console

After the modular split (Step 5), publish only `EnergyPriceCalculator` and listen on **8090** / **8091**:

```multi
#### PowerShell (Windows)

```powershell
dotnet publish EnergyPriceCalculator/EnergyPriceCalculator.csproj -c Release -o ./publish-pc
.\gg.exe --modules ./publish-pc/EnergyPriceCalculator.dll --port 8090 --httpPort 8091
```

#### Bash (Linux) / macOS (zsh or bash)

```bash
dotnet publish EnergyPriceCalculator/EnergyPriceCalculator.csproj -c Release -o ./publish-pc
./gg --modules ./publish-pc/EnergyPriceCalculator.dll --port 8090 --httpPort 8091
```
```

## Step 8. Connect the billing service through a Graft

Now that the price calculator runs on its own gateway, install its **Graft** — the strongly-typed client that Graftcode generates automatically.

From Graftcode Vision at [http://localhost:90/GV](http://localhost:90/GV), select **NuGet** and copy the generated install command.

> The exact package name and source URL are shown in Graftcode Vision — copy them from there. The example below is a snapshot and may differ for your gateway.

```bash
dotnet add BillingService/BillingService.csproj package -s https://grft.dev/009f24d4-64b6-49af-9834-4119d581c64d__free graft.nuget.energypricecalculator --version 1.0.0
```

Update `BillingService/BillingService.cs` to use the Graft instead of the direct reference:

```csharp
using RemotePricing = graft.nuget.EnergyPriceCalculator;

namespace EnergyPlatform;

public static class BillingService
{
    static BillingService()
    {
        RemotePricing.GraftConfig.SetConfig(Environment.GetEnvironmentVariable("GRAFT_CONFIG"));
    }

    public static int CalculateBill(int kwhUsed)
    {
        var price = RemotePricing.EnergyPriceCalculator.GetPrice();
        return kwhUsed * price;
    }
}
```

This is the **only code change** in the entire tutorial. The `RemotePricing` alias distinguishes the Graft's `EnergyPriceCalculator` from the local class of the same name. The billing service now reads its configuration from the `GRAFT_CONFIG` environment variable and has no knowledge of whether the price calculator runs in-process or on a remote host. From this point on, switching between monolith and microservice is purely a configuration change.

## Step 9. Add a NuGet config so Docker can find the dependency

The Graft NuGet package lives on a custom feed. When `dotnet publish` runs inside Docker, it won't know about that feed unless you tell it. Create a `nuget.config` in the project root:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
    <add key="graft" value="https://grft.dev/009f24d4-64b6-49af-9834-4119d581c64d__free" allowInsecureConnections="true" />
  </packageSources>
</configuration>
```

> The `graft` source URL must match the one shown in Graftcode Vision for your price calculator gateway.

## Step 10. Run as a microservice

Stop the monolith container, rebuild the image with the updated code, and run the billing service pointing at the remote price calculator:

```bash
docker stop energy_platform
docker rm energy_platform
docker build --pull -t dotnet-energy-platform:test .
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft.nuget.EnergyPriceCalculator;host=ws://price_calculator:90/ws;runtime=netcore" -p 80:80 --name energy_platform dotnet-energy-platform:test
```

> Use the `name=` value from your Graft / Vision. The example above matches the generated client namespace.

Open [http://localhost:80/GV](http://localhost:80/GV) and call `BillingService.CalculateBill` with `250`. Same method, same result — but the price calculation now happens over the network in a separate container.

## Step 11. Prove the microservice call goes over the network

Stop the price calculator:

```bash
docker stop price_calculator
```

Call `CalculateBill` in Graftcode Vision — you'll see a connection error because the remote service is down.

Start it again:

```bash
docker start price_calculator
```

The method works again. The code never changed — only the deployment topology did.

## Step 12. Switch back to monolith

Want to go back to a monolith? Stop and restart with `host=inMemory` instead:

```bash
docker stop energy_platform
docker rm energy_platform
docker build --pull -t dotnet-energy-platform:test .
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft.nuget.EnergyPriceCalculator;host=inMemory;runtime=netcore;modules=/usr/app/publish" -p 80:80 --name energy_platform dotnet-energy-platform:test
```

Compare the two configurations side by side:

```text
# Monolith (in-process)
name=graft.nuget.EnergyPriceCalculator;host=inMemory;runtime=netcore;modules=/usr/app/publish

# Microservice (remote)
name=graft.nuget.EnergyPriceCalculator;host=ws://price_calculator:90/ws;runtime=netcore
```

`GRAFT_CONFIG` owns the topology — same Docker image, same business logic, one environment variable. Switch back and forth as often as you need.

## Step 13. Run with a Project Key (recommended for real-world usage)

Everything above works without any account — perfect for learning and local development. When you're ready for real-world usage, create a free account at [portal.graftcode.com](https://portal.graftcode.com), set up a project, and copy its **Project Key**.

Then pass the key when starting your gateways:

```dockerfile
CMD ["gg", "--projectKey", "YOUR_PROJECT_KEY"]
```

A Project Key gives you:

- **Stable registry URL** — consumers always find and update your Graft through a permanent address, so install commands don't change when you redeploy.
- **Portal visibility** — see all your gateways and exposed services in one place at [gateways.graftcode.com](https://gateways.graftcode.com/).
- **Access control** — decide who can download your Grafts using package manager authentication and permissions.

<collapsible title="Old Way vs New Way">

### Without Graftcode

Extracting a module from a monolith into a microservice typically requires:

- Building a new service with REST or gRPC endpoints wrapping the module
- Defining request/response DTOs for every operation
- Hosting and deploying the new service separately
- Rewriting your consuming code to use HTTP or gRPC clients
- Implementing client-side DTOs and response mapping
- Redeploying your application with the new integration code
- Repeating all of the above if you need to move it back

### With Graftcode

- Start with both classes in the same project as plain C# — a normal monolith
- Extract the price calculator into its own project — a modular monolith with separate DLLs
- When you're ready to deploy independently, host the module on its own Graftcode Gateway and install the Graft
- One import change in the consuming service — then topology is controlled by configuration forever
- Switch between monolith and microservice (and back) with one environment variable

> With Graftcode, extracting a class from a monolith is not a rewrite — it's a one-time import change followed by a configuration switch. After that, your code stays focused on business logic while the architecture adapts to your operational needs.

</collapsible>
