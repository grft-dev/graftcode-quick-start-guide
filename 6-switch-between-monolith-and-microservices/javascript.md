---
title: "JavaScript"
description: "Build two JavaScript modules in one project as a monolith, then extract one into a separate microservice with Graftcode — and switch freely between the two topologies with a single configuration change."
---

## Goal

Start with two JavaScript modules in a single project running as a monolith, then extract one into a separate microservice using Graftcode. After that one-time setup, switch freely between monolith and microservice by changing a single configuration value — zero code changes.

### What You'll See

- Create two JavaScript modules in the same project — a price calculator and a billing service that calls it directly.
- Host both in a single container as a monolith.
- Extract the price calculator into its own container as a standalone microservice.
- Update the billing service to use a Graft — the only code change in the entire tutorial.
- Switch between monolith and microservice by changing one environment variable — no code changes from that point on.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [Node.js](https://nodejs.org/) installed locally (for `npm` commands)

## Step 1. Create a project folder

Create a new project folder and initialize a Node.js project:

```bash
mkdir js-energy-platform
cd js-energy-platform
npm init -y
```

## Step 2. Write the price calculator module

Create `src/priceCalculator.js`:

```javascript
class EnergyPriceCalculator {
  static getPrice() {
    return Math.floor(Math.random() * 5) + 100;
  }
}

module.exports = { EnergyPriceCalculator };
```

## Step 3. Write the billing service

Create `index.js` (CommonJS — Graftcode Gateway loads your entry module with Node's CJS interop):

```javascript
const { EnergyPriceCalculator } = require("./src/priceCalculator");

class BillingService {
  static calculateBill(kwhUsed) {
    const price = EnergyPriceCalculator.getPrice();
    return kwhUsed * price;
  }
}

module.exports = { BillingService };
```

A regular `require` — the billing service imports the price calculator directly as a local module. No Graftcode involved yet.

## Step 4. Host as a monolith

Create a `Dockerfile` in the project root:

```dockerfile
FROM node:24

WORKDIR /usr/app

COPY . /usr/app/

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 80

CMD ["gg", "./package.json"]
```

Build and run:

```bash
docker build --no-cache --pull -t js-energy-platform:test .
docker run -d -p 80:80 --name energy_platform js-energy-platform:test
```

`gg` (Graftcode Gateway) discovers both modules automatically and exposes all their public methods. The **`--port` listener (default `80`) carries WebSocket traffic** (for example `ws://localhost:80/ws`) **and serves HTTP** for Graftcode Vision on the **same TCP port** (for example `http://localhost:80/GV`). Gateway also starts a **second HTTP listener on `--httpPort`** (default `81`); you can map that in Docker too, but one host port is enough for this tutorial.

Open [http://localhost:80/GV](http://localhost:80/GV) and try calling `BillingService.calculateBill` with a value like `250`. You'll see both `BillingService` and `EnergyPriceCalculator` listed with all their methods.

At this point, everything runs inside **one container** — both modules share a single process. This is your monolith.

### Host the monolith from the console

Install Gateway and host the root `package.json` on **port 8080**. Vision: [http://localhost:8080/GV](http://localhost:8080/GV).

```multi
#### PowerShell (Windows)

```powershell
iwr https://grft.dev/get | iex
.\gg.exe ./package.json --runtime nodejs --port 8080
```

#### Bash (Linux)

```bash
curl -fsSL https://grft.dev/get | sh
./gg ./package.json --runtime nodejs --port 8080
```

#### macOS (zsh or bash)

```bash
curl -fsSL https://grft.dev/get | sh
./gg ./package.json --runtime nodejs --port 8080
```
```

## Step 5. Extract the price calculator as a separate microservice

Now let's say the price calculator needs to scale independently, or another team wants to own it. We'll extract it into its own container.

Create `src/priceCalculator.package.json` — a dedicated package.json for the standalone price calculator service:

```json
{
  "name": "price-calculator",
  "version": "1.0.0",
  "main": "priceCalculator.js",
  "license": "ISC"
}
```

Create `Dockerfile.priceCalculator` in the project root:

```dockerfile
FROM node:24

WORKDIR /usr/app

COPY ./src/priceCalculator.js /usr/app/
COPY ./src/priceCalculator.package.json /usr/app/package.json

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 90
EXPOSE 91

CMD ["gg", "./package.json", "--httpPort", "91", "--port", "90", "--TCPServer", "--tcpPort=9092"]
```

Build and run the price calculator as a standalone service:

```bash
docker build --no-cache --pull -f Dockerfile.priceCalculator -t price-calculator:test .
docker network create graftcode_demo
docker run -d --network graftcode_demo -p 90:90 -p 91:91 -p 9092:9092 --name price_calculator price-calculator:test
```

Open [http://localhost:90/GV](http://localhost:90/GV) — the price calculator is now an independent service with its own Graftcode Vision. You can see `EnergyPriceCalculator.getPrice` listed with its return type. (This gateway uses `--port 90` for the primary listener and `--httpPort 91` for the second HTTP stack; Vision is also on **90** at `/GV`.)

### Host the price calculator from the console

From a folder that contains `priceCalculator.js` and the dedicated `package.json` (see Step 5), run Gateway on **8090** / **8091**:

```multi
#### PowerShell (Windows)

```powershell
Copy-Item ./src/priceCalculator.package.json ./src/package.json -Force
Push-Location ./src
..\gg.exe ./package.json --runtime nodejs --port 8090 --httpPort 8091
Pop-Location
```

#### Bash (Linux) / macOS (zsh or bash)

```bash
cp ./src/priceCalculator.package.json ./src/package.json
(cd ./src && ../gg ./package.json --runtime nodejs --port 8090 --httpPort 8091)
```
```

## Step 6. Connect the billing service through a Graft

Now that the price calculator runs on its own gateway, install its **Graft** — the strongly-typed client that Graftcode generates automatically.

From Graftcode Vision at [http://localhost:90/GV](http://localhost:90/GV), select **npm** and copy the generated install command. Note that the `--registry` address shown in your Graftcode Vision interface may be different than the example provided below.

```bash
npm install --registry https://grft.dev/54ee6507-ca20-48c0-8c31-7248fac7faf6__free @graft/npm-price-calculator@1.0.0
```

> The exact package name and registry URL are shown in Graftcode Vision — copy them from there.

Update `index.js` to use the Graft instead of the direct import (keep CommonJS `require`):

```javascript
const { GraftConfig, EnergyPriceCalculator } = require("@graft/npm-price-calculator");

GraftConfig.setConfig(process.env.GRAFT_CONFIG);

class BillingService {
  static async calculateBill(kwhUsed) {
    const price = await EnergyPriceCalculator.getPrice();
    return kwhUsed * price;
  }
}

module.exports = { BillingService };
```

This is the only code change in the entire tutorial. The billing service now reads its configuration from the `GRAFT_CONFIG` environment variable and has no knowledge of whether the price calculator runs in-process or on a remote host. From this point on, switching between monolith and microservice is purely a configuration change.

## Step 7. Run as a microservice

Stop the monolith container, rebuild the image with the updated code, and run the billing service pointing at the remote price calculator:

```bash
docker stop energy_platform
docker rm energy_platform
docker build --no-cache --pull -t js-energy-platform:test .
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=@graft/npm-price-calculator;modules=price-calculator;runtime=nodejs;host=ws://price_calculator:90/ws" -p 80:80 --name energy_platform js-energy-platform:test
```

> Use the `name=` value from your Graft (Vision or the package's generated config). In remote mode, `modules=price-calculator` identifies the hosted service. In `inMemory` mode, `modules=` must point to the local JavaScript file in the billing container.

Open [http://localhost:80/GV](http://localhost:80/GV) and call `BillingService.calculateBill` with `250`. Same method, same result — but the price calculation now happens over the network in a separate container.

## Step 8. Switch back to monolith

Want to go back to a monolith? Stop and restart with `host=inMemory` and `modules=` pointing to the local price calculator file:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d -e GRAFT_CONFIG="name=@graft/npm-price-calculator;modules=/usr/app/src/priceCalculator.js;runtime=nodejs;host=inMemory" -p 80:80 --name energy_platform js-energy-platform:test
```

Compare the two configurations side by side:

```text
# Monolith (in-process)
name=@graft/npm-price-calculator;modules=/usr/app/src/priceCalculator.js;runtime=nodejs;host=inMemory

# Microservice (remote)
name=@graft/npm-price-calculator;modules=price-calculator;runtime=nodejs;host=ws://price_calculator:90/ws
```

`GRAFT_CONFIG` owns the topology — same Docker image, same business logic, one environment variable. Switch back and forth as often as you need.

## Step 9. Prove the microservice call goes over the network

Switch back to microservice mode to verify the call is truly remote:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=@graft/npm-price-calculator;modules=price-calculator;runtime=nodejs;host=ws://price_calculator:90/ws" -p 80:80 --name energy_platform js-energy-platform:test
```

Stop the price calculator:

```bash
docker stop price_calculator
```

Call `calculateBill` in Graftcode Vision — you'll see a connection error because the remote service is down.

Start it again:

```bash
docker start price_calculator
```

The method works again. The code never changed — only the deployment topology did.

## Step 10. Run with a Project Key (recommended for real-world usage)

Everything above works without any account — perfect for learning and local development. When you're ready for real-world usage, create a free account at [portal.graftcode.com](https://portal.graftcode.com), set up a project, and copy its **Project Key**.

Then pass the key when starting your gateways:

```dockerfile
CMD ["gg", "./package.json", "--projectKey", "YOUR_PROJECT_KEY"]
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

- Start with both modules in the same project as plain JavaScript — a normal monolith
- When you're ready to extract, host the module on its own Graftcode Gateway and install the Graft
- One import change in the consuming service — then topology is controlled by configuration forever
- Switch between monolith and microservice (and back) with one environment variable

> With Graftcode, extracting a module from a monolith is not a rewrite — it's a one-time import change followed by a configuration switch. After that, your code stays focused on business logic while the architecture adapts to your operational needs.

</collapsible>
