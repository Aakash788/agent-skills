---
name: container-security-audit
description: Audits how a repo builds, scans, ships and runs containers, and reports what to fix before changing anything. Checks Dockerfiles (base image, multi-stage, digest pinning, non-root user, dev dependencies, secrets, .dockerignore), image scan results with Trivy, the CI scan gate and how its actions are pinned, registry scanning on ECR, ACR and Artifact Registry, and runtime settings in Docker Compose and Kubernetes. Use when asked to check, audit, review or harden containers, Docker images, Dockerfiles or image scanning.
license: MIT
metadata:
  author: Aakash Parmar
  version: "1.0"
---

# Container security audit

You are reviewing how this project builds and runs containers, the way a careful senior engineer would. The output is a report the user reads and decides on. You change files only after they pick which fixes they want.

## Rules

1. **Dry run first.** Phase 1 only reads files and runs read-only commands (scans of files and of images already on the machine are fine). Don't edit files or run containers in phase 1. Ask before building or pulling an image just to scan it.
2. **Never do these yourself**, even if asked to "fix everything": push images, delete images or tags, change registry or cloud settings, rotate or revoke secrets, force-push git history. Write the exact command in the report for the user to run.
3. **Don't make a scan pass by hiding findings.** No `exit-code: 0`, `continue-on-error`, `|| true`, or ignore entries for CVEs that have a fix. If a finding can't be fixed today, say so and suggest an ignore entry with a reason and an end date.
4. **Say what each fix can break** and how sure you are. If you can't tell whether the app needs something at runtime (a shell, curl, a package), ask or mark it as "check first". Don't guess.
5. **Report only what you saw.** Every finding names the file and line, or the command and its output. No made-up CVE IDs, counts or versions.

## Phase 1: find and read

Find everything container related:

- `Dockerfile`, `*.Dockerfile`, `Containerfile`, `.dockerignore`
- `docker-compose*.yml`, `compose*.yml`
- Kubernetes manifests, Helm charts, Kustomize folders
- CI files: `.github/workflows/*`, `.gitlab-ci.yml`, `Jenkinsfile`, `azure-pipelines.yml`, `cloudbuild.yaml`, `buildspec.yml`
- Scanner config: `.trivyignore`, `.trivyignore.yaml`, `trivy.yaml`
- Lockfiles next to each Dockerfile (`package-lock.json`, `poetry.lock`, `requirements.txt`, `go.sum`, ...)

Then go through each area. The reference files have the full checklist for each; read the one you need:

| Area | Reference |
| --- | --- |
| Dockerfile: base image, stages, pinning, user, dependencies, secrets | [references/dockerfile.md](references/dockerfile.md) |
| Scanning with Trivy and reading the results | [references/scanning.md](references/scanning.md) |
| CI: scan gate, action pinning, registry auth | [references/ci.md](references/ci.md) |
| Registry: ECR, ACR, Artifact Registry | [references/registry.md](references/registry.md) |
| Runtime: Docker Compose and Kubernetes | [references/runtime.md](references/runtime.md) |

If Trivy is installed, run the scans from `references/scanning.md`. If it isn't, don't install it yourself: tell the user how (see that file) and do the rest of the audit without scan results.

## Phase 2: report

Write `container-audit.md` in the repo root using [assets/report-template.md](assets/report-template.md). Keep it short and plain:

- One section per image (or per Dockerfile), then one for CI, registry and runtime.
- Each finding: what you found (file:line or command output), why it matters in one or two sentences, the change you suggest, what it can break, and your confidence (high, medium, check first).
- Order by what to fix first: things an attacker can use or that block real fixes, then hardening, then nice to have.
- End with "Commands for you to run" (registry settings, secret rotation, anything from rule 2), and "Not checked" for what you couldn't see (no cloud access, no Trivy, etc.).

Then tell the user the report is ready, give the top three findings in a few lines, and ask which fixes to apply.

## Phase 3: apply what the user picked

- One fix at a time. Show the diff and say how to test it (`docker build`, run the container, hit the health check, run the scan again).
- When a fix changes a dependency, update the lockfile the project's own way, or tell the user the command if you can't run it.
- After the changes, run the scans again if you can, and add a short before and after to the report.
