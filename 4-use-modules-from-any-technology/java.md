---
title: "Java"
description: "Use a module from any supported technology in your Java service with Graftcode - no REST wrapper, no rewrite, no custom interop. Install it as a typed Graft and call it like any other dependency."
---

## Goal

Use a module from any supported technology directly in a Java service with Graftcode - no REST wrapper, no rewrite, no custom interop. In this tutorial we use a Python module as the example.

### What You'll See

- Install a module from another technology as a strongly-typed Graft using Maven - just like any other dependency.
- Configure the generated client to point at the in-memory host.
- Import and call it from your Java code as if it were a native Maven library.

### Prerequisites

- [JDK 17+](https://adoptium.net/) and [Maven](https://maven.apache.org/download.cgi) installed locally
- [Python](https://www.python.org/downloads/) installed locally with `python3.dll` on `PATH` — the classic installer or embeddable distribution is preferred. The Microsoft Store / `WindowsApps` Python build may not be detected by the Hypertube launcher.

## Step 1. Create a project folder

Create a new folder and set up a Maven project:

```bash
mkdir java-python-module-demo
cd java-python-module-demo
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
    <artifactId>currency-demo</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <repositories>
        <repository>
            <id>graftcode</id>
            <url>https://grft.dev/maven2</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>graft.pypi</groupId>
            <artifactId>sdncenter-currency-converter</artifactId>
            <version>0.6.1</version>
        </dependency>
    </dependencies>
</project>
```

## Step 2. Install a module from another technology

For this example we'll use a Python currency converter from PyPI ([sdncenter-currency-converter](https://pypi.org/project/sdncenter-currency-converter/)), but the same approach works with any module from a supported repository - `npm`, `PyPI`, `Maven` or `NuGet`.

Run following command to checkout selected python module to local directory. We need it as we will run it within same process:

```bash
python -m pip install sdncenter-currency-converter --target ./
```

The dependencies declared in `pom.xml` above install a **Graft** - a strongly-typed Java client generated from the module. You import and call it like any other Maven dependency, regardless of which technology the module was originally written in.

Download the dependencies:

```bash
mvn dependency:resolve -q
```

## Step 3. Set the SDK key

Set the `HYPERTUBE_KEY` environment variable in your terminal before running the project:

**PowerShell:**

```powershell
$env:HYPERTUBE_KEY="f7GZ-De6k-Mx4p-t7FN-q5DC"
```

**Bash (macOS / Linux):**

```bash
export HYPERTUBE_KEY="f7GZ-De6k-Mx4p-t7FN-q5DC"
```

**Windows CMD:**

```cmd
set HYPERTUBE_KEY=f7GZ-De6k-Mx4p-t7FN-q5DC
```

The first successful activation creates a `hypertube.lic` file. Later runs (and other local projects) can reuse that license. Activating the same key again in a clean environment may return `ERROR:Key already used`. Prefer a local run with an existing `hypertube.lic` over reactivating the sample key inside a fresh Docker container.

A plain `maven:` Docker image is not enough for `inMemory` - the container also needs `python3` plus `libxml2` / `libxmlsec1` (otherwise Hypertube fails loading native libraries).

## Step 4. Call the cross-language module and run it

Create `src/main/java/energy/Main.java`:

```java
package energy;

import graft.pypi.sdncenter_currency_converter.GraftConfig;
import graft.pypi.currency_converter.converter.SimpleCurrencyConverter;

public class Main {
    public static void main(String[] args) throws Exception {
        GraftConfig.host = "inMemory";

        double result = SimpleCurrencyConverter.convert(100, "USD", "EUR");
        System.out.println("Converted amount: " + result);
        System.exit(0);
    }
}
```

Run it:

```bash
mvn compile exec:java "-Dexec.mainClass=energy.Main"
```

`System.exit(0)` ends the process after the call - otherwise the Graft client keeps the runtime alive and the command does not return to the terminal.

You should see the converted amount printed in your terminal. `SimpleCurrencyConverter.convert(...)` comes from a Python package, but your code reads like a regular method call - no HTTP request, no response parsing, no serialization. `GraftConfig.host = "inMemory"` tells Graftcode to load and execute the Python module inside the same process.

## Step 5. Run with a Project Key (recommended for real-world usage)

Everything above works without any account - perfect for learning and local development. When you're ready for real-world usage, create a free account at [portal.graftcode.com](https://portal.graftcode.com), set up a project, and copy its **Project Key**.

With a Project Key, point `GraftConfig.host` at your project's stable registry URL instead of a raw WebSocket address. A Project Key gives you:

- **Stable registry URL** - the address for your Grafts stays permanent, so install commands don't change when you redeploy.
- **Portal visibility** - see all your gateways and services in one place at [gateways.graftcode.com](https://gateways.graftcode.com/).
- **Access control** - decide who can download your Grafts using package manager authentication and permissions.

<collapsible title="Old Way vs New Way">

### Without Graftcode

Using a module from another language in Java typically requires:

- Building a separate service around the module with REST or gRPC endpoints
- Defining request and response DTOs for every operation
- Hosting and deploying that service independently
- Writing HTTP or gRPC client code in your Java project
- Maintaining the integration layer as the module evolves
- Or rewriting the module entirely in Java

### With Graftcode

- Install any public module from PyPI, NuGet, or npm as a strongly-typed Graft with one Maven dependency
- Import and call it like a regular Java class - no wrappers, no clients
- The module runs in-process or on a remote host, controlled by a single configuration line

> Technology choice stops being an integration constraint. You can keep writing Java and use the best libraries from any ecosystem - Python, .NET, JavaScript - as if they were native Maven dependencies.

</collapsible>

## After this tutorial

Local tutorials run without accounts or call credentials. Two rules matter when you publish a real service:

**Invocation authentication.** A Project Key identifies the gateway and the registry. It does not authorize a call. Pass a token as a method argument, or as a header through the generated helpers (`GraftConfig` / `setHeaders`), before the first call, and validate it inside the Receiver method before any business effect. See [Authenticate graft calls](https://docs.graftcode.com/how-to-guides/authenticate-graft-calls) and [Authentication and authorization operations](https://docs.graftcode.com/operations/authentication-and-authorization-operations).

**Plain DTOs.** Keep the public callable surface to primitives, strings, and plain DTOs whose fields are those types. Framework types, streams, and many generic collections can be public in source and still break package generation (HTTP 422). See [Public surface vs implementation](https://docs.graftcode.com/core-concepts/public-surface-vs-implementation) and [Callable surface](https://docs.graftcode.com/core-concepts/callable-surface).
