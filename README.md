# Uptime Kuma

See https://github.com/louislam/uptime-kuma

This repository runs Uptime Kuma behind nginx and Traefik. It is the uptime
monitor on the `obs` host `srvitkuptime01`.

## Services

| Service | Image | Purpose |
| --- | --- | --- |
| `kuma` | `louislam/uptime-kuma:${KUMA_VERSION:-1}` | Uptime Kuma on port 3001 (not published) |
| `nginx` | `nginx/nginx-unprivileged:alpine` | Reverse proxy on port 8080. It sends all requests to `kuma:3001`. |

- Kuma stores its data in `.docker/data`. Git ignores the content of this directory.
- Back up `.docker/data` to keep the monitors and the history.
- Traefik sends traffic to the `nginx` container through the external `frontend` network.

This diagram shows the request path on the server.

```mermaid
flowchart LR
    B[Browser] -->|http, entrypoint web| T[Traefik]
    T -->|redirect-to-https| B
    B -->|https, entrypoint websecure| T
    T -->|network frontend| N["nginx :8080"]
    N -->|network app| K["kuma :3001"]
    K --- D[(".docker/data")]
```

## Compose files

| File | Use | Domain variable |
| --- | --- | --- |
| `docker-compose.yml` | Local development. It publishes the `nginx` port. | `COMPOSE_DOMAIN` |
| `docker-compose.server.yml` | Server. It sets `restart: unless-stopped` and redirects HTTP to HTTPS. | `COMPOSE_SERVER_DOMAIN` |

Both files also use `COMPOSE_PROJECT_NAME` and the optional `KUMA_VERSION`.
Set `KUMA_VERSION` to pin the Kuma image tag. The default is `1`.

## Server install

1. Make sure that Traefik runs and that the `frontend` network exists.
2. Clone this repository on the server.
3. Set `COMPOSE_PROJECT_NAME` and `COMPOSE_SERVER_DOMAIN` in the `.env` file.
4. Start the stack:

   ```shell
   docker compose -f docker-compose.server.yml up -d
   ```

Open the domain in a browser. Create the admin user on the first visit.

## Update

This diagram shows the install and update steps.

```mermaid
flowchart TD
    A[Set domain in .env] --> B["docker compose -f docker-compose.server.yml up -d"]
    B --> C[Stack runs]
    C -->|new Kuma version| D["docker compose ... pull"]
    D --> E["docker compose ... up -d"]
    E --> C
```

```shell
docker compose -f docker-compose.server.yml pull
docker compose -f docker-compose.server.yml up -d
```

## Notes

- The Ansible repository `devops_server_setup` does not install this stack. Install it by hand.
- The `nginx` proxy configuration is in `.docker/templates/default.conf.template`.
  The template has no WebSocket headers. If the Kuma dashboard does not load
  live data, add `Upgrade` and `Connection` headers to the `location /` block.
- `docker-compose.server.yml` mounts the repository root into the `nginx` container.
  The `.env` file is in the repository root.
