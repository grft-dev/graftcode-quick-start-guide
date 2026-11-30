---
title: "Groovy"
description: "Turn a Groovy class into a remotely callable backend service with Graftcode Gateway - no Spring, no REST routes, no OpenAPI specs. Any public method becomes instantly available to call from any language."
---

## Goal

Turn a Groovy class into a remotely callable backend service using Graftcode Gateway - no Spring, no REST routes, no OpenAPI specs needed.

### What You'll See

- Create a small Groovy class with public methods.
- Host it through Graftcode Gateway with Docker, or from a local terminal.
- Explore the exposed methods in Graftcode Vision - your service is now accessible from any app as a strongly-typed client.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running — only for the Docker path below
- [JDK 21](https://adoptium.net/) and [Maven](https://maven.apache.org/download.cgi) — required to build the JAR and host from the console. Set `JAVA_HOME` before starting Gateway locally.

## Step 1. Create a project folder

Create a new folder and set up a Maven project:

```bash
mkdir groovy-energy-service
cd groovy-energy-service
```

Create a `pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>energy-service</artifactId>
    <version>1.0.0</version>

    <properties>
        <groovy.version>4.0.24</groovy.version>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.apache.groovy</groupId>
            <artifactId>groovy</artifactId>
            <version>${groovy.version}</version>
        </dependency>
    </dependencies>

    <build>
        <sourceDirectory>src/main/groovy</sourceDirectory>
        <plugins>
            <plugin>
                <groupId>org.codehaus.gmavenplus</groupId>
                <artifactId>gmavenplus-plugin</artifactId>
                <version>3.0.2</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

## Step 2. Write a Groovy class with public methods

Create the directory structure and a file `src/main/groovy/energy/EnergyPriceCalculator.groovy`:

```groovy
package energy

class EnergyPriceCalculator {
    static int getPrice() {
        return new Random().nextInt(5) + 100
    }
}
```

This is a plain Groovy class - no annotations, no frameworks, no special interfaces. Groovy methods are public by default, so methods you define here become available for remote consumption once hosted through Graftcode Gateway. Vision may also list inherited Groovy runtime methods such as `getMetaClass` and `setMetaClass`; do not call those from clients — use `--types` and `--methods` on Gateway so only your business API is exposed (see [Filter the callable surface](https://academy.graftcode.com/documentation/how-to-guides/filter-the-callable-surface)).

## Step 3. Host it with Graftcode Gateway

Create a `Dockerfile` in the project root:

```dockerfile
FROM maven:3.9-eclipse-temurin-21

WORKDIR /usr/app

COPY . /usr/app/

RUN mvn package -q

RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb

EXPOSE 80

CMD ["gg", "--modules", "/usr/app/target/energy-service-1.0.0.jar", "--types", "energy.EnergyPriceCalculator", "--methods", "getPrice"]
 
```

The key line is the last one - `gg` (Graftcode Gateway) reads your compiled JAR, discovers all public methods in your Groovy classes, and exposes them automatically. The **`--port` listener (default `80`) carries WebSocket traffic** (for example `ws://localhost:80/ws`) **and serves HTTP** for Graftcode Vision, MCP, and `/status` on the **same TCP port** (for example `http://localhost:80/GV`). Gateway also starts a **second HTTP listener on `--httpPort`** (default `81`); you can map that in Docker too, but one host port is enough for this tutorial.

<collapsible title="🐳 Understanding the Dockerfile - click to see what each line does">

- **FROM maven:3.9-eclipse-temurin-21** - Uses the official Maven image with JDK 21 as the base, which includes everything needed to build and run Groovy applications via Maven.
- **COPY . /usr/app/** - Copies your project files (including `pom.xml` and source files) into the container.
- **RUN mvn package -q** - Compiles the Groovy source and packages it into a JAR in `target/`.
- **RUN curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb** - `curl` downloads the installer, `dpkg -i gg.deb` installs Graftcode Gateway, and `rm gg.deb` removes the package.
- **EXPOSE 80** - The default `--port`: WebSocket for Graft calls **and** HTTP for Vision (`/GV`), MCP (`/mcp`), and `GET /status` on the same listener.
- **CMD ["gg", "--modules", "/usr/app/target/energy-service-1.0.0.jar"]** - Runs Graftcode Gateway. `--modules` points Gateway at the compiled JAR to analyze; it discovers public methods and makes them callable. `--modules` is optional when the same directory as `gg` contains only one target JAR.

</collapsible>

Build and run the container:

```bash
docker build --no-cache --pull -t myenergyservice-groovy:test .
docker run -d -p 80:80 --name graftcode_demo_groovy myenergyservice-groovy:test
```

Your Groovy service is now running and exposed through Graftcode Gateway.

### Host it from the console

Build the JAR, install Gateway, and pass the same `--types` / `--methods` filters as Docker. Listen on **port 8080**. Vision: [http://localhost:8080/GV](http://localhost:8080/GV).

```multi
#### PowerShell (Windows)

```powershell
mvn package -q
iwr https://grft.dev/get | iex
.\gg.exe --modules ./target/energy-service-1.0.0.jar --types energy.EnergyPriceCalculator --methods getPrice --port 8080
```

#### Bash (Linux)

```bash
mvn package -q
curl -fsSL https://grft.dev/get | sh
./gg --modules ./target/energy-service-1.0.0.jar --types energy.EnergyPriceCalculator --methods getPrice --port 8080
```

#### macOS (zsh or bash)

```bash
mvn package -q
curl -fsSL https://grft.dev/get | sh
./gg --modules ./target/energy-service-1.0.0.jar --types energy.EnergyPriceCalculator --methods getPrice --port 8080
```
```

## Step 4. Explore the service in Graftcode Vision

Open [http://localhost:80/GV](http://localhost:80/GV) for Docker, or [http://localhost:8080/GV](http://localhost:8080/GV) for the console sample.

You will see all public methods from your Groovy class - their names, parameter types, and return types. Graftcode Vision also provides:

- A **"Try it out"** button to call methods live, directly from the browser.
- A **package manager command** (npm, NuGet, PyPI, Maven, etc.) to install this service as a strongly-typed client in any other application.

## Step 5. Run with a Project Key (recommended for real-world usage)

Everything above works without any account - perfect for learning and local development. When you're ready for real-world usage, create a free account at [portal.graftcode.com](https://portal.graftcode.com), set up a project, and copy its **Project Key**.

Then pass the key when starting your gateway.

Docker:

```dockerfile
CMD ["gg", "--modules", "/usr/app/target/energy-service-1.0.0.jar", "--types", "energy.EnergyPriceCalculator", "--methods", "getPrice", "--projectKey", "YOUR_PROJECT_KEY"]
```

Console:

```multi
#### PowerShell (Windows)

```powershell
.\gg.exe --modules ./target/energy-service-1.0.0.jar --types energy.EnergyPriceCalculator --methods getPrice --port 8080 --projectKey "YOUR_PROJECT_KEY"
```

#### Bash (Linux) / macOS (zsh or bash)

```bash
./gg --modules ./target/energy-service-1.0.0.jar --types energy.EnergyPriceCalculator --methods getPrice --port 8080 --projectKey "YOUR_PROJECT_KEY"
```
```

A Project Key gives you:

- **Stable registry URL** - consumers always find and update your Graft through a permanent address, so install commands don't change when you redeploy.
- **Portal visibility** - see all your gateways and exposed services in one place at [gateways.graftcode.com](https://gateways.graftcode.com/).
- **Access control** - decide who can download your Grafts using package manager authentication and permissions.
- **MCP endpoint** - Graftcode Gateway automatically exposes an [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) endpoint alongside your service, making your methods callable by AI agents and LLM-based tools out of the box.

## Step 6. Call it from another app

Your service is now accessible from any application. From Graftcode Vision, select your target package type - for example `npm` - and copy the generated install command. That installs a **Graft**: a strongly-typed client that lets any app call your service methods directly.

The generated npm package name is derived from Maven coordinates (for this sample it looks like `@graft/maven-groupid_com-example_artifactid_energy-service@1.0.0`). Always copy the exact command from Vision or Gateway logs.

If Gateway logs "Uploading UGM successful" but `npm install` or Maven restore returns **404**, the package may not be available yet. Recheck the registry URL from Vision/logs, retry the install, or call methods through the MCP endpoint at `http://localhost:80/mcp` while troubleshooting.

```groovy
import com.graft.maven.energypricecalculator.EnergyPriceCalculator

def price = EnergyPriceCalculator.getPrice()
println price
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

- Write your business logic as plain public methods - no Spring, no routes, no specs
- Run it on Graftcode Gateway with one Dockerfile
- Consumers install a typed Graft via their package manager and call methods directly
- When you add or change a method, consumers update with one command - like any other dependency

> Your Groovy class is now a fully accessible backend service - with one Dockerfile and two commands. Any public method you add is instantly discoverable and callable from any language and any platform. No endpoint design, no client SDK maintenance, no integration code.

![Old Way vs Graftcode](../assets/BackendOldWayNewWay.png)

</collapsible>
