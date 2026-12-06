# Container security audit: prompt version

For AI tools that don't support skills. Paste everything below the line into the chat, then paste or attach your Dockerfiles, `.dockerignore`, compose files, Kubernetes manifests, CI files and, if you have it, Trivy output (`trivy image --format json <image>`).

The skill version (`SKILL.md` plus `references/`) has the full checklists. This is the short form.

---

Review how my project builds, scans, ships and runs containers, like a careful senior engineer. Don't rewrite my files yet. First give me a report, then I'll tell you which fixes to apply.

Rules:
- Only report what you can see in what I gave you. Name the file and line. Don't invent CVE IDs, counts or versions.
- Never suggest hiding findings to make a scan pass (exit code 0, continue-on-error, `|| true`, ignoring CVEs that have a fix).
- For each fix, say what it can break and how sure you are (high, medium, check first). If you can't tell whether the app needs something at runtime (a shell, curl), say "check first".
- Things I must do myself (registry settings, rotating secrets): give me the command, don't assume it's done.

Check:
1. Dockerfile: final stage base image (full, slim, alpine, distroless/hardened), build tools in the final stage, `FROM` pinned by digest, non-root `USER` (numeric for Kubernetes), dependencies installed from the lockfile without dev dependencies, exec form start command not via npm/yarn, secrets in ENV/ARG, `.dockerignore` covering `.git`, `.env*`, keys.
2. Scan results (if given): split into fixable now / no fix yet / ignored. Fixable ones: OS package (new base or smaller base) or language package (bump the direct dependency, update the lockfile). Ignore entries need a reason and an end date, and none for CVEs that have a fix.
3. CI: build, scan, push in that order; scan fails the job on fixable CRITICAL and HIGH (`--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`); third party actions pinned to a full commit SHA; OIDC to the registry instead of stored keys; minimal `permissions`.
4. Registry: ECR basic vs enhanced (Inspector, continuous) scanning and tag immutability; ACR scanning through Defender for Containers; Google Artifact Registry with the Container Scanning API, and no pushes to the old Container Registry (`gcr.io/<project>`, shut down in 2025).
5. Runtime: Compose (`read_only`, `cap_drop: [ALL]`, `no-new-privileges`, no `privileged`, no docker socket, limits) and Kubernetes (`runAsNonRoot`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem`, drop ALL capabilities, seccomp `RuntimeDefault`, resources, no host namespaces or hostPath).

Report format: a short summary with the top three fixes, then one table per area with columns Finding | Where | Why it matters | Suggested change | Can break | Confidence, then "Commands for you to run" and "Not checked".
