# DSNS Umbrel App Store

A community app store for [Umbrel](https://umbrel.com), containing a small
collection of self-hosted apps maintained by DSNS.

## Installation

1. Open your Umbrel dashboard.
2. Go to the **App Store**.
3. Click the **•••** menu in the top-right and select **Community App Stores**.
4. Enter the following URL and click **Add**:

   ```
   https://github.com/dsnsgithub/dsns-umbrel-store
   ```

5. The apps below will now appear in your App Store, ready to install.

## Available Apps

| App | Description |
| --- | --- |
| **Calopoly Server** | The backend service for [calopoly.dsns.dev](https://calopoly.dsns.dev). |
| **Docker Compose Override Applier** | A utility that merges `docker-compose.override.yml` files into their matching `docker-compose.yml` files across all of your installed apps. |
| **V2Ray** | A [V2Ray](https://www.v2fly.org/) (VMESS) proxy/VPN with a web interface for bypassing network restrictions. |

### Notes

- **V2Ray:** When loading your V2Ray config, remember to change the `clientID`
  to a freshly generated UUID (use any UUID generator).

## Repository Structure

Each app lives in its own directory and follows the standard Umbrel app layout:

```
dsns-umbrel-store/
├── umbrel-app-store.yml      # App store metadata (id and name)
├── dsns-calopoly-server/     # Calopoly backend app
├── dsns-merger/              # Docker Compose Override Applier
└── dsns-v2ray/               # V2Ray proxy/VPN app
```

A typical app directory contains:

- `umbrel-app.yml` — the app manifest (name, version, ports, description, etc.)
- `docker-compose.yml` — the services that make up the app
- `app/` — application source code and assets

## Learn More

For details on how community app stores work and how to build your own apps,
see the official
[Umbrel Community App Store documentation](https://github.com/getumbrel/umbrel-community-app-store).
