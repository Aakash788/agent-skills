# Dockerfile checklist

Check each Dockerfile. For multi-stage files, the **final stage** is what ships; earlier stages only matter for what gets copied out of them.

## Base image of the final stage

From most to least packages:

| Base | Has shell and package manager | Notes |
| --- | --- | --- |
| `node:24`, `python:3.13`, `ubuntu` | yes | Full OS plus compilers. Hundreds of packages the app never calls. |
| `*-slim` | yes | Same Debian, fewer packages. Still bash, apt, dpkg. |
| `*-alpine` | yes (`sh`, `apk`) | Small, but musl instead of glibc. Native modules and some Python wheels can break. |
| Distroless (`gcr.io/distroless/...`) | no | Runtime only. `:nonroot` tags run as uid 65532. `:debug` tags add busybox, don't ship those. |
| Chainguard (`cgr.dev/chainguard/...`), Docker Hardened Images (`dhi.io/...`) | no, in the runtime variants | Minimal, rebuilt often. Check the tag/variant: some have a `-dev` variant with a shell. |
| `scratch`, `gcr.io/distroless/static` | no | For static binaries (Go with `CGO_ENABLED=0`, Rust with musl). |

What to report:

- Final stage on a full or slim image: suggest a multi-stage build with a distroless or hardened final stage.
- What it can break, say it every time: no shell means no `docker exec ... sh`, no shell scripts as entrypoint, no `curl` health checks, no `apt-get` at runtime. Look for these in the repo before suggesting the switch: `ENTRYPOINT ["sh", ...]`, `*.sh` entrypoints, `HEALTHCHECK ... curl`, code that runs `child_process.exec`, `subprocess(..., shell=True)`, `os.system`. If you find any, mark the fix "check first" and say what has to move (health check into the app, script into the app or an init container).
- If the image is already built, see what's really in it instead of guessing: `trivy image --list-all-pkgs --format json <image>` and look for `bash`, `dash`, `busybox`, `apt`, `apk-tools`, `dpkg`, `curl`, `gcc`.

## Build tools in the final stage

`apt-get install` / `apk add` of `build-essential`, `gcc`, `make`, `python3` (for node-gyp), `git`, `curl`, `wget` in the stage that ships. Move them to the build stage and copy only the result.

## Pinning

- `FROM image:tag` without `@sha256:` means the build can get a different image any day. Suggest `FROM image:tag@sha256:<digest>`, keeping the tag for people to read.
- Get the multi-platform index digest with `docker buildx imagetools inspect <image:tag>` (the top `Digest:`). Not `docker image inspect .Id`: that's a local ID and can't be pulled.
- Pinning without updates means old images forever. Check for Renovate (`renovate.json`) or Dependabot (`.github/dependabot.yml` with `package-ecosystem: docker`). If neither exists, suggest one.
- `:latest` or no tag at all: always report it.

## User

- No `USER` line in the final stage (and no `:nonroot` base) means root. Check with `docker image inspect -f '{{.Config.User}}' <image>` if the image exists (empty means root).
- Suggest a named or numeric non-root user. Numeric (`USER 10001` or `65532`) works with Kubernetes `runAsNonRoot`; a name like `node` is fine in Docker but Kubernetes can't verify it isn't root.
- Can break: writing to paths owned by root, binding ports below 1024.

## Dependencies

- Node: `npm ci --omit=dev` (installs exactly the lockfile, no devDependencies). `npm install` in a Dockerfile can change versions. Same idea for `pnpm install --frozen-lockfile --prod`, `yarn install --immutable`.
- Python: install into a venv in the build stage and copy the venv; `pip install --no-cache-dir -r requirements.txt`. Hashes (`--require-hashes`) if the project already uses them.
- No lockfile copied before the install step: report it.

## Start command

- Exec form (`CMD ["node", "server.js"]`), not shell form (`CMD node server.js`), so the app is PID 1 and gets SIGTERM.
- `npm start` / `yarn start` as the command adds a process that isn't needed and doesn't exist in a distroless image.
- Distroless Node images already have `node` as the entrypoint, so `CMD ["server.js"]`.

## Secrets and what gets copied

- `ENV` or `ARG` with names like `*_KEY`, `*_SECRET`, `*_TOKEN`, `PASSWORD`: values end up in the image config or history (`docker history --no-trunc <image>`). Suggest `RUN --mount=type=secret,id=...` for build-time secrets and runtime env or a secret store for the rest.
- `COPY . .` with no `.dockerignore`, or one that doesn't list `.git`, `.env*`, key files (`*.pem`, `id_rsa*`), `node_modules`. Report each missing entry.
- `ADD https://...`: suggest `curl` in a build stage with a checksum, or `ADD --checksum=sha256:...`.
- Run `trivy image --scanners secret <image>` if Trivy is available (see scanning.md).

## Health check

- `HEALTHCHECK` only works in Docker and Compose; Kubernetes ignores it and uses probes.
- A `curl` health check stops working in a distroless image. Suggest a health endpoint plus a small check built into the app, or probes in Kubernetes.
