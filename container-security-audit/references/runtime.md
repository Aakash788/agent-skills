# Runtime checklist

A clean image can still run with too much power. Check how it runs.

## Docker Compose

For each service:

| Check | Report when | Suggest | Can break |
| --- | --- | --- | --- |
| Root filesystem | no `read_only: true` | `read_only: true` plus `tmpfs:` for paths the app writes (`/tmp`) | App writes to its own folder, caches, uploads: find them first |
| Capabilities | no `cap_drop: [ALL]` | drop ALL, `cap_add:` only what's needed (e.g. `NET_BIND_SERVICE` for ports below 1024 as non-root) | Apps that change owners or bind low ports |
| Privilege escalation | no `security_opt: ["no-new-privileges:true"]` | add it | setuid binaries (rare in app images) |
| `privileged: true` | always | remove; find what it was added for | the thing it was added for |
| Docker socket | `/var/run/docker.sock` mounted | remove, or a socket proxy with only the API calls needed | tools that manage containers (reverse proxies, CI runners) |
| Host namespaces | `network_mode: host`, `pid: host`, `ipc: host` | remove unless there's a reason | host level tools |
| User | no `user:` and the image runs as root | fix in the Dockerfile, or `user: "10001:10001"` | file permissions on volumes |
| Limits | no memory/CPU limits | `mem_limit` / `cpus` or `deploy.resources.limits` | the app if the limit is too low |
| Ports | `"8080:8080"` on a service that sits behind a proxy on the same host | `"127.0.0.1:8080:8080"` or no ports, use the shared network | direct access you might be using |
| Image | `:latest` or no digest | tag plus digest, same as the Dockerfile | nothing |

## Kubernetes

For each Deployment, StatefulSet, DaemonSet, Job, CronJob (or Helm template / Kustomize output):

Pod `securityContext`:

```yaml
securityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
```

Container `securityContext`:

```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

Also report:

- `privileged: true`, `hostNetwork`, `hostPID`, `hostIPC`, `hostPath` volumes.
- `runAsNonRoot: true` with an image whose `USER` is a name, not a number: the kubelet can't verify it and the pod won't start. Suggest a numeric `USER` or `runAsUser`.
- No `resources.requests` / `limits`.
- `automountServiceAccountToken` not set to `false` for pods that don't call the Kubernetes API.
- Images by tag only, or `imagePullPolicy: Always` used as a workaround for `:latest`.
- Namespaces without Pod Security Admission labels. Suggest `pod-security.kubernetes.io/enforce: restricted` (start with `warn` and `audit` to see what breaks).

`trivy config .` checks most of these on manifests and Helm charts; use its output as evidence and add what it doesn't cover.
