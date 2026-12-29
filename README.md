# MothaSync

<p align="center">
  <img width="300" src="./assets/logo.png" alt="MothaSync logo">
</p>

[![Standard Readme Style](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![License](https://img.shields.io/github/license/timo-reymann/MothaSync)](https://github.com/timo-reymann/MothaSync/blob/main/LICENSE)
[![CircleCI](https://circleci.com/gh/timo-reymann/MothaSync.svg?style=shield)](https://app.circleci.com/pipelines/github/timo-reymann/MothaSync)
[![Codecov](https://img.shields.io/codecov/c/github/timo-reymann/MothaSync)](https://app.codecov.io/gh/timo-reymann/MothaSync)
[![GitHub Release](https://img.shields.io/github/v/tag/timo-reymann/MothaSync?label=version)](https://github.com/timo-reymann/MothaSync/releases)
[![Renovate](https://img.shields.io/badge/renovate-enabled-green?logo=renovate)](https://renovatebot.com)

<p align="center">
  A system tray tool that syncs a folder from disk A to disk B.
</p>

## Background

MothaSync gives a focused desktop interface for keeping a folder mirrored between two local drives. No user must operate rclone by hand. This section explains the problem MothaSync solves and where the optional server fits in.

### The problem

One person carries an external drive with important data every day. If that drive fails, the data is gone. One drive is not a backup, so the data needs copies in two more places.

### The setup

The person owns three places for the data:

- Drive A is the working copy. It travels with the person every day.
- Drive B is a hot copy. It stays home and holds a second full copy.
- A NAS takes incremental backups of Drive B to the cloud, for example with Duplicati.

The daily routine is short. The person comes home, plugs both drives into the PC, and lets the client do its work. MothaSync starts the sync on its own once both drives are present. The delta is small, so the sync takes seconds or minutes. The person then unplugs both drives. No technical step and no manual action is needed.

The protection comes from layers. If the travel drive fails, the hot copy on Drive B still holds all data. If Drive B fails too, the NAS and the cloud still hold older generations. Data loss then needs three failures at once.

### The optional server

MothaSync runs in the background by itself. But "it just works" gives no proof. Two faults are possible, and both show in the same place:

- A sync fails for a technical reason, for example a broken drive.
- A person forgets to plug the drives in.

The optional server receives a report on every sync run and serves Prometheus metrics. A failed run appears in the metrics. A missed sync shows up because the last-run timestamp grows old. The metrics go into an existing Prometheus stack, and alerts tell the admin about both faults.

In short: MothaSync is a simple wrapper around rclone. It gives one person a backup flow that works by itself, and the optional server adds the proof that it worked.

The diagram below shows the full flow. It uses the design system colors from [DESIGN.md](DESIGN.md).

```mermaid
---
config:
  layout: elk
  theme: base
  background: "#282727"
  themeVariables:
    primaryColor: "#343232"
    primaryTextColor: "#F1F5F9"
    lineColor: "#494646"
    edgeLabelBackground: "#282727"
    fontFamily: "Open Sans, sans-serif"
---
flowchart TD
    start([MothaSync start]) --> cfg{Drives<br/>configured?}
    cfg -- no --> settings[Settings:<br/>set Drive A and Drive B]
    settings --> wait
    cfg -- yes --> wait{Both drives connected<br/>and writable?}
    wait -- no --> waiting[Waiting:<br/>poll every 2 s]
    waiting --> wait
    wait -- yes --> countdown[Countdown 3 s]
    countdown --> sync[Sync Drive A to Drive B<br/>with rclone]
    sync --> result{Sync result}
    result -- success --> done[Sync complete:<br/>write history]
    result -- failure --> failed[Sync failed:<br/>nothing deleted on Drive B]
    failed --> retry{Retry?}
    retry -- yes --> sync
    retry -- no --> wait
    sync -.-> paused[Paused] -.-> sync
    done -.-> report["Report run to server<br/>(optional)"]
    failed -.-> report
    done --> wait

    classDef card fill:#343232,stroke:#494646,color:#F1F5F9;
    classDef waiting fill:#343232,stroke:#FACC15,color:#F1F5F9,stroke-width:2px;
    classDef sync fill:#343232,stroke:#3B82F6,color:#F1F5F9,stroke-width:2px;
    classDef done fill:#343232,stroke:#10B981,color:#F1F5F9,stroke-width:2px;
    classDef failed fill:#343232,stroke:#EF4444,color:#F1F5F9,stroke-width:2px;
    classDef paused fill:#343232,stroke:#F59E0B,color:#F1F5F9,stroke-width:2px;

    class start,cfg,settings,result,retry,report card;
    class wait,waiting waiting;
    class countdown,sync sync;
    class done done;
    class failed failed;
    class paused paused;
```

## Install

### Requirements

- Windows 10 or later, macOS 12 or later, or a recent 64-bit Linux distribution.
- Two accessible local folders or drives to synchronize.
- `terminal-notifier` on macOS is optional; without it, MothaSync uses the built-in notification fallback.

- Download the archive for your platform from the [GitHub Releases](https://github.com/timo-reymann/MothaSync/releases) page, extract it, and start MothaSync.
- On Windows, start the `MothaSync.exe` bootstrapper from the release instead. The bootstrapper installs 0install on first use and runs the current version from the 0install feed. It adds the app to the start menu.
- Or manage updates through 0install directly:

```bash
0install add MothaSync https://mothasync.timo-reymann.de/mothasync.xml
0install run MothaSync
```

Release archives are available for Windows x64, Linux x64, Linux arm64, macOS Apple Silicon, and macOS Intel. The 0install feed ships the same archives.

The feed is signed by a release key kept next to the feed on `mothasync.timo-reymann.de`. 0install downloads the key automatically. On first run, 0install asks once to trust the key for `mothasync.timo-reymann.de`.

Installs that use the old `timo-reymann.github.io` feed URL keep working. GitHub Pages redirects the old URL to the new domain. 0install asks once to trust the key for the new domain on the next update.

The [homepage](https://mothasync.timo-reymann.de/) lists the downloads and the 0install command. The release pipeline publishes it next to the feed, and `make publish-homepage` publishes it for a single version.

## Usage

Configure Drive A and Drive B in the client, then start a sync from the tray application.

For an end-to-end local test, generate fixtures and point Drive A and Drive B at the two created folders:

```bash
scripts/generate-test-data.sh
# Configure the app with e2e-data/source and e2e-data/destination
```

## Features

- Sync folders through a desktop system tray application.
- Run the same self-contained client on Windows, Linux, and macOS.
- Use the bundled rclone binary for local sync operations.
- Start automatically on user login and synchronize when all drives are connected.
- Report sync runs to an optional server after device enrollment with a shared token.
- Serve Prometheus metrics that show failed runs and syncs that never happened.

## Server (optional)

The server stores sync run reports and serves Prometheus metrics. Clients enroll once with a shared enrollment token, receive their own device token, and send one report per sync run with it.

The image is published on Docker Hub as [`timoreymann/mothasync-server`](https://hub.docker.com/r/timoreymann/mothasync-server) for linux/amd64 and linux/arm64.

### Quick start

The root `docker-compose.yml` is a sample setup. It starts the server and a Prometheus instance that scrapes the metrics port.

```bash
cp .env.example .env
# Set MOTHASYNC_ENROLLMENT_TOKEN in .env to the token you enter in the client
docker compose up -d
```

After the start:

- Server API: `http://localhost:8080`
- Metrics: `http://localhost:9100/metrics`
- Prometheus UI: `http://localhost:9090`

To enroll a client, enter the server URL and the enrollment token in the client settings, press test, and save. The client registers itself and reports each sync run to the server from then on.

### Configuration

The server reads its settings from nested `appsettings.json` keys or environment variables. Environment variables replace each `:` with `__`:

| Setting | Environment variable | Default | Purpose |
|---|---|---|---|
| `Server:EnrollmentToken` | `Server__EnrollmentToken` | *(empty)* | Shared secret for enrollment. Clients get `401` when it is empty. |
| `Server:DatabasePath` | `Server__DatabasePath` | `mothasync-server.db` | SQLite database file. Docker default: `/data/mothasync-server.db`. |
| `Metrics:Enabled` | `Metrics__Enabled` | `true` | Starts the metrics listener. |
| `Metrics:Port` | `Metrics__Port` | `9100` | Port that serves `/metrics`. |

The metrics listener serves only `/metrics`. The API endpoints are not reachable through the metrics port, and `/metrics` is not reachable through the API port.

### Request logging

The server writes one log line per request: HTTP method, path, status code, duration in milliseconds, and the MVC controller and action. Status codes below 400 log at information level, 4xx at warning, 5xx at error. Requests on the metrics port stay silent. The standard .NET logging settings (`Logging__LogLevel__*`, `Logging__Console__FormatterName`) apply, for example `Logging__LogLevel__MothaSync__Server__Logging__RequestLoggingMiddleware=Debug`.

### Metrics

The server serves the default .NET runtime, process and HTTP request metrics, plus these metrics for sync runs:

| Metric | Type | Labels | Purpose |
|---|---|---|---|
| `mothasync_sync_runs_total` | Counter | `device_id`, `hostname`, `status` | Sync runs reported by clients. `status` is one of `running`, `completed`, `failed`, `cancelled`. |
| `mothasync_sync_files_changed_total` | Counter | `device_id`, `hostname` | Files added, updated or deleted. |
| `mothasync_sync_bytes_transferred_total` | Counter | `device_id`, `hostname` | Bytes transferred. |
| `mothasync_sync_run_duration_seconds` | Histogram | `device_id`, `hostname` | Wall-clock time of sync runs. |
| `mothasync_sync_last_run_timestamp_seconds` | Gauge | `device_id`, `hostname` | Unix timestamp of the last reported run. |
| `mothasync_sync_last_run_result` | Gauge | `device_id`, `hostname` | `1` when the last run completed, `0` otherwise. |
| `mothasync_devices_registered_total` | Counter | *(none)* | Devices registered with the server. |

`hostname` is the device name that the client reports at registration. It defaults to the operating system's machine name.

The most useful check is the sync that never happens. The expression below matches each device with no report for two days:

```promql
time() - max by (device_id, hostname) (mothasync_sync_last_run_timestamp_seconds) > 86400 * 2
```

A failed run shows up in the run counter:

```promql
increase(mothasync_sync_runs_total{status="failed"}[7d]) > 0
```

### Grafana dashboard

`packaging/grafana/mothasync-dashboard.json` is a ready-made dashboard. Import it in Grafana (Dashboards > New > Import). It has a Prometheus data source selector and a multi-select `job` variable that defaults to All. The first section shows fleet KPIs and a per-device status table. The ASP.NET Core and .NET runtime sections are collapsed by default.

## Documentation

- [Design documentation](DESIGN.md)
- [Server quick start and metrics](#server-optional)
- [Container image build](#makefile)
- [GitHub Releases](https://github.com/timo-reymann/MothaSync/releases)

## Development

### Requirements

- [.NET SDK 11](https://dotnet.microsoft.com/download/dotnet/11.0)
- [Docker](https://docs.docker.com/get-docker/) when running ORT locally

### Test

```bash
dotnet test
```

### Build

Build the solution with:

```bash
dotnet build
```

Release archives for all supported platforms are created with:

```bash
scripts/build.sh
```

The build output is written to `dist/`. The script downloads the pinned rclone release into the client assets and verifies it against the upstream SHA256 checksum.

### Makefile

A `Makefile` wraps the common tasks. `make help` lists every target. The most used ones:

```bash
make build         # Build the solution
make test          # Run all tests
make build-release # Create the client release archives in dist/
make build-image   # Build and push the multi-arch server container image
make compose-up    # Start the server sample with Prometheus
```

CircleCI builds and pushes the server image for linux/amd64 and linux/arm64 on `main` and on `v*` tags. The job needs a CircleCI context `docker-hub` with the variables `DOCKERHUB_USERNAME` and `DOCKERHUB_ACCESS_TOKEN`.

### Container image

The server image uses the chiseled .NET runtime image, so it runs as a non-root user with no shell. It builds with:

```bash
docker buildx build -t mothasync-server:local -f docker/server.Dockerfile .
```

### Credits

- [rclone](https://rclone.org/) provides the sync engine.
- [Open Sans](https://github.com/googlefonts/opensans) and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) are bundled under the [SIL Open Font License 1.1](https://openfontlicense.org).

### Alternatives

- [rclone](https://rclone.org/) can be used directly from the command line.

## Contributing

I welcome contributions, including bug reports, documentation improvements, fixes, and feature proposals.

Please read the [Contribution Guidelines](CONTRIBUTING.md) before opening an issue or pull request.

## License

MothaSync source code and original project assets are released under the [MIT License](LICENSE).

The bundled Open Sans and JetBrains Mono font files are separate works and remain licensed under [OFL-1.1](https://spdx.org/licenses/OFL-1.1.html). Their license texts are stored next to the font files in `src/MothaSync.Client/Assets/Fonts/` and must be preserved when redistributing them.

The build fetches the [rclone](https://rclone.org/) binary with `scripts/download-rclone.sh` and redistributes it under the [MIT License](https://spdx.org/licenses/MIT.html). The license text is stored next to the binary in `src/MothaSync.Client/Assets/rclone/COPYING` and must be preserved when redistributing them. `packaging/ort/rclone.spdx.yml` declares rclone for the `NOTICE` file.
