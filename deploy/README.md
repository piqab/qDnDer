# Deployment

## Release binaries and images

Every `v*` tag triggers `.github/workflows/release.yml`:

- **Binaries** on [GitHub Releases](https://github.com/piqab/qDnDer/releases):
  `qdnder-linux-amd64/arm64`, `qdnder-darwin-amd64/arm64`,
  `qdnder-windows-amd64.exe` + `checksums.txt` (SHA-256).
- **Images** on ghcr.io (linux/amd64 + linux/arm64): `ghcr.io/piqab/qdnder`
  and `ghcr.io/piqab/qdnder-runner`, tags `v<X>`, `<X>` and `latest`.
  Built with the built-in `GITHUB_TOKEN` — no extra secrets.

```bash
# example: install the server binary on a Linux host
V=v0.1.0
curl -fsSL -o qdnder https://github.com/piqab/qDnDer/releases/download/$V/qdnder-linux-amd64
sudo install -m 0755 qdnder /usr/local/bin/qdnder
```

## Docker Compose (single host)

```bash
cd deploy
# 1. Start server + buildkitd first (runner needs the token):
docker compose up -d --build server buildkitd
docker compose logs server          # initial admin password
# 2. Open http://127.0.0.1:8090 → Admin → Settings → copy the runner token.
# 3. Start the runner:
QDNDER_RUNNER_TOKEN=<token> docker compose up -d --build runner
```

PostgreSQL instead of SQLite:

```bash
docker compose --profile postgres up -d postgres
# uncomment QDNDER_DB in docker-compose.yml, then:
docker compose up -d server
```

The UI is bound to `127.0.0.1:8090` — put a TLS reverse proxy in front for
remote access. BuildKit runs rootless (no privileged containers).

## Kubernetes

```bash
kubectl apply -f k8s/server.yaml
kubectl -n qdnder logs deploy/qdnder-server   # initial admin password
# Admin → Settings → runner token, then:
#   edit k8s/runner.yaml → Secret qdnder-runner → token
kubectl apply -f k8s/runner.yaml
```

- `k8s/server.yaml` — Deployment + PVC (SQLite) + Service. For PostgreSQL
  create a secret with the DSN and set `QDNDER_DB` (commented block inside).
- `k8s/runner.yaml` — rootless BuildKit StatefulSet + runner Deployment;
  scale `qdnder-runner` replicas for more parallel builds.
- Images: build and push your own from `deploy/Dockerfile` and
  `deploy/Dockerfile.runner`, then replace `ghcr.io/piqab/qdnder*:0.1.0`.

## Via nkt hub

Ready pipelines in [`nkt/`](nkt/) — hub → Deployments → New pipeline:

- **Compose stack** — paste `nkt/pipeline-compose.yaml` (or pick "qdnder"
  from "Examples ▾" once the example is added to the hub catalog). One stack:
  server + rootless buildkitd + runner on host `ci1`. The hub generates the
  runner token (`QDNDER_RUNNER_TOKEN: generate:hex32`) and passes it to both
  server and runner through the stack `.env` — no manual token copying.
  The server accepts the token from the environment since v0.1.0.
- **Published images (выкладка)** — paste `nkt/pipeline-published.yaml`:
  `action: compose` with `deploy/compose/published/docker-compose.yml` —
  the same stack from the published ghcr.io images (`:latest`), no source
  build. The host comes from the description (`hosts:`), so «Выложить»
  works without a param prompt — unlike `action: script`, which leaves
  `param HOST` unresolved (placeholder "1"). **Replace `ci1` with your hub
  host name.** Docker is installed automatically if missing; the hub
  generates the runner token (`generate:hex32`).
- **Kubernetes** — paste `nkt/pipeline-k8s.yaml`: applies `k8s/server.yaml`
  and `k8s/runner.yaml` to cluster `prod` on `v*` tags. Images come from
  ghcr.io (published by the release workflow). Before the first deploy set
  the runner token in the `qdnder-runner` Secret (see the comment in the
  pipeline file).
- **Host script** — paste `nkt/deploy-host.nkt` into Profiles → Scripts (or
  use the `nkt/pipeline-host.yaml` pipeline, `action: script`). Deploys on a
  host that already exists in the hub (agent online — address and
  credentials are stored there) from the published ghcr.io images — no
  source build: asks for the host name; the hub generates the runner token
  (`generate:hex32`), installs Docker (`docker install`), brings up the stack
  and waits for `/api/health`. Images default to `latest`; edit `set VERSION`
  in the script to pin a release.

  If the hub reports `No such image`, the images aren't on the host and
  weren't pulled. Pre-pull them with the same tag the script uses (default
  `latest`), then re-run:

  ```bash
  sudo docker pull ghcr.io/piqab/qdnder:latest
  sudo docker pull ghcr.io/piqab/qdnder-runner:latest
  sudo docker pull moby/buildkit:v0.21.0-rootless
  ```

  `sudo` is needed when your user is not in the `docker` group; the hub
  agent runs as root and is unaffected.

