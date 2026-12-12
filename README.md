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
* [🐋 Run for production](#-run-for-production)
* [💽 Run as developer](#-run-as-developer)
* [👨‍💻 Technical details](#-technical-details)
* [🐍 Architecture](#-architecture)
* [📊 Monitoring](#-monitoring)
* [🤝 Contributing](#-contributing)
* [🚀 Community projects](#-community-projects)
* [🙏 Credits](#-credits)
* [📝 License](#-license)


## ✨ [Live instance](https://overfast-api.tekrop.fr)
The live instance operates with a rate limit applied per second, shared across all endpoints. You can view the current rate limit on the home page, and this limit may be adjusted as needed. For higher request throughput, consider hosting your own instance on a dedicated server 👍

- Live instance (Redoc documentation) : https://overfast-api.tekrop.fr/
- Swagger UI : https://overfast-api.tekrop.fr/docs
- Status page : https://uptime-overfast-api.tekrop.fr/

## 🐋 Run for production
Running the project is straightforward. Ensure you have `docker` and `docker compose` installed. Next, generate a `.env` file using the provided `.env.dist` template, and set `POSTGRES_PASSWORD` (and `GRAFANA_ADMIN_PASSWORD` if enabling monitoring) — these ship blank on purpose. `POSTGRES_PASSWORD` is required by docker compose itself; `GRAFANA_ADMIN_PASSWORD` is checked by the `just up`/`make up` monitoring targets before starting the stack. Finally, if `just` is already installed on your machine, execute the following command :

```shell
just up
```

You can also use the `Makefile` alternative :

```shell
make up
```

> ⚠️ **Running behind another reverse proxy?** Set `TRUSTED_PROXY_CIDRS` in your `.env`, otherwise all your users will share a single rate limit bucket.
>
> nginx rate limits per client IP using the TCP peer address. When another proxy sits in front of the stack, every request appears to come from that proxy, so the whole traffic ends up throttled as one client. Set `TRUSTED_PROXY_CIDRS` to the CIDR(s) your proxy connects from (e.g. `172.16.0.0/12` for a host level proxy reaching the published port), so the real client IP is recovered from the `X-Forwarded-For` header. Your proxy must forward it with `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`.
>
> Leave it empty when nginx is exposed directly to the internet : the header is then ignored, which is exactly what prevents clients from spoofing it to bypass the rate limit. Never set it to `0.0.0.0/0`, as it would trust every client and allow anyone to bypass the rate limit.

## 💽 Run as developer
Same as earlier, ensure you have `docker` and `docker compose` installed, and generate a `.env` file using the provided `.env.dist` template. You can customize the `.env` file according to your requirements to configure the volumes used by the OverFast API.

Then, execute the following commands to launch the dev server (you can still use the `make` alternative if `just` is not installed on your machine) :

```shell
just build          # Build the images, needed for all further commands
just start          # Launch OverFast API (dev mode with autoreload)
just start_testing  # Launch OverFast API (testing mode, with reverse proxy)
```
The dev server will be running on the port `8000`. Reverse proxy will be running on the port `8080` in testing mode. You can use the `just down` command to stop and remove the containers. Feel free to type `just` or `just help` to access a comprehensive list of all available commands for your reference.

### Generic settings
Should you wish to customize according to your specific requirements, here is a detailed list of available settings:

- `APP_VOLUME_PATH`: Folder for shared app data like logs, Valkey save file and dotenv file (app settings)
- `APP_PORT`: Port for the app container (default is `80`).
- `APP_BASE_URL` : Base URL for exposed links in endpoints like player search and maps listing.
- `TRUSTED_PROXY_CIDRS`: Comma-separated CIDRs of upstream proxies allowed to set `X-Forwarded-For` (e.g. `10.0.0.0/8,172.16.0.0/12`). Empty by default, meaning rate limits key on the TCP peer address. See the warning in the [production section](#-run-for-production).
- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`: PostgreSQL connection settings for persistent storage. `POSTGRES_PASSWORD` has no default and **must** be set in `.env`, docker compose will refuse to start otherwise.

You likely won't need to modify other generic settings, but if you're curious about their functionality, consult the docstrings within the `app/config.py` file for further details.

### Code Quality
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

## 👨‍💻 Technical details

### Computed statistics values

In player career statistics, various conversions are applied for ease of use:
- **Duration values** are converted to **seconds** (integer)
- **Percent values** are represented as **integers**, omitting the percent symbol
- Integer and float string representations are converted to their respective types

### Valkey caching

OverFast API integrates a **Valkey**-based cache system with two main components:
- **API Cache**: This high-level cache associates URIs (cache keys) with a **SWR envelope** — a JSON object containing the response payload alongside metadata (`stored_at`, `staleness_threshold`, `stale_while_revalidate`). Nginx reads this envelope directly to serve `Age` and `Cache-Control: stale-while-revalidate` headers without calling FastAPI when data is stale but within the SWR window.
- **Player Cache**: Stores persistent player profiles. This is backed by **PostgreSQL**, with Valkey used for short-lived negative caching (unknown players).

Below is the current list of TTL values configured for the API cache. The latest values are available on the API homepage.
* Heroes list : 1 day
* Hero specific data : 1 day
* Roles list : 1 day
* Gamemodes list : 1 day
* Maps list : 1 day
* Players career : 1 hour
* Players search : 10 min

## 🐍 Architecture

The codebase follows strict DDD layering — dependencies only flow inward. `domain` has no knowledge of FastAPI, Valkey, or Postgres; it only sees `typing.Protocol` ports, which `adapters` implement.

```mermaid
flowchart TD
    api["api — routers, DI, response models"] --> domain
    api --> adapters
    api --> infrastructure
    adapters["adapters — Blizzard client, Valkey cache, Postgres storage, taskiq"] --> domain
    adapters --> infrastructure
    domain["domain — parsers, services (SWR), ports"] -.->|logger only| infrastructure["infrastructure — logger, singletons, error helpers"]
```

### Request flow (Stale-While-Revalidate)

Every cached response is stored in Valkey as an **SWR envelope** containing the payload and three timestamps: `stored_at`, `staleness_threshold`, and `stale_while_revalidate`. Nginx/OpenResty inspects the envelope on every request:

- **Fresh** (age < `staleness_threshold`): Nginx returns cached data immediately, no App involved.
- **Stale** (age ≥ `staleness_threshold` but < `stale_while_revalidate`): Nginx returns the stale data immediately *and* fires an async enqueue to the background worker to refresh it.
- **Expired / missing**: Nginx forwards to the App, which fetches from Blizzard, stores a new envelope, and returns the response.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Nginx
    participant Valkey
    participant App
    participant Worker
    participant Blizzard

    User->>Nginx: Make an API request
    Nginx->>Valkey: Check API cache (SWR envelope)

    alt Cache hit (fresh or stale SWR window)
        Valkey-->>Nginx: Return cached data (with Age header)
        Nginx-->>User: 200 OK — Cache-Control: stale-while-revalidate set by Nginx
    else Cache miss
        Valkey-->>Nginx: No result
        Nginx->>+App: Forward request
        alt Fresh data in storage
            App->>Valkey: Store fresh SWR envelope
        else Stale data in storage
            App->>Worker: Enqueue background refresh
            App->>Valkey: Store stale SWR envelope (short TTL)
            Note over Worker,Blizzard: Async background refresh
            Worker->>+Blizzard: Fetch updated data
            Blizzard-->>-Worker: Return data
            Worker->>Valkey: Overwrite with fresh SWR envelope
        else No data yet — first request
            App->>+Blizzard: Fetch data
            Blizzard-->>-App: Return data
            App->>App: Parse response
            App->>Valkey: Store fresh SWR envelope
        end
        App-->>-Nginx: Return data
        Nginx-->>User: 200 OK
    end
```

### Player profile flow

Player profiles follow the same SWR logic, with the addition that parsed profile data is persisted in **PostgreSQL**. The worker compares the current `lastUpdated` value from the Blizzard search endpoint before deciding whether to re-parse the HTML.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Nginx
    participant Valkey
    participant App
    participant Worker
    participant PostgreSQL
    participant Blizzard

    User->>Nginx: Make player profile request
    Nginx->>Valkey: Check API cache (SWR envelope)

    alt Cache hit (fresh or stale SWR window)
        Valkey-->>Nginx: Return cached data (with Age header)
        Nginx-->>User: 200 OK — Cache-Control: stale-while-revalidate set by Nginx
    else Cache miss
        Valkey-->>Nginx: No result
        Nginx->>+App: Forward request
        alt Fresh profile in PostgreSQL
            App->>Valkey: Store fresh SWR envelope
        else Profile past half the staleness threshold
            App->>Worker: Enqueue refresh_player_profile
            App->>Valkey: Store stale SWR envelope (short TTL)
            Note over Worker,Blizzard: Async background refresh
            Worker->>+Blizzard: Fetch search data (lastUpdated)
            Blizzard-->>-Worker: Return search data
            Worker->>+PostgreSQL: Load stored profile
            PostgreSQL-->>-Worker: Return stored profile
            alt lastUpdated unchanged
                Worker->>PostgreSQL: Bump updated_at (reuse stored HTML)
            else Profile changed
                Worker->>+Blizzard: Fetch player HTML
                Blizzard-->>-Worker: Return HTML
                Worker->>PostgreSQL: Upsert player profile
            end
            Worker->>Valkey: Evict player API cache keys
        else No profile yet, or profile past the staleness threshold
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
        App-->>-Nginx: Return data
        Nginx-->>User: 200 OK
    end
```

### Background worker

OverFast API runs a separate **taskiq** worker process alongside the FastAPI app:

```shell
# Worker
taskiq worker app.worker:broker
# Scheduler
taskiq scheduler app.worker:scheduler
```

**On-demand tasks** (enqueued via SWR stale hits):
- `refresh_heroes`, `refresh_hero`, `refresh_roles`, `refresh_maps`, `refresh_gamemodes`
- `refresh_player_profile`

**Scheduled cron tasks**:
- `cleanup_stale_players` — daily at 03:00 UTC (removes expired profiles from PostgreSQL)
- `check_new_hero` — daily at 02:00 UTC (detects newly released heroes)

The broker is a custom `ValkeyListBroker` backed by Valkey lists. Deduplication is handled by `ValkeyTaskQueue`, which uses `SET NX` so the same entity (e.g. a player battletag) is never enqueued twice for the same task type.

```mermaid
flowchart LR
    Nginx -->|stale hit| App
    App -->|LPUSH task| ValkeyQueue
    ValkeyQueue -->|BRPOP| Worker
    Worker -->|fetch| Blizzard
    Worker -->|upsert| PostgreSQL
    Worker -->|store envelope| Valkey
```

### Blizzard throttle (TCP Slow Start + AIMD)

The `BlizzardThrottle` component manages a self-adjusting inter-request delay that maximises throughput without triggering Blizzard 403s. **Only the HTTP status code is used as a signal** — response latency is intentionally ignored because player profiles are inherently slow and do not indicate rate limiting.

Throttle state (`throttle:delay`, `throttle:ssthresh`, `throttle:streak`, `throttle:last_403`, `throttle:last_request`) is persisted in Valkey so it survives restarts and is shared between the API and worker processes.

**Two phases:**

| Phase | Condition | Behaviour |
|---|---|---|
| **Slow Start** | `delay > ssthresh` | Halve delay every N consecutive 200s — fast exponential convergence |
| **AIMD** | `delay ≤ ssthresh` | Subtract `delta` (50 ms) every M consecutive 200s — cautious linear probe |
| **Penalty** | Any 403 | Double delay (min `penalty_delay`), set `ssthresh = delay × 2`, reset streak, block recovery for `penalty_duration` s |

```mermaid
stateDiagram-v2
    [*] --> SlowStart : startup / post-penalty
    SlowStart --> SlowStart : 200 (streak < N) — increment streak
    SlowStart --> SlowStart : 200 (streak = N) — halve delay, reset streak
    SlowStart --> AIMD : delay ≤ ssthresh
    AIMD --> AIMD : 200 (streak < M) — increment streak
    AIMD --> AIMD : 200 (streak = M) — delay −= delta, reset streak
    AIMD --> AIMD : delay = min_delay — stay at floor
    SlowStart --> Penalty : 403
    AIMD --> Penalty : 403
    Penalty --> SlowStart : penalty_duration elapsed
    SlowStart --> SlowStart : non-200 — reset streak
    AIMD --> AIMD : non-200 — reset streak
```

## 📊 Monitoring

OverFast API ships an optional observability stack built on **Prometheus** and **Grafana**. When enabled, metrics are collected from two sources: **Nginx/OpenResty** (all requests, including Valkey cache hits) via a Lua module, and **FastAPI middleware** (requests that reach the app — cache misses only). Both sources normalize dynamic path segments (player IDs, hero keys) to prevent cardinality explosion, using matching Python and Lua implementations.

![Grafana dashboard screenshot](static/monitoring/grafana_dashboard.png)

Key metrics tracked include request rates and status code distribution, cache hit/miss ratios, Blizzard upstream call rates, AIMD throttle state, and background task throughput. Auto-provisioned Grafana dashboards cover API usage, API health, Blizzard calls, tasks & rate limiting, and system metrics.

Enable the full stack with a single command:

```shell
just up monitoring=true
```

`GRAFANA_ADMIN_PASSWORD` has no default and **must** be set in `.env`; `just up monitoring`/`make up_monitoring` refuse to start the stack otherwise.

For detailed metric definitions, normalization rules, dashboard descriptions, and troubleshooting, see [app/monitoring/README.md](app/monitoring/README.md).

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
- Watch Over, mobile app by @Backxtar (https://gitlab.backxtar.de/backxtar/watch-over-app)

## 🙏 Credits

All maps screenshots hosted by the API are owned by Blizzard. Sources :
- Blizzard Press Center (https://blizzard.gamespress.com)
- Overwatch Wiki (https://overwatch.fandom.com/wiki/)


## 📝 License

Copyright © 2021-2026 [Valentin PORCHET](https://github.com/TeKrop).

This project is [MIT](https://github.com/TeKrop/overfast-api/blob/master/LICENSE) licensed.
