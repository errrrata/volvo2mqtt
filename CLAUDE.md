# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

volvo2mqtt is a bridge that polls the Volvo Connected Vehicle / Energy / Location REST APIs and republishes the data to an MQTT broker using Home Assistant's MQTT Discovery convention, so that newer AAOS Volvo cars appear as devices/entities in Home Assistant. It runs as a long-lived process, either as a standalone Docker container or as a Home Assistant Add-On.

All application code lives in `src/`. The repo root holds packaging only (root `Dockerfile` + `docker-compose.yml` for standalone Docker; `src/Dockerfile`, `src/config.yaml`, `src/build.yaml`, `src/run.sh`, `src/apparmor.txt` for the HA Add-On).

## Running locally for development

There is no test suite, linter, or build step — this is a plain Python 3.9 app run directly.

```bash
pip install -r requirements.txt
cd src
# Provide config via src/settings.dev.json (gitignored) or CONF_* env vars, then:
python -u main.py
```

Standalone Docker (builds from repo root, runs an mqtt broker alongside):

```bash
docker compose up --build      # uses .env (copy from .env.dist)
```

`main.py` is the entrypoint and defines the entire startup sequence in order:
`setup_logging → validate_settings → set_tz → set_mqtt_settings → connect (MQTT) → authorize (Volvo OTP/token) → update_loop (blocks forever)`.

## Configuration

Config is loaded by `config.py` via **Dynaconf** from, in order: `settings.json`, `/data/options.json` (written by the HA supervisor), `settings.dev.json` (for local dev). Environment variables with the `CONF_` prefix override file values (e.g. `CONF_updateInterval`, `CONF_volvoData='@json {...}'`). The full option list is documented in `README.md`.

Key settings: `updateInterval` (seconds, min 60 enforced in `validate_settings`), `babelLocale` (drives locale formatting and metric→imperial conversion), `volvoData.vccapikey` (string or list, **max 3** keys), `volvoData.vin` (string, list, or empty to auto-discover all cars on the account), and `mqtt`.

When `IS_HA_ADDON` is set (by `run.sh`), MQTT credentials are auto-injected from the HA `mqtt` service via `MQTTHOST/PORT/USER/PASS` env vars (see `set_mqtt_settings`), and the token/log files are written under `/addons/volvo2mqtt/` instead of the working directory.

## Architecture

Three core modules under `src/`, plus `config.py`/`const.py`:

- **`volvo.py`** — Everything that talks to Volvo. Owns OAuth (OTP login + refresh token), the shared `requests.Session`, the list of `vins`, per-vin `supported_endpoints`, VCC-API-key rotation, and all API response parsing. Module-level globals (`session`, `vins`, `supported_endpoints`, `cached_requests`, `token_expires_at`, `backend_status`) hold the live state.
- **`mqtt.py`** — Everything that talks to MQTT/Home Assistant. Owns the `mqtt_client`, publishes HA discovery configs + entity states, and handles inbound command messages (lock/unlock, climate, force-update, update-interval, schedules) in `on_message`. Also holds assumed/optimistic state globals (`assumed_climate_state`, `climate_timer`, `engine_status`, `active_schedules`).
- **`util.py`** — Cross-cutting helpers: logging setup (with `SensitiveDataFilter` that redacts VIN/location/API-key patterns when `debug` is on), timezone (`TZ` global, set once), Dynaconf-independent unit conversion, token-file path resolution, and `keys_exists` (used pervasively for safe nested-dict access on API responses).

`volvo.py` and `mqtt.py` import each other (circular by design) and coordinate through these module globals rather than passing state around. `const.py` imports `settings` at module load, so unit selection in `supported_entities` is baked in from config at import time.

### Entity model (the central abstraction)

`const.py:supported_entities` is the single source of truth: a list of dicts, each describing one HA entity (`name`, `domain`, `id`, `icon`, optional `device_class`/`unit`/`state_class`, and the `url` of the Volvo endpoint that feeds it). To add a sensor you typically: (1) add an entry here, (2) add a parsing branch keyed by `id` in `volvo.py:parse_api_data`, and possibly (3) add an entry to `const.py:icon_states` for dynamic icons.

At startup `check_supported_endpoints` probes every entity's endpoint per-vin and keeps only the ones that return data, building `supported_endpoints[vin]`. `create_ha_devices` (in `update_loop`) then publishes a discovery config for each, and `update_car_data` publishes states each cycle.

### Request caching & key rotation

`api_call` is the single choke point for Volvo requests. Endpoints that bundle many values (recharge, windows, doors, tyres, statistics, diagnostics, fuel, warnings) go through `cached_request`, which caches the raw response per `vin+url` and only refetches when older than `updateInterval` (or on force/key-change). On a 403 "Out of call volume quota", it calls `change_vcc_api_key` to rotate to the next non-extended key; `get_vcc_api_keys` blocks (10-min retry loop, publishing offline) if no key is currently usable.

### Threading

The MQTT client runs its own loop thread (`loop_start`). The main thread runs `update_loop`. Additional short-lived `Thread`s/`Timer`s are spawned for: lock/unlock (with `check_lock_status` polling), climate start/stop (with a `check_engine_status` watcher and a 30-min auto-off `Timer`), scheduled climate timers, and the hourly `backend_status_loop`. Optimistic state (e.g. `assumed_climate_state`, `LOCKING`/`UNLOCKING`) is pushed to HA immediately, then reconciled by these poller threads.

### OTP authentication flow

First-time login has no token file, so `authorize` runs the OTP flow against `volvoid.eu.volvocars.com`. `send_otp` creates an HA `text.volvo_otp` entity and blocks (up to `otp_max_loops` × 5s) waiting for the user to publish the emailed code to the `volvoAAOS2mqtt/otp_code` MQTT topic (received in `mqtt.py:on_message`). On success a `.token` file is written and subsequent restarts use the refresh token instead.

## Versioning & release

The version lives in **two** places that must be kept in sync: `src/const.py:VERSION` (e.g. `"v1.13.5"`) and `src/config.yaml:version` (e.g. `1.13.5`). `src/CHANGELOG.md` is the HA Add-On changelog. The multi-arch Docker image is built and pushed to `ghcr.io` by `.github/workflows/build_image.yml`, triggered on GitHub **release** creation.