### Verify it works

The UI binds to `127.0.0.1:8090` on the host — tunnel it:

```bash
ssh -L 8090:127.0.0.1:8090 root@<host-address>
```

1. Admin password is in the server log on first start:
   `docker ps` → `docker logs <server-container> | grep "initial admin"`.
2. Open http://127.0.0.1:8090 and log in (`admin` / the password from the log).
3. Admin → Runners: the runner (named after the host you entered) must be
   **online** — it reached the server and BuildKit is up. Admin → Settings
   shows the runner token and queue.
4. Test build (needs a registry to push to): create a project (repo URL with
   a Dockerfile, image `your-registry/app`, registry credentials) → Build →
   open the build for live logs. No registry handy? Run
   `docker run -d -p 5000:5000 registry:2` on the host and use
   `localhost:5000/app`.

`/api/health` returns `{"ok":true,"version":"0.1.0"}` and the runner is
online → server + BuildKit + runner work end to end.

## Test build via REST API (curl)

When the service is reachable over HTTPS — e.g. an nkt traffic-fly site with
an external DNS name — you can drive a test build from the terminal. Session
cookies are `Secure`: use HTTPS (plain HTTP only works on `localhost`).
Builds always push (`push=true`), so a registry is required — use your own.

```bash
BASE=https://ci.example.com          # your external DNS name
C=/tmp/qdnder.cookies                # cookie jar

# 1. Log in (admin password is in the server log on first start).
curl -fsS -c "$C" -X POST "$BASE/api/login" \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<initial-admin-password>"}'

# 2. Runner must be online.
curl -fsS -b "$C" "$BASE/api/runners"

# 3. Create a project (repo with a Dockerfile + your registry).
#    Example repo: qdnder itself — public, Dockerfile at deploy/Dockerfile
#    (Go multi-stage build, takes a few minutes). Registry: substitute your own.
curl -fsS -b "$C" -X POST "$BASE/api/projects" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "test-build",
    "repo_url": "https://github.com/piqab/qDnDer.git",
    "dockerfile": "deploy/Dockerfile",
    "image": "registry.example.com/test/qdnder",
    "registry_user": "<registry-user>",
    "registry_pass": "<registry-password>"
  }'

# 4. Trigger a build (project name or id; ref defaults to the project branch).
curl -fsS -b "$C" -X POST "$BASE/api/builds" \
  -H 'Content-Type: application/json' \
  -d '{"project":"test-build","ref":"main"}'
# → 201, note the build "id"

# 5. Status, full log, live SSE stream.
B=<build-id>
curl -fsS -b "$C" "$BASE/api/builds/$B"          # status JSON
curl -fsS -b "$C" "$BASE/api/builds/$B/logs"     # plain-text log
curl -N  -b "$C" "$BASE/api/builds/$B/events"    # live log/status (SSE)
```

Success: `status` becomes `success` and `image_tags` lists the pushed image —
verify it in your registry. Cancel a build: `POST /api/builds/<id>/cancel`.
Build statuses: `queued`, `running`, `success`, `failed`, `canceled`.

- Private git repo: add `git_user` / `git_pass` to the project.
- For automation, create an API token (admin) and send
  `Authorization: Bearer <token>` instead of the cookie:
  `curl -fsS -b "$C" -X POST "$BASE/api/tokens" -H 'Content-Type: application/json' -d '{"name":"curl","role":"operator"}'`
  — the raw token is shown exactly once.

## Webhooks

Project → edit → webhook secret. Point your git hosting at:

```
https://ci.example.com/api/webhook/<project-name>
```

Gitea/Forgejo/GitHub: secret = HMAC-SHA256 (content type JSON, push events).
GitLab: secret = the plain token, Push/Tag Push events.

## nkt integration

Push semver tags (`v1.2.3`) to your registry; an nkt hub pipeline with
`registry:` + `registry_poll:` deploys new tags without any hub secrets in
qdnder. The hub plugin in `plugin/qdnder/` adds builds, summary and trigger
operations to the hub — see its README.
