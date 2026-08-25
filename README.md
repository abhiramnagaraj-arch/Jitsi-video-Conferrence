<div align="center">
  <img src="docker-jitsi-meet/images/rediff-logo.png" alt="Rediff Meet" width="180">
  <h1>Rediff Meet</h1>
  <p>A self-hosted, Rediff-branded video conferencing platform powered by Jitsi Meet and Docker.</p>
</div>

## About

Rediff Meet packages the core Jitsi Meet services with custom product naming, metadata, logos, and meeting defaults. The stack runs entirely in Docker Compose and can be used locally or deployed behind a public domain.

### Highlights

- Secure, browser-based video meetings
- No client installation required
- Custom Rediff Meet title, logo, and participant labels
- Required display names before joining a meeting
- Persistent configuration outside the containers
- Optional recording, transcription, whiteboard, monitoring, and analytics stacks
- Support for `amd64` and `arm64` hosts through the upstream Jitsi images

## Architecture

```mermaid
flowchart LR
    U[Web browser] -->|HTTPS| W[Jitsi Web]
    W <-->|XMPP / WebSocket| P[Prosody]
    P <--> F[Jicofo]
    P <--> V[Jitsi Videobridge]
    U <-->|WebRTC media · UDP 10000| V
```

The default deployment starts four services:

| Service | Purpose |
| --- | --- |
| `web` | Jitsi Meet web interface and HTTPS endpoint |
| `prosody` | XMPP signalling server |
| `jicofo` | Conference focus and participant orchestration |
| `jvb` | WebRTC media routing through Jitsi Videobridge |

## Prerequisites

- Docker Engine with the Compose v2 plugin
- OpenSSL, used by the password-generation script
- At least 2 GB RAM for a small test deployment
- For internet-facing deployments: a domain name, a public IP address, and firewall access to TCP `80`/`443` and UDP `10000`

## Quick start

1. Enter the deployment directory:

   ```bash
   cd docker-jitsi-meet
   ```

2. Create the local environment file and generate strong service passwords:

   ```bash
   cp env.example .env
   ./gen-passwords.sh
   ```

3. Create the persistent configuration directories:

   ```bash
   mkdir -p ~/.jitsi-meet-cfg/{web/letsencrypt,transcripts,prosody/config,prosody/prosody-plugins-custom,jicofo,jvb}
   ```

4. Review `.env`. For local use, the defaults expose the application at `https://localhost:8443`. For a server deployment, set at least:

   ```dotenv
   PUBLIC_URL=https://meet.example.com
   TZ=Asia/Kolkata
   JVB_ADVERTISE_IPS=<server-public-ip>
   ```

5. Start the stack:

   ```bash
   docker compose up -d
   ```

6. Check the containers and follow their logs:

   ```bash
   docker compose ps
   docker compose logs -f
   ```

Open `https://localhost:8443` for the default local configuration. A browser certificate warning is expected when using the bundled self-signed certificate.

To stop the services without deleting persistent configuration:

```bash
docker compose down
```

## Configuration

Runtime settings live in `docker-jitsi-meet/.env`. This file is intentionally ignored by Git because it contains service passwords and may contain other secrets.

Common options include:

| Variable | Description | Example/default |
| --- | --- | --- |
| `CONFIG` | Host directory for persistent configuration | `~/.jitsi-meet-cfg` |
| `PUBLIC_URL` | Public URL used by clients | `https://meet.example.com` |
| `HTTP_PORT` | Host HTTP port | `8000` |
| `HTTPS_PORT` | Host HTTPS port | `8443` |
| `TZ` | Container time zone | `UTC` |
| `JVB_ADVERTISE_IPS` | Public/LAN addresses advertised for media | Server IP address |
| `JITSI_IMAGE_VERSION` | Jitsi container image tag | Defaults to `unstable` if unset |
| `ENABLE_AUTH` | Require authentication to create/join rooms | Disabled by default |
| `ENABLE_GUESTS` | Allow guest access when authentication is enabled | Disabled by default |
| `ENABLE_LETSENCRYPT` | Request and renew a public TLS certificate | Disabled by default |

See [`env.example`](docker-jitsi-meet/env.example) for the complete set of options. For repeatable production deployments, set `JITSI_IMAGE_VERSION` to a tested stable release instead of relying on the default `unstable` tag.

## Branding

The web service mounts project assets directly into the upstream Jitsi container, so branding changes do not require rebuilding an image.

| File | Responsibility |
| --- | --- |
| [`custom-interface_config.js`](docker-jitsi-meet/web/rootfs/defaults/custom-interface_config.js) | Product name, participant labels, and watermark settings |
| [`settings-config.js`](docker-jitsi-meet/web/rootfs/defaults/settings-config.js) | Generated Jitsi client defaults |
| [`title.html`](docker-jitsi-meet/web/rootfs/defaults/title.html) | Browser title and social metadata |
| [`head.html`](docker-jitsi-meet/web/rootfs/defaults/head.html) | Custom stylesheet loading |
| [`custom-common.css`](docker-jitsi-meet/web/rootfs/defaults/custom-common.css) | Optional interface styling overrides |
| [`images/`](docker-jitsi-meet/images) | Logo and background artwork |

After changing a mounted branding file, recreate the web container and hard-refresh the browser:

```bash
docker compose up -d --force-recreate web
```

## Optional components

Additional Compose files are included for extended deployments:

- `jibri.yml` — recording and live streaming
- `jigasi.yml` — SIP gateway
- `transcriber.yml` — transcription
- `whiteboard.yml` — collaborative whiteboard
- `etherpad.yml` — shared documents
- `prometheus.yml` and `grafana.yml` — metrics and dashboards
- `log-analyser.yml` — centralized logs
- `rtcstats.yml` — WebRTC statistics

Enable an extension by supplying both Compose files and configuring its corresponding environment variables. For example:

```bash
docker compose -f docker-compose.yml -f whiteboard.yml up -d
```

## Production checklist

- Point the meeting domain's DNS record at the server.
- Set `PUBLIC_URL` and `JVB_ADVERTISE_IPS` correctly.
- Allow TCP `80` and `443`, plus UDP `10000`, through the host and cloud firewalls.
- Enable Let's Encrypt or terminate TLS at a trusted reverse proxy.
- Enable authentication if meeting creation must be restricted.
- Pin a stable `JITSI_IMAGE_VERSION` and test upgrades before rollout.
- Back up the directory configured by `CONFIG`.
- Never commit `.env`, generated credentials, certificates, or configuration backups.

## Troubleshooting

**The page loads, but audio or video does not work**  
Confirm that UDP `10000` reaches the host and that `JVB_ADVERTISE_IPS` contains the address participants use to reach the server.

**A service repeatedly restarts**  
Run `docker compose logs <service>` and verify that `.env` contains the generated `JICOFO_AUTH_PASSWORD` and `JVB_AUTH_PASSWORD` values.

**Branding changes are not visible**  
Recreate the `web` service, then clear the browser cache or perform a hard refresh. When editing CSS, also update the cache-busting query string in `head.html`.

## Upstream and license

This project is based on [docker-jitsi-meet](https://github.com/jitsi/docker-jitsi-meet). Detailed Jitsi deployment and networking documentation is available in the [Jitsi Meet Handbook](https://jitsi.github.io/handbook/docs/devops-guide/devops-guide-docker/).

The source is distributed under the [Apache License 2.0](docker-jitsi-meet/LICENSE). Jitsi names and marks belong to their respective owners; Rediff branding assets may be subject to separate trademark or usage policies.
