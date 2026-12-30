# ⚡ OverFast API
![Python](https://shields.tekrop.fr/endpoint?url=https://gist.githubusercontent.com/TeKrop/15a234815aa74059953a766a10e92688/raw/python-version.json)
[![Build Status](https://github.com/TeKrop/overfast-api/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/TeKrop/overfast-api/actions/workflows/build.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=TeKrop_overfast-api&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=TeKrop_overfast-api)
![Coverage](https://shields.tekrop.fr/endpoint?url=https://gist.githubusercontent.com/TeKrop/1362ebafcd51d3f65dae7935b1d322eb/raw/pytest.json)
[![Issues](https://shields.tekrop.fr/github/issues/TeKrop/overfast-api)](https://github.com/TeKrop/overfast-api/issues)
[![Documentation](https://shields.tekrop.fr/badge/documentation-yes-brightgreen.svg)](https://overfast-api.tekrop.fr)
[![License: MIT](https://shields.tekrop.fr/github/license/TeKrop/overfast-api)](https://github.com/TeKrop/overfast-api/blob/master/LICENSE)
![Mockup OverFast API](static/logo.png)

> OverFast API provides comprehensive data on Overwatch heroes, game modes, maps, and player statistics by scraping Blizzard pages. Built with **FastAPI** and **Selectolax**, **PostgreSQL** for persistent storage, **Stale-While-Revalidate caching** via **Valkey** and **nginx (OpenResty)**, **taskiq** background workers, and **TCP Slow Start + AIMD throttling** for Blizzard requests.

> 🕸️ Prefer GraphQL ? Check out [**OverGraphQL API**](https://github.com/TeKrop/overgraphql-api), a GraphQL facade over OverFast API exposing the same data as a single relational graph — fetch exactly what you need in one query.

## Table of contents
* [✨ Live instance](#-live-instance)
  * [Data conventions](#data-conventions)
  * [Cache durations](#cache-durations)
* [🤖 AI agents](#-ai-agents)
* [🐋 Self-hosting](#-self-hosting)
  * [Running behind a reverse proxy](#running-behind-a-reverse-proxy)
  * [Settings](#settings)
  * [Monitoring](#monitoring)
* [🐍 How it works](#-how-it-works)
  * [Layered architecture](#layered-architecture)
  * [Caching and request flow](#caching-and-request-flow)
  * [Player profile flow](#player-profile-flow)
  * [Background worker](#background-worker)
  * [Blizzard throttle](#blizzard-throttle-tcp-slow-start--aimd)
* [💽 Development](#-development)
  * [Code quality](#code-quality)
  * [Testing](#testing)
  * [Pre-commit](#pre-commit)
* [🤝 Contributing](#-contributing)
* [🚀 Community projects](#-community-projects)
* [🙏 Credits](#-credits)
* [📝 License](#-license)


## ✨ [Live instance](https://overfast-api.tekrop.fr)
The live instance operates with a rate limit applied per second, shared across all endpoints. You can view the current rate limit on the home page, and this limit may be adjusted as needed. For higher request throughput, consider hosting your own instance on a dedicated server 👍

- Live instance (Redoc documentation) : https://overfast-api.tekrop.fr/
- Swagger UI : https://overfast-api.tekrop.fr/docs
- Status page : https://uptime-overfast-api.tekrop.fr/

### Data conventions

In player career statistics, various conversions are applied for ease of use:
- **Duration values** are converted to **seconds** (integer)
- **Percent values** are represented as **integers**, omitting the percent symbol
- Integer and float string representations are converted to their respective types

### Cache durations

Below is the current list of TTL values configured for the API cache. The latest values are available on the API homepage.
* Heroes list : 1 day
* Hero specific data : 1 day
* Roles list : 1 day
* Gamemodes list : 1 day
* Maps list : 1 day
* Players career : 1 hour
* Players search : 10 min

## 🤖 AI agents
The [`overfast-api` skill](skills/overfast-api/SKILL.md) teaches AI agents (Claude Code, Codex, Cursor, etc.) which endpoint to call, how to find a player and how to handle errors. Install it in your project with the [`skills`](https://github.com/vercel-labs/skills) CLI :

```shell
npx skills add TeKrop/overfast-api
```

You can also copy the `skills/overfast-api` folder into your agent's skills directory (`.claude/skills/` for Claude Code).

## 🐋 Self-hosting
Running the project is straightforward. Ensure you have `docker` and `docker compose` installed. Next, generate a `.env` file using the provided `.env.dist` template, and set `POSTGRES_PASSWORD` (and `GRAFANA_ADMIN_PASSWORD` if enabling monitoring) — these ship blank on purpose. `POSTGRES_PASSWORD` is required by docker compose itself; `GRAFANA_ADMIN_PASSWORD` is checked by the `just up`/`make up` monitoring targets before starting the stack. Finally, if `just` is already installed on your machine, execute the following command :

```shell
just up
```

You can also use the `Makefile` alternative :

```shell
make up
```

### Running behind a reverse proxy

> ⚠️ Set `TRUSTED_PROXY_CIDRS` in your `.env`, otherwise all your users will share a single rate limit bucket.

nginx rate limits per client IP using the TCP peer address. When another proxy sits in front of the stack, every request appears to come from that proxy, so the whole traffic ends up throttled as one client. Set `TRUSTED_PROXY_CIDRS` to the CIDR(s) your proxy connects from (e.g. `172.16.0.0/12` for a host level proxy reaching the published port), so the real client IP is recovered from the `X-Forwarded-For` header. Your proxy must forward it with `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`.

Leave it empty when nginx is exposed directly to the internet : the header is then ignored, which is exactly what prevents clients from spoofing it to bypass the rate limit. Never set it to `0.0.0.0/0`, as it would trust every client and allow anyone to bypass the rate limit.

### Settings
Should you wish to customize according to your specific requirements, here is a detailed list of available settings:

- `APP_VOLUME_PATH`: Folder for shared app data like logs, Valkey save file and dotenv file (app settings)
- `APP_PORT`: Port for the app container (default is `80`).
- `APP_BASE_URL` : Base URL for exposed links in endpoints like player search and maps listing.
- `TRUSTED_PROXY_CIDRS`: Comma-separated CIDRs of upstream proxies allowed to set `X-Forwarded-For` (e.g. `10.0.0.0/8,172.16.0.0/12`). Empty by default, meaning rate limits key on the TCP peer address. See [Running behind a reverse proxy](#running-behind-a-reverse-proxy).
- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`: PostgreSQL connection settings for persistent storage. `POSTGRES_PASSWORD` has no default and **must** be set in `.env`, docker compose will refuse to start otherwise.

You likely won't need to modify other generic settings, but if you're curious about their functionality, consult the docstrings within the `app/config.py` file for further details.

### Monitoring

OverFast API ships an optional observability stack built on **Prometheus** and **Grafana**. When enabled, metrics are collected from two sources: **Nginx/OpenResty** (all requests, including Valkey cache hits) via a Lua module, and **FastAPI middleware** (requests that reach the app — cache misses only). Both sources normalize dynamic path segments (player IDs, hero keys) to prevent cardinality explosion, using matching Python and Lua implementations.

![Grafana dashboard screenshot](static/monitoring/grafana_dashboard.png)

Key metrics tracked include request rates and status code distribution, cache hit/miss ratios, Blizzard upstream call rates, AIMD throttle state, and background task throughput. Auto-provisioned Grafana dashboards cover API usage, API health, Blizzard calls, tasks & rate limiting, and system metrics.

Enable the full stack with a single command:

```shell
just up monitoring=true
```

`GRAFANA_ADMIN_PASSWORD` has no default and **must** be set in `.env`; `just up monitoring`/`make up_monitoring` refuse to start the stack otherwise.

For detailed metric definitions, normalization rules, dashboard descriptions, and troubleshooting, see [app/monitoring/README.md](app/monitoring/README.md).

## 🐍 How it works

The request, player profile and worker diagrams below share the same color code:

| Color | Meaning |
|---|---|
| 🔵 Blue | Cache layer (Nginx, Valkey) |
| 🟣 Purple | Application (FastAPI app, taskiq worker) |
| 🩷 Pink | Persistent storage (PostgreSQL) |
| 🟠 Orange | External source (Blizzard) |
| 🟢 Green | Fresh data path |
| 🟡 Yellow | Stale data path, a background refresh is enqueued |
| 🔴 Red | No usable data, Blizzard is called synchronously |

### Layered architecture

The codebase follows strict DDD layering — dependencies only flow inward. `domain` has no knowledge of FastAPI, Valkey, or Postgres; it only sees `typing.Protocol` ports, which `adapters` implement.

```mermaid
flowchart TD
    api["api — routers, DI, response models"] --> domain
    api --> adapters
    api --> infrastructure
    adapters["adapters — Blizzard client, Valkey cache, Postgres storage, taskiq"] --> domain
    adapters --> infrastructure
    domain["domain — parsers, services (SWR), ports"] -.->|logger only| infrastructure["infrastructure — logger, singletons, error helpers"]

    classDef api fill:#3b82f633,stroke:#3b82f6
    classDef adapters fill:#a855f733,stroke:#a855f7
    classDef domain fill:#22c55e33,stroke:#22c55e
    classDef infra fill:#9ca3af33,stroke:#9ca3af
    class api api
    class adapters adapters
    class domain domain
    class infrastructure infra
```

### Caching and request flow

OverFast API uses **Valkey** for two things:
- **API cache**: maps each URI (the cache key) to an **SWR envelope**, a JSON object with the response payload and three timestamps: `stored_at`, `staleness_threshold`, and `stale_while_revalidate`. Nginx reads this envelope directly, so cached responses never reach FastAPI.
- **Player negative cache**: short-lived entries for unknown players. Player profiles themselves live in **PostgreSQL**.

A request goes through two steps. First, Nginx looks the URI up in Valkey. If the key exists, Nginx answers alone. It computes the `Age` header from `stored_at`, and adds `stale-while-revalidate` to `Cache-Control` when the envelope carries one.

```mermaid
sequenceDiagram
    autonumber
    actor User
    box rgba(59,130,246,0.12) Cache layer
        participant Nginx
        participant Valkey
    end
    box rgba(168,85,247,0.12) Application
        participant App
    end

    User->>Nginx: Make an API request
    Nginx->>Valkey: Check API cache (SWR envelope)

    alt Cache hit
        rect rgba(34,197,94,0.15)
            Valkey-->>Nginx: Return SWR envelope
            Nginx-->>User: 200 OK with Age and Cache-Control headers
        end
    else Cache miss
        rect rgba(239,68,68,0.12)
            Valkey-->>Nginx: No result
            Nginx->>App: Forward request (next diagram)
        end
    end
```

On a cache miss, the App loads the data from PostgreSQL and picks one of three paths depending on its age:

- **Fresh** (age < `staleness_threshold`): the App writes a new envelope to Valkey and returns the data.
- **Stale** (age ≥ `staleness_threshold`): the App returns the stored data, writes an envelope with `stale_while_revalidate` set, and enqueues a background refresh for the worker.
- **No data yet**: the App fetches from Blizzard, parses the response, stores it, and returns it.

```mermaid
sequenceDiagram
    autonumber
    box rgba(59,130,246,0.12) Cache layer
        participant Nginx
        participant Valkey
    end
    box rgba(168,85,247,0.12) Application
        participant App
        participant Worker
    end
    box rgba(236,72,153,0.12) Storage
        participant PostgreSQL
    end
    box rgba(249,115,22,0.12) External
        participant Blizzard
    end

    Nginx->>+App: Forward request
    App->>PostgreSQL: Load stored data

    alt Fresh data in storage
        rect rgba(34,197,94,0.15)
            App->>Valkey: Store fresh SWR envelope
        end
    else Stale data in storage
        rect rgba(234,179,8,0.15)
            App->>Worker: Enqueue background refresh
            App->>Valkey: Store SWR envelope (stale-while-revalidate set)
        end
    else No data yet — first request
        rect rgba(239,68,68,0.12)
            App->>+Blizzard: Fetch data
            Blizzard-->>-App: Return data
            App->>App: Parse response
            App->>PostgreSQL: Store data
            App->>Valkey: Store fresh SWR envelope
        end
    end
    App-->>-Nginx: Return data
```

The worker side of the stale path is described in [Background worker](#background-worker).

### Player profile flow

Player profiles go through the same Nginx lookup. On a cache miss, the App uses the age of the profile stored in **PostgreSQL**. A profile counts as stale from half the staleness threshold, so the worker refreshes it before it expires.

```mermaid
sequenceDiagram
    autonumber
    box rgba(59,130,246,0.12) Cache layer
        participant Nginx
        participant Valkey
    end
    box rgba(168,85,247,0.12) Application
        participant App
        participant Worker
    end
    box rgba(236,72,153,0.12) Storage
        participant PostgreSQL
    end
    box rgba(249,115,22,0.12) External
        participant Blizzard
    end

    Nginx->>+App: Forward player profile request
    App->>PostgreSQL: Load stored profile

    alt Age below half the staleness threshold
        rect rgba(34,197,94,0.15)
            App->>Valkey: Store fresh SWR envelope
        end
    else Age past half the staleness threshold
        rect rgba(234,179,8,0.15)
            App->>Worker: Enqueue refresh_player_profile
            App->>Valkey: Store SWR envelope (stale-while-revalidate set)
        end
    else No profile, or age past the staleness threshold
        rect rgba(239,68,68,0.12)
            App->>+Blizzard: Fetch search data (lastUpdated)
            Blizzard-->>-App: Return search data
            alt lastUpdated unchanged
                App->>PostgreSQL: Bump updated_at (reuse stored HTML)
            else Profile changed, or no profile yet
                App->>+Blizzard: Fetch player HTML
                Blizzard-->>-App: Return HTML
                App->>PostgreSQL: Upsert player profile
            end
            App->>App: Parse HTML
            App->>Valkey: Store fresh SWR envelope
        end
    end
    App-->>-Nginx: Return data
```

The `refresh_player_profile` task compares the current `lastUpdated` value from the Blizzard search endpoint with the stored one before deciding whether to download the HTML again. It then evicts the player's API cache keys, so the next request reads the refreshed profile.

```mermaid
sequenceDiagram
    autonumber
    box rgba(59,130,246,0.12) Cache layer
        participant Valkey
    end
    box rgba(168,85,247,0.12) Application
        participant Worker
    end
    box rgba(236,72,153,0.12) Storage
        participant PostgreSQL
    end
    box rgba(249,115,22,0.12) External
        participant Blizzard
    end

    Worker->>+Blizzard: Fetch search data (lastUpdated)
    Blizzard-->>-Worker: Return search data
    Worker->>+PostgreSQL: Load stored profile
    PostgreSQL-->>-Worker: Return stored profile
    alt lastUpdated unchanged
        rect rgba(34,197,94,0.15)
            Worker->>PostgreSQL: Bump updated_at (reuse stored HTML)
        end
    else Profile changed
        rect rgba(234,179,8,0.15)
            Worker->>+Blizzard: Fetch player HTML
            Blizzard-->>-Worker: Return HTML
            Worker->>PostgreSQL: Upsert player profile
        end
    end
    Worker->>Valkey: Evict player API cache keys
```

### Background worker

OverFast API runs a separate **taskiq** worker process alongside the FastAPI app:

```shell
# Worker
taskiq worker app.worker:broker
# Scheduler
taskiq scheduler app.worker:scheduler
```

**On-demand tasks** (enqueued by the App when it serves stale data):
- `refresh_heroes`, `refresh_hero`, `refresh_roles`, `refresh_maps`, `refresh_gamemodes`
- `refresh_player_profile`

**Scheduled cron tasks**:
- `cleanup_stale_players` — daily at 03:00 UTC (removes expired profiles from PostgreSQL)
- `check_new_hero` — daily at 02:00 UTC (detects newly released heroes)

The broker is a custom `ValkeyListBroker` backed by Valkey lists. Deduplication is handled by `ValkeyTaskQueue`, which uses `SET NX` so the same entity (e.g. a player battletag) is never enqueued twice for the same task type.

```mermaid
flowchart LR
    App -->|stale data served| Queue
    Queue[(Valkey task list)] -->|BRPOP| Worker
    Worker -->|fetch| Blizzard
    Worker -->|upsert| PostgreSQL[(PostgreSQL)]
    Worker -->|store envelope or evict keys| Valkey[(Valkey API cache)]

    classDef app fill:#a855f733,stroke:#a855f7
    classDef cache fill:#3b82f633,stroke:#3b82f6
    classDef storage fill:#ec489933,stroke:#ec4899
    classDef external fill:#f9731633,stroke:#f97316
    class App,Worker app
    class Queue,Valkey cache
    class PostgreSQL storage
    class Blizzard external
```

### Blizzard throttle (TCP Slow Start + AIMD)

The `BlizzardThrottle` component manages a self-adjusting inter-request delay that maximises throughput without triggering Blizzard 403s. **Only the HTTP status code is used as a signal** — response latency is intentionally ignored because player profiles are inherently slow and do not indicate rate limiting.

Throttle state (`throttle:delay`, `throttle:ssthresh`, `throttle:streak`, `throttle:last_403`, `throttle:last_request`) is persisted in Valkey so it survives restarts and is shared between the API and worker processes.

The throttle moves between three phases. Within a phase, every 200 increments a streak counter and any other status resets it. The table gives what happens when the streak reaches its target.

| Phase | Condition | Behaviour |
|---|---|---|
| **Slow Start** | `delay > ssthresh` | Halve delay every N consecutive 200s — fast exponential convergence |
| **AIMD** | `delay ≤ ssthresh` | Subtract `delta` (50 ms) every M consecutive 200s, down to `min_delay` — cautious linear probe |
| **Penalty** | Any 403 | Double delay (min `penalty_delay`), set `ssthresh = delay × 2`, reset streak, block recovery for `penalty_duration` s |

```mermaid
stateDiagram-v2
    [*] --> SlowStart : startup
    SlowStart --> SlowStart : N × 200 — halve delay
    SlowStart --> AIMD : delay ≤ ssthresh
    AIMD --> AIMD : M × 200 — delay −= delta
    SlowStart --> Penalty : 403
    AIMD --> Penalty : 403
    Penalty --> SlowStart : penalty_duration elapsed

    classDef slow fill:#eab30833,stroke:#eab308
    classDef aimd fill:#22c55e33,stroke:#22c55e
    classDef penalty fill:#ef444433,stroke:#ef4444
    class SlowStart slow
    class AIMD aimd
    class Penalty penalty
```

## 💽 Development
Same as for self-hosting, ensure you have `docker` and `docker compose` installed, and generate a `.env` file using the provided `.env.dist` template. You can customize the `.env` file according to your requirements to configure the volumes used by the OverFast API (see [Settings](#settings)).

Then, execute the following commands to launch the dev server (you can still use the `make` alternative if `just` is not installed on your machine) :

```shell
just build          # Build the images, needed for all further commands
just start          # Launch OverFast API (dev mode with autoreload)
just start_testing  # Launch OverFast API (testing mode, with reverse proxy)
```
The dev server will be running on the port `8000`. Reverse proxy will be running on the port `8080` in testing mode. You can use the `just down` command to stop and remove the containers. Feel free to type `just` or `just help` to access a comprehensive list of all available commands for your reference.

### Code quality
The code quality is checked using `ruff` for linting and formatting, and `pyrefly` for type checking. I'm also using `ruff format` for imports ordering and code formatting, enforcing PEP-8 convention on my code. To check the quality of the code, you just have to run the following commands :

```shell
just check     # Run pyrefly type checker
just lint      # Run ruff linter, import-linter contracts and complexipy complexity check
just format    # Run ruff formatter
```

### Testing
The code has been tested using unit testing, except some rare parts which are not relevant to test. There are tests on the parsers, the domain services, the adapters, and the API views (using FastAPI TestClient class). Tests are organized to mirror the DDD layer structure: `tests/domain/`, `tests/adapters/`, `tests/infrastructure/`, `tests/players/`, `tests/heroes/`, etc.

Running tests with coverage (default)
```shell
just test
```

Running tests with given args (without coverage)
```shell
just test tests/domain/services
make test PYTEST_ARGS="tests/domain/services"
```

### Pre-commit
The project is using [pre-commit](https://pre-commit.com/) framework to ensure code quality before making any commit on the repository. After installing the project dependencies, you can install the pre-commit by using the `pre-commit install` command.

The configuration can be found in the `.pre-commit-config.yaml` file. It runs the following checks on modified files before each commit:
- `ruff` for linting and auto-fixing
- `ruff format` for code formatting
- `pyrefly` for type checking

## 🤝 Contributing

Contributions, issues and feature requests are welcome ! Do you want to update the heroes data (health, armor, shields, etc.) or the maps list ? Don't hesitate to consult the dedicated [CONTRIBUTING file](https://github.com/TeKrop/overfast-api/blob/main/CONTRIBUTING.md).


## 🚀 Community projects
Projects using OverFast API as a data source are listed below. Using it in your project ? Create a PR to update the README.md, or reach out via email with your project link, and I'll add it !

- Counterwatch, an Overwatch overlay and stat tracker (https://www.counterwatch.gg)
- Futuregamers Interface, including an Overwatch profile tracker (https://fi.futuregamers.eu/overwatch)
- Overbot, a Discord bot for Overwatch with player stats, rank levels, hero meta, OWCS esport scores and LFG listings (https://overbot.net/)
- overwatch_py, an async Python client for the OverFast API (https://github.com/Leo890728/overwatch_py)
- OverwatchPy, a Python wrapper for the API (https://github.com/alexraskin/overwatchpy)
- OWT, an Overwatch tournament platform with brackets, drafts, rank tracking and player stats (https://github.com/CraazzzyyFoxx/overwatch-tournaments)
- SeeMeta, a website with an Overwatch hero tier list, hero pages, perks and maps (https://seemeta.com/en/overwatch/tier-list)
- Watch Over, mobile app by @Backxtar (https://gitlab.backxtar.de/backxtar/watch-over-app)

## 🙏 Credits

All maps screenshots hosted by the API are owned by Blizzard. Sources :
- Blizzard Press Center (https://blizzard.gamespress.com)
- Overwatch Wiki (https://overwatch.fandom.com/wiki/)


## 📝 License

Copyright © 2021-2026 [Valentin PORCHET](https://github.com/TeKrop).

This project is [MIT](https://github.com/TeKrop/overfast-api/blob/master/LICENSE) licensed.
