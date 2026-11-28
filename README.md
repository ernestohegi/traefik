# Traefik for Docker Compose

Traefik v3 routes requests from a single Docker host to applications in separate Compose projects. It discovers opted-in containers through the Docker provider, terminates TLS using Let's Encrypt certificates, and forwards requests over a shared Docker network named `web`.

## How traffic flows

The two applications below are examples. The hostnames are placeholders, and the backend ports illustrate two different application configurations.

```mermaid
flowchart TD
    Client["Browser or metrics scraper"]
    HTTP["Traefik web · host port 80"]
    HTTPS["Traefik websecure · host port 443"]
    Redirect["App HTTP routers · redirect to HTTPS"]
    Auth["Basic Auth"]
    Admin["Traefik dashboard, API, and metrics"]

    subgraph Web["Shared Docker network · web"]
        AppA["App A · internal port 3000"]
        AppB["App B · internal port 80"]
    end

    Client --> HTTP
    Client --> HTTPS
    HTTP -->|"Matching app hostname"| Redirect
    Redirect -.->|"Client retries over HTTPS"| HTTPS
    HTTPS -->|"app-a.example.com"| AppA
    HTTPS -->|"app-b.example.com"| AppB
    HTTPS -->|"TRAEFIK_HOST"| Auth
    Auth --> Admin
```

```mermaid
flowchart LR
    Docker["Docker daemon"] -->|"Container labels and events"| Proxy["Traefik"]
    Proxy -->|"DNS-01 challenge TXT records"| DNS["Cloudflare DNS"]
    Proxy <-->|"ACME issuance and renewal"| CA["Let's Encrypt"]
    Proxy -->|"Persist certificate state"| State[("/letsencrypt/acme.json")]
    Proxy -->|"Write JSON logs"| Logs[("/var/log/traefik")]
```

## Set up Traefik

1. Install Docker with the Compose plugin. Make sure ports 80 and 443 are available on the host.
2. Point the dashboard and application hostnames at the deployment host. Create a Cloudflare API token with DNS edit and zone read permissions scoped to the zones used for certificate issuance.
3. Create the shared network once and copy the environment template.

   ```sh
   docker network create web
   cp .env.example .env
   chmod 600 .env
   ```

4. Fill in `.env` with the following values. Use the [password generation steps](#generate-a-dashboard-and-metrics-password) to set the credentials.

   | Variable | Value |
   | --- | --- |
   | `TRAEFIK_HOST` | Dashboard hostname, such as `traefik.example.com` |
   | `ADMIN_USER` | Dashboard and metrics username |
   | `ADMIN_PASSWORD` | Bcrypt password hash, enclosed in single quotes in `.env` |
   | `CF_DNS_API_TOKEN` | Cloudflare DNS API token |
   | `MY_EMAIL` | Email address for ACME registration. Add this variable to `.env`. |

5. Validate and start the Compose project, then open `https://<TRAEFIK_HOST>/dashboard/`. Keep the trailing slash.

   ```sh
   docker compose config --quiet
   docker compose up -d
   docker compose ps
   ```

## Generate a dashboard and metrics password

On Debian or Ubuntu, install `htpasswd` and generate a bcrypt hash. Replace `admin` with your chosen username. The command prompts for the password.

```sh
sudo apt-get install apache2-utils
htpasswd -nB admin
```

The output has the form `admin:$2y$...`. Put the username before the colon in `ADMIN_USER` and the complete hash after the colon in `ADMIN_PASSWORD`.

```dotenv
ADMIN_USER=admin
ADMIN_PASSWORD='$2y$...'
```

Replace the placeholder with the generated hash. Compose treats single-quoted `.env` values literally, so copy the dollar signs as printed. Use the original password when signing in to the dashboard or scraping the authenticated HTTPS metrics endpoint.

## Add an application

Run the application's Compose project on the same Docker daemon. Attach it to the external `web` network, enable discovery with `traefik.enable=true`, and set its hostname and internal listening port. This example assumes the application listens on port 3000 inside its container.

```yaml
services:
  app:
    image: your-app-image:tag
    networks:
      - web
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.app-a.rule=Host(`app-a.example.com`)"
      - "traefik.http.routers.app-a.entrypoints=websecure"
      - "traefik.http.routers.app-a.tls=true"
      - "traefik.http.routers.app-a.tls.certresolver=myresolver"
      - "traefik.http.routers.app-a.service=app-a"
      - "traefik.http.services.app-a.loadbalancer.server.port=3000"
      - "traefik.http.routers.app-a-http.rule=Host(`app-a.example.com`)"
      - "traefik.http.routers.app-a-http.entrypoints=web"
      - "traefik.http.routers.app-a-http.service=app-a"
      - "traefik.http.routers.app-a-http.middlewares=redirect-to-https"

networks:
  web:
    external: true
```

Use unique router and service names for each application. Traefik connects directly to the container over `web`, so the application can omit a host port mapping. If labels contain variables such as `${APP_HOST}`, supply them through the shell, a Compose `.env` file, or `--env-file`. The service-level `env_file` supplies variables to the container.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| HTTP returns 404 | The checked-in global `HostRegexp` rule uses [Traefik v2 syntax](https://doc.traefik.io/traefik/migration/v2-to-v3-details/) and does not match ordinary hostnames under the v3 default. The app-specific HTTP router in the example supplies the redirect for its hostname. |
| HTTPS returns 404 | Check the request hostname against the router rule, confirm `traefik.enable=true`, and check that hostname variables were available to Compose. |
| HTTPS returns 502 or 504 | Confirm Traefik and the app are both attached to `web`, and that the backend port matches the app's listening port. |
| Traefik serves its default certificate | Check ACME errors in `/var/log/traefik/traefik.log`, Cloudflare token scope, and whether Traefik can write to `/letsencrypt`. |
| Dashboard returns 401 | Check the username and the bcrypt hash in `.env`, including its dollar signs. The HTTPS `/metrics` route uses the same credentials. |

Traefik writes access logs to `/var/log/traefik/access.log` on the host. Both logs and the ACME state persist across container replacements through bind mounts.
