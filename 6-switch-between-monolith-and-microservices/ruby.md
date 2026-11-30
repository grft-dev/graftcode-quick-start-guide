---
title: "Ruby"
description: "Build two Ruby classes in one project as a monolith, then extract one into a separate microservice with Graftcode — and switch freely between the two topologies with a single configuration change."
---

## Goal

Start with two Ruby classes in a single project running as a monolith, then extract one into a separate microservice using Graftcode. After that one-time setup, switch freely between monolith and microservice by changing a single configuration value — zero further code changes.

### What You'll See

- Create two Ruby classes in the same project — a price calculator and a billing service that calls it directly.
- Host both in a single container or a single local Gateway process as a monolith.
- Extract the price calculator into its own container as a standalone microservice.
- Connect the billing service through a Graft.
- Switch between monolith and microservice by changing one environment variable — no code changes from that point on.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running — for the container walkthrough below
- [Ruby](https://www.ruby-lang.org/en/downloads/) 3.2 or newer and [Bundler](https://bundler.io/) — for console hosting, `bundle install`, and Graft wiring. Ruby must be a **shared** build when you run Gateway locally.

## Step 1. Create a project folder

```bash
mkdir ruby-energy-platform
cd ruby-energy-platform
```

Create `energy-platform.gemspec`:

```ruby
# frozen_string_literal: true

Gem::Specification.new do |spec|
  spec.name = "energy-platform"
  spec.version = "1.0.0"
  spec.authors = ["Example"]
  spec.summary = "Energy platform - switches between monolith and microservice deployments"
  spec.license = "MIT"
  spec.files = Dir["lib/**/*.rb"]
  spec.require_paths = ["lib"]
  spec.required_ruby_version = ">= 3.2.0"
end
```

Create `Gemfile`:

```ruby
# frozen_string_literal: true

source "https://rubygems.org"

gemspec
```

Create `.dockerignore` in the project root so **host-only Bundler output is never copied into the image**:

```gitignore
# Do not ship Windows/macOS bundle paths into Linux containers — native gems (e.g. ffi x64-mingw-ucrt)
# conflict with Linux (x86_64-linux-gnu) and cause FrozenError / duplicate constant warnings at runtime.
vendor/
.bundle/
```

If you already ran `bundle install --path vendor/bundle` on **Windows**, delete `vendor/` before `docker build` (or rely on `.dockerignore`). Otherwise `COPY . /usr/app/` pulls **Ruby 3.4 + mingw `ffi`** next to the image’s **Ruby 3.3 + Linux `ffi`**, and Gateway fails with **`FrozenError: can't modify frozen Hash`** when both versions load.

## Step 2. Write the price calculator

Create `lib/energy_price_calculator.rb`:

```ruby
# frozen_string_literal: true

class EnergyPriceCalculator
  def self.get_price
    rand(100..104)
  end
end
```

## Step 3. Write the billing service

Create `lib/billing_service.rb`:

```ruby
# frozen_string_literal: true

class BillingService
  def self.calculate_bill(kwh_used)
    price = EnergyPriceCalculator.get_price
    kwh_used * price
  end
end
```

A direct class reference — no Graftcode wiring yet.

## Step 4. Host as a monolith

Create a `Dockerfile` in the project root:

```dockerfile
FROM ruby:3.3-bookworm

WORKDIR /usr/app

COPY . /usr/app/

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb \
 && bundle install \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

ENV HYPERTUBE_RUBY_RUNTIME_PATH=/usr/local/lib/libruby.so

EXPOSE 80

CMD ["gg", ".", "--runtime", "ruby"]
```

Keep **`.dockerignore`** from Step 1 in the repo before building — without it, a host **`vendor/bundle`** from `bundle install` (especially on **Windows**) is copied in and breaks native gems such as **`ffi`** at runtime.

Build and run:

```bash
docker build --no-cache --pull -t ruby-energy-platform:test .
docker run -d -p 80:80 --name energy_platform ruby-energy-platform:test
```

`gg` (Graftcode Gateway) scans the gem project under `/usr/app`, discovers both classes, and exposes their public class methods. Open [http://localhost:80/GV](http://localhost:80/GV) and invoke `BillingService.calculate_bill` — both classes show up because everything runs in one process.

### Host the monolith from the console

From the project root (`ruby-energy-platform`), install Gateway once, set `HYPERTUBE_RUBY_RUNTIME_PATH`, then expose **both** classes on **port 8080** (Docker above uses **80**). Vision: [http://localhost:8080/GV](http://localhost:8080/GV).

```multi
#### PowerShell (Windows)

```powershell
$rubyLib = ruby -rrbconfig -e "c = RbConfig::CONFIG; so = c['LIBRUBY_SO']; candidates = [File.join(c['libdir'], so), File.join(c['bindir'], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)"
$env:HYPERTUBE_RUBY_RUNTIME_PATH = $rubyLib

bundle install
iwr https://grft.dev/get | iex
.\gg.exe . --runtime ruby --port 8080
```

#### Bash (Linux)

```bash
export HYPERTUBE_RUBY_RUNTIME_PATH="$(ruby -e 'require "rbconfig"; c = RbConfig::CONFIG; so = c["LIBRUBY_SO"]; candidates = [File.join(c["libdir"], so), File.join(c["bindir"], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)')"

bundle install
curl -fsSL https://grft.dev/get | sh
./gg . --runtime ruby --port 8080
```

#### macOS (zsh or bash)

```bash
export HYPERTUBE_RUBY_RUNTIME_PATH="$(ruby -e 'require "rbconfig"; c = RbConfig::CONFIG; so = c["LIBRUBY_SO"]; candidates = [File.join(c["libdir"], so), File.join(c["bindir"], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)')"

bundle install
curl -fsSL https://grft.dev/get | sh
./gg . --runtime ruby --port 8080
```
```

## Step 5. Extract the price calculator as a separate microservice

Create `Dockerfile.priceCalculator`:

```dockerfile
FROM ruby:3.3-bookworm

WORKDIR /usr/app

COPY . /usr/app/

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && curl -fsSL grft.dev/get/gg | sh && dpkg -i gg.deb && rm gg.deb \
 && bundle install \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

ENV HYPERTUBE_RUBY_RUNTIME_PATH=/usr/local/lib/libruby.so

EXPOSE 90
EXPOSE 91

CMD ["gg", ".", "--runtime", "ruby", "--types", "EnergyPriceCalculator", "--httpPort", "91", "--port", "90", "--TCPServer", "--tcpPort=9092"]
```

The second container uses the same gem layout as the monolith. `--types EnergyPriceCalculator` exposes only that class as a standalone service while keeping the usual Ruby hosting path (gem root with `*.gemspec`).

Build and run the dedicated gateway:

```bash
docker build --no-cache --pull -f Dockerfile.priceCalculator -t price-calculator-ruby:test .
docker network create graftcode_demo
docker run -d --network graftcode_demo -p 90:90 -p 91:91 -p 9092:9092 --name price_calculator price-calculator-ruby:test
```

Open [http://localhost:90/GV](http://localhost:90/GV) — only `EnergyPriceCalculator` is published on this Gateway instance. (This gateway uses `--port 90` for the primary listener and `--httpPort 91` for the second HTTP stack; Vision is also on **90** at `/GV`.)

### Host the price calculator from the console

Run this in a **second terminal** from the same project root while the monolith Gateway from Step 4 is stopped (only one process should own the gem root at a time until you split topologies with `GRAFT_CONFIG`). Console samples use **8090** / **8091** instead of Docker **90** / **91**. Vision: [http://localhost:8090/GV](http://localhost:8090/GV).

```multi
#### PowerShell (Windows)

```powershell
$rubyLib = ruby -rrbconfig -e "c = RbConfig::CONFIG; so = c['LIBRUBY_SO']; candidates = [File.join(c['libdir'], so), File.join(c['bindir'], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)"
$env:HYPERTUBE_RUBY_RUNTIME_PATH = $rubyLib

.\gg.exe . --runtime ruby --types EnergyPriceCalculator --port 8090 --httpPort 8091
```

#### Bash (Linux)

```bash
export HYPERTUBE_RUBY_RUNTIME_PATH="$(ruby -e 'require "rbconfig"; c = RbConfig::CONFIG; so = c["LIBRUBY_SO"]; candidates = [File.join(c["libdir"], so), File.join(c["bindir"], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)')"

./gg . --runtime ruby --types EnergyPriceCalculator --port 8090 --httpPort 8091
```

#### macOS (zsh or bash)

```bash
export HYPERTUBE_RUBY_RUNTIME_PATH="$(ruby -e 'require "rbconfig"; c = RbConfig::CONFIG; so = c["LIBRUBY_SO"]; candidates = [File.join(c["libdir"], so), File.join(c["bindir"], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)')"

./gg . --runtime ruby --types EnergyPriceCalculator --port 8090 --httpPort 8091
```
```

## Step 6. Connect the billing service through a Graft

From Vision at [http://localhost:90/GV](http://localhost:90/GV) (Docker) or [http://localhost:8090/GV](http://localhost:8090/GV) (console), choose **RubyGems** and copy the `gem install` / Bundler snippet.

Merge that gem into the root `Gemfile` next to `gemspec` (illustration only — **paste Vision's `source` + `gem` lines**):

```ruby
# frozen_string_literal: true

source "https://rubygems.org"

source "https://grft.dev/<uuid>__free" do
  gem "graft-rubygems-energy-platform_5kg1tc", "1.0.0"
end

gemspec
```

Run

```bash
# bash / macOS / Linux (omit if Gemfile.lock does not exist yet)
rm -f Gemfile.lock
bundle install
```

```powershell
# PowerShell
Remove-Item Gemfile.lock -ErrorAction SilentlyContinue
bundle install
```

locally so `Gemfile.lock` captures the Graft coordinates, then rebuild the Docker image — the existing `RUN bundle install` layer pulls the gem during `docker build`.

Update `lib/billing_service.rb` to load the Graft and read configuration from `GRAFT_CONFIG`:

```ruby
# frozen_string_literal: true

require "graft_rubygems_energy_platform_5kg1tc"

class BillingService
  def self.calculate_bill(kwh_used)
    GraftConfig.set_config(ENV["GRAFT_CONFIG"])
    price = EnergyPriceCalculator.get_price
    kwh_used * price
  end
end
```

Use the exact `require` string and namespaces printed in Vision - generated Ruby typically mirrors the hosted types (for example `EnergyPriceCalculator` and `GraftConfig`). This single edit is the only code change in the tutorial; topology is now driven entirely by `GRAFT_CONFIG`, as described in [Configure Graft invocation](https://academy.graftcode.com/documentation).

> In `GRAFT_CONFIG`, `name=` is the graft's internal identifier (often like `graft.rubygems.energy_platform`) — **not** the hyphenated RubyGems package id. Copy the `name=` segment from Vision or the generated `GraftConfig`.

## Step 7. Run as a microservice

Rebuild the main image and run it on the Docker network:

```bash
docker stop energy_platform
docker rm energy_platform
docker build --no-cache --pull -t ruby-energy-platform:test .
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft.rubygems.energy_platform;host=ws://price_calculator:90/ws;runtime=ruby;modules=/usr/app" -p 80:80 --name energy_platform ruby-energy-platform:test
```

Call `BillingService.calculate_bill` from [http://localhost:80/GV](http://localhost:80/GV) — results match the monolith, but price selection now crosses the network.

### Run as a microservice from the console

Keep the price-calculator Gateway from Step 5 running on **8090**. In another terminal, set `GRAFT_CONFIG` and start the billing Gateway on **8080**:

```multi
**PowerShell (Windows):**

```powershell
$rubyLib = ruby -rrbconfig -e "c = RbConfig::CONFIG; so = c['LIBRUBY_SO']; candidates = [File.join(c['libdir'], so), File.join(c['bindir'], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)"
$env:HYPERTUBE_RUBY_RUNTIME_PATH = $rubyLib
$env:GRAFT_CONFIG = "name=graft.rubygems.energy_platform;host=ws://localhost:8090/ws;runtime=ruby;modules=."

.\gg.exe . --runtime ruby --port 8080
```

**Bash (Linux):**

```bash
export HYPERTUBE_RUBY_RUNTIME_PATH="$(ruby -e 'require "rbconfig"; c = RbConfig::CONFIG; so = c["LIBRUBY_SO"]; candidates = [File.join(c["libdir"], so), File.join(c["bindir"], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)')"
export GRAFT_CONFIG="name=graft.rubygems.energy_platform;host=ws://localhost:8090/ws;runtime=ruby;modules=."

./gg . --runtime ruby --port 8080
```

**macOS (zsh or bash):**

```bash
export HYPERTUBE_RUBY_RUNTIME_PATH="$(ruby -e 'require "rbconfig"; c = RbConfig::CONFIG; so = c["LIBRUBY_SO"]; candidates = [File.join(c["libdir"], so), File.join(c["bindir"], so)]; print(candidates.find { |path| File.file?(path) } || candidates.first)')"
export GRAFT_CONFIG="name=graft.rubygems.energy_platform;host=ws://localhost:8090/ws;runtime=ruby;modules=."

./gg . --runtime ruby --port 8080
```
```

Open [http://localhost:8080/GV](http://localhost:8080/GV) and call `BillingService.calculate_bill`. Copy the exact `name=` segment from Vision if it differs from the illustration above.

## Step 8. Switch back to monolith

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d -e GRAFT_CONFIG="name=graft.rubygems.energy_platform;host=inmemory;runtime=ruby;modules=/usr/app" -p 80:80 --name energy_platform ruby-energy-platform:test
```

Side-by-side:

```text
# Monolith (in-process)
name=graft.rubygems.energy_platform;host=inmemory;runtime=ruby;modules=/usr/app

# Microservice (remote)
name=graft.rubygems.energy_platform;host=ws://price_calculator:90/ws;runtime=ruby;modules=/usr/app
```

`GRAFT_CONFIG` owns the topology — same image, same Ruby source, one environment variable.

### Switch back to monolith from the console

Stop the price-calculator Gateway on **8090**, then start a single Gateway on **8080** with in-memory Graft routing:

**PowerShell (Windows):**

```powershell
$env:GRAFT_CONFIG = "name=graft.rubygems.energy_platform;host=inmemory;runtime=ruby;modules=."
.\gg.exe . --runtime ruby --port 8080
```

**Bash (Linux) / macOS (zsh or bash):**

```bash
export GRAFT_CONFIG="name=graft.rubygems.energy_platform;host=inmemory;runtime=ruby;modules=."
./gg . --runtime ruby --port 8080
```

Set `HYPERTUBE_RUBY_RUNTIME_PATH` in that terminal when you open a new shell session.

## Step 9. Prove the remote call

Switch back to microservice mode, then stop the price calculator while the billing gateway keeps running:

```bash
docker stop energy_platform
docker rm energy_platform
docker run -d --network graftcode_demo -e GRAFT_CONFIG="name=graft.rubygems.energy_platform;host=ws://price_calculator:90/ws;runtime=ruby;modules=/usr/app" -p 80:80 --name energy_platform ruby-energy-platform:test
docker stop price_calculator
```

Call `BillingService.calculate_bill` in [Graftcode Vision](http://localhost:80/GV) — you should see a connection error while the calculator is down.

Start the calculator again:

```bash
docker start price_calculator
```

The method works again without any code changes.

### Prove the remote call from the console

Start microservice mode (calculator on **8090**, billing on **8080** with `GRAFT_CONFIG` pointing at `ws://localhost:8090/ws`, as in Step 7). Stop only the calculator Gateway (Ctrl+C in that terminal), then call `BillingService.calculate_bill` in Vision at [http://localhost:8080/GV](http://localhost:8080/GV) — you should see a connection error. Restart the calculator Gateway; the call succeeds without code changes.

## Step 10. Run with a Project Key (recommended for real-world usage)

When you graduate beyond local UUID registries, add `--projectKey` to each `gg` invocation (Dockerfile `CMD`, orchestration env, or console) so RubyGems coordinates and MCP endpoints stay stable — see [Use a project key](https://academy.graftcode.com/documentation).

Console example (both gateways):

```powershell
.\gg.exe . --runtime ruby --port 8080 --projectKey "YOUR_PROJECT_KEY"
```

```bash
./gg . --runtime ruby --types EnergyPriceCalculator --port 8090 --httpPort 8091 --projectKey "YOUR_PROJECT_KEY"
```

<collapsible title="Old Way vs New Way">

### Without Graftcode

Extracting a module from a monolith usually means new HTTP APIs, DTOs, generated clients, redeploys, and another round of work if you collapse services again.

### With Graftcode

- Begin with ordinary Ruby classes in one repo
- Host the extracted module on Gateway, install its Ruby Graft once, and call through generated types
- Flip `host` between `inmemory` and `ws://...` whenever operations need a different topology

> The Ruby code you care about stops changing after the first Graft import — architectural experiments become configuration, not rewrites.

</collapsible>
