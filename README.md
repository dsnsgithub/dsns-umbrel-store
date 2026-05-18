# dsns-umbrel-store

A community app store for [Umbrel](https://umbrel.com/) containing a handful of self-hosted apps maintained by DSNS.

## Installation

Install under Community App Stores: `https://github.com/dsnsgithub/dsns-umbrel-store`

Make sure to change the `clientID` when loading V2Ray config using a UUID generator.

## Apps

### Calopoly Server
- **ID:** `dsns-calopoly-server`
- **Category:** Development
- **Port:** 4000
- **Use:** Backend server for [calopoly.dsns.dev](https://calopoly.dsns.dev), a web-based Monopoly-style multiplayer game. Install this if you want to self-host the game backend instead of relying on the public instance.
- **Source:** https://github.com/dsnsgithub/calopoly

### Docker Compose Override Applier (dsns-merger)
- **ID:** `dsns-merger`
- **Category:** Utilities
- **Port:** 8080
- **Use:** A utility that walks the Umbrel `app-data` directory and merges any `docker-compose.override.yml` files into their corresponding `docker-compose.yml` files. Useful for persisting custom compose tweaks (extra ports, env vars, volumes) across app updates. Open the web dashboard and click "Apply All Overrides", then restart the affected apps.

### PostHog
- **ID:** `dsns-posthog`
- **Category:** Analytics
- **Port:** 8127
- **Use:** Self-hosted product analytics. Tracks events, funnels, retention, session recordings, feature flags, experiments, and surveys for your own apps and websites. Runs the official PostHog "hobby" stack (Postgres, Redis, ClickHouse, Kafka, Zookeeper, MinIO). The first account created becomes the instance owner.
- **Requirements:** At least 4 GB of free RAM and a few GB of free disk.
- **Source:** https://github.com/PostHog/posthog

### V2Ray
- **ID:** `dsns-v2ray`
- **Category:** Development
- **Ports:** 3000 (web UI), 10086 (VMESS)
- **Use:** Runs a V2Ray proxy server with a VMESS endpoint for bypassing network restrictions. The web interface on port 3000 manages config; clients connect over VMESS on port 10086. Remember to regenerate the `clientID` UUID in the config before exposing it.
- **Source:** https://github.com/v2fly/v2ray-core

### YT-DLP Stream
- **ID:** `dsns-ytdlp`
- **Category:** Media
- **Port:** 8989
- **Use:** Minimal Flask web UI that wraps [yt-dlp](https://github.com/yt-dlp/yt-dlp) and streams video or audio directly to your browser without saving to disk. Paste a URL, pick video or audio, and the content streams as a direct download. Supports YouTube and hundreds of other sites — handy for low-disk setups or quick one-off downloads.
