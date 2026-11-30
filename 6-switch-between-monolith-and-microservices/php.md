---
title: "PHP"
description: "Build two PHP classes in one project as a monolith, then extract one into a separate microservice with Graftcode — and switch freely between the two topologies with a single configuration change."
---

## Goal

Start with two PHP classes in a single project running as a monolith, then extract one into a separate microservice using Graftcode. After that one-time setup, switch freely between monolith and microservice by changing a single configuration value — zero code changes.

### What You'll See

- Create two PHP classes in the same project — a price calculator and a billing service that calls it directly.
- Host both in a single container as a monolith.
- Extract the price calculator into its own container as a standalone microservice.
- Connect the billing service to it through a Graft.
- Switch between monolith and microservice by changing one environment variable — no code changes from that point on.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [PHP 7.4 or 8.0+](https://www.php.net/downloads) and [Composer](https://getcomposer.org/) installed locally (for `composer` commands)

## Step 1. Create a project folder

Create a new project folder and set up Composer:

```bash
mkdir php-energy-platform
cd php-energy-platform
```

Create `composer.json`:

```json
{
    "name": "example/energy-platform",
    "description": "Energy platform - switches between monolith and microservice deployments",
    "type": "library",
    "license": "ISC",
    "version": "1.0.0",
    "require": {
        "php": "^7.4 || ^8.0"
    },
    "autoload": {
        "psr-4": {
            "Energy\\": "src/"
        }
    }
}
```

## Step 2. Write the price calculator class

Create `src/EnergyPriceCalculator.php`:

```php
<?php

declare(strict_types=1);

namespace Energy;

class EnergyPriceCalculator
{
    public static function getPrice(): int
    {
        return random_int(100, 104);
    }
}
```

## Step 3. Write the billing service

Create `src/BillingService.php`:

```php
<?php

declare(strict_types=1);

namespace Energy;

class BillingService
{
    public static function calculateBill(int $kwhUsed): int
    {
        $price = EnergyPriceCalculator::getPrice();

        return $kwhUsed * $price;
    }
}
```

A regular class reference — the billing service calls the price calculator directly in the same namespace. No Graftcode involved yet.

## Step 4. Host as a monolith

Create a `Dockerfile` in the project root.

Gateway loads the Thread Safe PHP embed library (`libphp.so`, `php*ts.dll`, or `libphp.dylib`) from the system library search path. The `php:8.5-zts-bookworm` image provides that library. By default, Gateway uses the first matching runtime library from that search path. To force a specific runtime library file, set `HYPERTUBE_PHP_RUNTIME_PATH` to the full path of `libphp.so`, `php*ts.dll`, or `libphp.dylib`.

```dockerfile
FROM php:8.5-zts-bookworm

WORKDIR /usr/app

COPY . /usr/app/

RUN apt-get update && apt-get install -y git unzip libzip-dev libffi-dev \
 && docker-php-ext-install zip ffi \
 && curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer \
 && composer install --no-dev --optimize-autoloader \
 && curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

EXPOSE 80

CMD ["gg", "/usr/app/src"]
```

Build and run:

```bash
docker build --no-cache --pull -t php-energy-platform:test .
docker run -d -p 80:80 --name energy_platform php-energy-platform:test
```

`gg` (Graftcode Gateway) scans the `/usr/app/src` directory, discovers both classes, and exposes all their public methods. The **`--port` listener (default `80`) carries WebSocket traffic** (for example `ws://localhost:80/ws`) **and serves HTTP** for Graftcode Vision on the **same TCP port** (for example `http://localhost:80/GV`). Gateway also starts a **second HTTP listener on `--httpPort`** (default `81`); you can map that in Docker too, but one host port is enough for this tutorial.

Open [http://localhost:80/GV](http://localhost:80/GV) and try calling `BillingService.calculateBill` with a value like `250`. You'll see both `BillingService` and `EnergyPriceCalculator` listed with all their methods.

At this point, everything runs inside **one container** — both classes share a single PHP process. This is your monolith.

## Step 5. Extract the price calculator as a separate microservice

Now let's say the price calculator needs to scale independently, or another team wants to own it. We'll extract it into its own container.

Create `price-calculator/composer.json`. Gateway analyzes the directory passed to `gg` and requires a parseable `composer.json` there. `Energy\` maps to `""` because the class file is copied next to this manifest, not under `src/`.

```json
{
    "name": "example/price-calculator",
    "description": "Energy price calculator",
    "type": "library",
    "license": "ISC",
    "version": "1.0.0",
    "require": {
        "php": "^7.4 || ^8.0"
    },
    "autoload": {
        "psr-4": {
            "Energy\\": ""
        }
    }
}
```

Create `Dockerfile.priceCalculator` in the project root.

Gateway loads the Thread Safe PHP embed library (`libphp.so`, `php*ts.dll`, or `libphp.dylib`) from the system library search path. The `php:8.5-zts-bookworm` image provides that library. By default, Gateway uses the first matching runtime library from that search path. To force a specific runtime library file, set `HYPERTUBE_PHP_RUNTIME_PATH` to the full path of `libphp.so`, `php*ts.dll`, or `libphp.dylib`.

```dockerfile
FROM php:8.5-zts-bookworm

WORKDIR /usr/app

COPY src/EnergyPriceCalculator.php /usr/app/price-calculator/
COPY price-calculator/composer.json /usr/app/price-calculator/composer.json

RUN apt-get update && apt-get install -y git unzip \
 && curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

EXPOSE 90
EXPOSE 91

CMD ["gg", "/usr/app/price-calculator", "--httpPort", "91", "--port", "90", "--TCPServer", "--tcpPort=9092", "--runtime", "php"]
```

Build and run the price calculator as a standalone service:

```bash
docker build --no-cache --pull -f Dockerfile.priceCalculator -t price-calculator-php:test .
docker network create graftcode_demo
docker run -d --network graftcode_demo -p 90:90 -p 91:91 -p 9092:9092 --name price_calculator price-calculator-php:test
```

Open [http://localhost:90/GV](http://localhost:90/GV) — the price calculator is now an independent service with its own Graftcode Vision. You can see `EnergyPriceCalculator.getPrice` listed with its return type. (This gateway uses `--port 90` for the primary listener and `--httpPort 91` for the second HTTP stack; Vision is also on **90** at `/GV`.)

## Step 6. Connect the billing service through a Graft

Now that the price calculator runs on its own gateway, install its **Graft** — the strongly-typed client that Graftcode generates automatically.

From Graftcode Vision at [http://localhost:90/GV](http://localhost:90/GV), select **Packagist**, then **Composer**, and copy the registry URL. Composer 2.11 has no `--repository` option. Configure the repository, then require the package Vision prints. For this calculator that package is `graft-packagist-example/price-calculator`. Also require `graftcode/hypertube-php-sdk` and `symfony/yaml`. The registry metadata does not install the SDK, and `GraftConfig::setConfig` needs Symfony Yaml.

```bash
composer config repositories.graft composer https://grft.dev/01a208a9-9904-791b-a9ef-33031fe00510__graftcode
composer require graft-packagist-example/price-calculator:1.0.0 graftcode/hypertube-php-sdk symfony/yaml
```

> The exact package name and registry URL are shown in Graftcode Vision — copy them from there.

Add Hypertube post-install scripts to `composer.json` in the project root (required after `graftcode/hypertube-php-sdk` is installed):

```json
"scripts": {
    "post-install-cmd": [
        "@post-update-cmd"
    ],
    "post-update-cmd": [
        "@php vendor/graftcode/hypertube-php-sdk/scripts/download-lfs-files.php",
        "@php vendor/graftcode/hypertube-php-sdk/scripts/extract-zip-packages.php"
    ]
}
```

The image build runs these scripts. The billing image installs `ext-zip` and `ext-ffi` with `docker-php-ext-install zip ffi`, and the build needs network access for the Hypertube Git LFS binaries. Do not run `composer update` in this project before that build.

> **If the image build fails**
>
> `composer update` unpacks the Hypertube ZIP archives and then deletes them. The image build runs the same scripts and looks for those archives again, so it stops with `All components not extracted`. Do not add a `.dockerignore`. Delete the `vendor` directory and rebuild. `composer install` inside the image downloads and extracts the binaries.

The SDK install needs `ffi`, `zip`, `curl`, `openssl`, and `mbstring`. `ffi.enable` has to be on.

```ini
extension=ffi
extension=zip
extension=curl
extension=openssl
extension=mbstring
ffi.enable=true
```

This is the only code change. In `GRAFT_CONFIG`, `name=` is the package Vision published, `graft-packagist-example/price-calculator`.

`require_once` Composer's `vendor/autoload.php` before the class is used. Call `GraftConfig::setConfig` at file scope, before any call on `EnergyPriceCalculator`. A call inside `calculateBill` is too late once the Graft class has already been initialized.

Update `src/BillingService.php`. Prefer exact `use` namespaces from Vision or the installed Graft package.

```php
<?php

declare(strict_types=1);

namespace Energy;

use Graft\Packagist\Energy\EnergyPriceCalculator;
use Graft\Packagist\PriceCalculator\GraftConfig;

require_once __DIR__ . '/../vendor/autoload.php';

GraftConfig::setConfig(getenv('GRAFT_CONFIG'));

class BillingService
{
    public static function calculateBill(int $kwhUsed): int
    {
        $price = EnergyPriceCalculator::getPrice();

        return $kwhUsed * $price;
    }
}
```

The billing service now reads its configuration from the `GRAFT_CONFIG` environment variable and has no knowledge of whether the price calculator runs in-process or on a remote host. From this point on, switching between monolith and microservice is purely a configuration change.

## Step 7. Run as a microservice

Stop the monolith container, rebuild the image with the updated code, and run the billing service pointing at the remote price calculator.

> In `GRAFT_CONFIG`, `name=` is the package Vision published, `graft-packagist-example/price-calculator`.

```bash
docker stop energy_platform
docker rm energy_platform
docker build --no-cache --pull -t php-energy-platform:test .
docker run -d --network graftcode_demo \
  -e GRAFT_CONFIG="name=graft-packagist-example/price-calculator;host=ws://price_calculator:90/ws;runtime=php;modules=/usr/app/src" \
  -p 80:80 \
  --name energy_platform php-energy-platform:test
```

Open [http://localhost:80/GV](http://localhost:80/GV) and call `BillingService.calculateBill` with `250`. Same method, same result — but the price calculation now happens over the network in a separate container.

## Step 8. Switch back to monolith

Want to go back to a monolith? Stop and restart with `host=inMemory` instead:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d \
  -e GRAFT_CONFIG="name=graft-packagist-example/price-calculator;host=inMemory;runtime=php;modules=/usr/app/src" \
  -p 80:80 \
  --name energy_platform php-energy-platform:test
```

Compare the two configurations side by side:

```text
# Monolith (in-process)
name=graft-packagist-example/price-calculator;host=inMemory;runtime=php;modules=/usr/app/src

# Microservice (remote)
name=graft-packagist-example/price-calculator;host=ws://price_calculator:90/ws;runtime=php;modules=/usr/app/src
```

`GRAFT_CONFIG` owns the topology — same Docker image, same business logic, one environment variable. Switch back and forth as often as you need.

## Step 9. Prove the microservice call goes over the network

Switch back to microservice mode to verify the call is truly remote:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d --network graftcode_demo \
  -e GRAFT_CONFIG="name=graft-packagist-example/price-calculator;host=ws://price_calculator:90/ws;runtime=php;modules=/usr/app/src" \
  -p 80:80 \
  --name energy_platform php-energy-platform:test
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
CMD ["gg", "/usr/app/src", "--projectKey", "YOUR_PROJECT_KEY"]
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

- Start with both classes in the same project as plain PHP — a normal monolith
- When you're ready to extract, host the module on its own Graftcode Gateway and install the Graft
- One import change in the consuming service — then topology is controlled by configuration forever
- Switch between monolith and microservice (and back) with one environment variable

> With Graftcode, extracting a module from a monolith is not a rewrite — it's a one-time import change followed by a configuration switch. After that, your code stays focused on business logic while the architecture adapts to your operational needs.

</collapsible>
