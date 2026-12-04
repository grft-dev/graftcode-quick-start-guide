---
title: "Python"
description: "Build two Python modules in one project as a monolith, then extract one into a separate microservice with Graftcode — and switch freely between the two topologies with a single configuration change."
---

## Goal

Start with two Python modules in a single project running as a monolith, then extract one into a separate microservice using Graftcode. After that one-time setup, switch freely between monolith and microservice by changing a single configuration value — zero code changes.

### What You'll See

- Create two Python modules in the same project — a price calculator and a billing service that calls it directly.
- Host both in a single container as a monolith.
- Extract the price calculator into its own container as a standalone microservice.
- Connect the billing service to it through a Graft.
- Switch between monolith and microservice by changing one environment variable — no code changes from that point on.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [Python](https://www.python.org/downloads/) installed locally (for `pip` commands)

## Step 1. Create a project folder

Create a new project folder and initialize a Python project:

```bash
mkdir py-energy-platform
cd py-energy-platform
```

Create a `pyproject.toml`:

```toml
[project]
name = "energy-platform"
version = "1.0.0"
requires-python = ">=3.8"
description = "Energy platform - switches between monolith and microservice deployments"
```

## Step 2. Write the price calculator module

Create `src/price_calculator.py`:

```python
import random


class EnergyPriceCalculator:
    @staticmethod
    def get_price() -> int:
        return random.randint(100, 104)
```

## Step 3. Write the billing service

Create `src/billing_service.py`:

```python
from price_calculator import EnergyPriceCalculator


class BillingService:
    @staticmethod
    def calculate_bill(kwh_used: int) -> int:
        price = EnergyPriceCalculator.get_price()
        return kwh_used * price
```

A regular import — the billing service imports the price calculator directly as a local module. No Graftcode involved yet.

## Step 4. Host as a monolith

Create a `Dockerfile` in the project root:

```dockerfile
FROM python:3.13-bookworm

WORKDIR /usr/app

COPY . /usr/app/

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 80

CMD ["gg", "--modules", "./src/"]
```

Build and run:

```bash
docker build --no-cache --pull -t py-energy-platform:test .
docker run -d -p 80:80 --name energy_platform py-energy-platform:test
```

`gg` (Graftcode Gateway) scans the `./src/` directory, discovers both modules, and exposes all their public methods. The **`--port` listener (default `80`) carries WebSocket traffic** (for example `ws://localhost:80/ws`) **and serves HTTP** for Graftcode Vision on the **same TCP port** (for example `http://localhost:80/GV`). Gateway also starts a **second HTTP listener on `--httpPort`** (default `81`); you can map that in Docker too, but one host port is enough for this tutorial.

Open [http://localhost:80/GV](http://localhost:80/GV) and try calling `BillingService.calculate_bill` with a value like `250`. You'll see both `BillingService` and `EnergyPriceCalculator` listed with all their methods.

At this point, everything runs inside **one container** — both modules share a single process. This is your monolith.

## Step 5. Extract the price calculator as a separate microservice

Now let's say the price calculator needs to scale independently, or another team wants to own it. We'll extract it into its own container.

Create `Dockerfile.priceCalculator` in the project root:

```dockerfile
FROM python:3.13-bookworm

WORKDIR /usr/app

COPY . /usr/app/

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 90
EXPOSE 91

CMD ["gg", "--modules", "/usr/app/src", "--httpPort", "91", "--port", "90", "--TCPServer", "--tcpPort=9092"]
```

Build and run the price calculator as a standalone service:

```bash
docker build --no-cache --pull -f Dockerfile.priceCalculator -t price-calculator-py:test .
docker network create graftcode_demo
docker run -d --network graftcode_demo -p 90:90 -p 91:91 -p 9092:9092 --name price_calculator price-calculator-py:test
```

Open [http://localhost:90/GV](http://localhost:90/GV) — the price calculator is now an independent service with its own Graftcode Vision. You can see `EnergyPriceCalculator.get_price` listed with its return type. (This gateway uses `--port 90` for the primary listener and `--httpPort 91` for the second HTTP stack; Vision is also on **90** at `/GV`.)

## Step 6. Connect the billing service through a Graft

Now that the price calculator runs on its own gateway, install its **Graft** — the strongly-typed client that Graftcode generates automatically.

From Graftcode Vision at [http://localhost:90/GV](http://localhost:90/GV), select **PyPI** and copy the generated install command. Add `--target=./lib` to that command before running it from the project root. The package name follows your hosted module coordinates (for this sample, typically `graft-pypi-energy-platform` from `pyproject.toml` `name = "energy-platform"`). The `--extra-index-url` shown in Vision may differ from the example below.

```bash
pip install --target=./lib --extra-index-url https://grft.dev/simple/<uuid>__free graft-pypi-energy-platform==1.0.0
```

> The exact package name and registry URL are shown in Graftcode Vision — copy them from there. The `--target=./lib` flag installs packages into a local `lib/` directory so they get copied into the container alongside your project — similar to how `npm install` stores packages in `node_modules/`.

Update `src/billing_service.py` to use the Graft instead of the direct import. Import paths follow the generated package layout; `get_price()` is synchronous:

```python
import os
from graft_pypi_energy_platform.price_calculator.price_calculator import EnergyPriceCalculator
from graft_pypi_energy_platform.graft_config import GraftConfig

GraftConfig.set_config(os.environ.get("GRAFT_CONFIG"))


class BillingService:
    @staticmethod
    def calculate_bill(kwh_used: int) -> int:
        price = EnergyPriceCalculator.get_price()
        return kwh_used * price
```

This is the only code change in the entire tutorial. The billing service now reads its configuration from the `GRAFT_CONFIG` environment variable and has no knowledge of whether the price calculator runs in-process or on a remote host. From this point on, switching between monolith and microservice is purely a configuration change.

## Step 7. Run as a microservice

Stop the monolith container, rebuild the image with the updated code, and run the billing service pointing at the remote price calculator.

> In `GRAFT_CONFIG`, `name=` is the Graft's internal name (for this sample: `graft_pypi_energy_platform`) — not the hyphenated PyPI package id. Copy it from Vision or the generated `GraftConfig` in the package.

```bash
docker stop energy_platform
docker rm energy_platform
docker build --no-cache --pull -t py-energy-platform:test .
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft_pypi_energy_platform;host=ws://price_calculator:90/ws;runtime=python;modules=/usr/app/src" -e PYTHONPATH=/usr/app/lib -p 80:80 --name energy_platform py-energy-platform:test
```

```powershell
docker stop energy_platform
docker rm energy_platform
docker build --no-cache --pull -t py-energy-platform:test .
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft_pypi_energy_platform;host=ws://price_calculator:90/ws;runtime=python;modules=/usr/app/src" -e PYTHONPATH=/usr/app/lib -p 80:80 --name energy_platform py-energy-platform:test
```

Open [http://localhost:80/GV](http://localhost:80/GV) and call `BillingService.calculate_bill` with `250`. Same method, same result — but the price calculation now happens over the network in a separate container.

## Step 8. Switch back to monolith

Want to go back to a monolith? Stop and restart with `host=inMemory` instead:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d -e GRAFT_CONFIG="name=graft_pypi_energy_platform;host=inMemory;runtime=python;modules=/usr/app/src" -e PYTHONPATH=/usr/app/lib -p 80:80 --name energy_platform py-energy-platform:test
```

```powershell
docker stop energy_platform
docker rm energy_platform
docker run -d -e GRAFT_CONFIG="name=graft_pypi_energy_platform;host=inMemory;runtime=python;modules=/usr/app/src" -e PYTHONPATH=/usr/app/lib -p 80:80 --name energy_platform py-energy-platform:test
```

Compare the two configurations side by side:

```text
# Monolith (in-process)
name=graft_pypi_energy_platform;host=inMemory;runtime=python;modules=/usr/app/src

# Microservice (remote)
name=graft_pypi_energy_platform;host=ws://price_calculator:90/ws;runtime=python;modules=/usr/app/src
```

`GRAFT_CONFIG` owns the topology — same Docker image, same business logic, one environment variable. Switch back and forth as often as you need.

## Step 9. Prove the microservice call goes over the network

Switch back to microservice mode to verify the call is truly remote:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft_pypi_energy_platform;host=ws://price_calculator:90/ws;runtime=python;modules=/usr/app/src" -e PYTHONPATH=/usr/app/lib -p 80:80 --name energy_platform py-energy-platform:test
```

```powershell
docker stop energy_platform
docker rm energy_platform
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft_pypi_energy_platform;host=ws://price_calculator:90/ws;runtime=python;modules=/usr/app/src" -e PYTHONPATH=/usr/app/lib -p 80:80 --name energy_platform py-energy-platform:test
```

Stop the price calculator:

```bash
docker stop price_calculator
```

Call `calculate_bill` in Graftcode Vision — you'll see a connection error because the remote service is down.

Start it again:

```bash
docker start price_calculator
```

The method works again. The code never changed — only the deployment topology did.

## Step 10. Run with a Project Key (recommended for real-world usage)

Everything above works without any account — perfect for learning and local development. When you're ready for real-world usage, create a free account at [portal.graftcode.com](https://portal.graftcode.com), set up a project, and copy its **Project Key**.

Then pass the key when starting your gateways:

```dockerfile
CMD ["gg", "--modules", "./src/", "--projectKey", "YOUR_PROJECT_KEY"]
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

- Start with both modules in the same project as plain Python — a normal monolith
- When you're ready to extract, host the module on its own Graftcode Gateway and install the Graft
- One import change in the consuming service — then topology is controlled by configuration forever
- Switch between monolith and microservice (and back) with one environment variable

> With Graftcode, extracting a module from a monolith is not a rewrite — it's a one-time import change followed by a configuration switch. After that, your code stays focused on business logic while the architecture adapts to your operational needs.

</collapsible>

## After this tutorial

Local tutorials run without accounts or call credentials. Two rules matter when you publish a real service:

**Invocation authentication.** A Project Key identifies the gateway and the registry. It does not authorize a call. Pass a token as a method argument, or as a header through the generated helpers (`GraftConfig` / `setHeaders`), before the first call, and validate it inside the Receiver method before any business effect. See [Authenticate graft calls](https://docs.graftcode.com/how-to-guides/authenticate-graft-calls) and [Authentication and authorization operations](https://docs.graftcode.com/operations/authentication-and-authorization-operations).

**Plain DTOs.** Keep the public callable surface to primitives, strings, and plain DTOs whose fields are those types. Framework types, streams, and many generic collections can be public in source and still break package generation (HTTP 422). See [Public surface vs implementation](https://docs.graftcode.com/core-concepts/public-surface-vs-implementation) and [Callable surface](https://docs.graftcode.com/core-concepts/callable-surface).
