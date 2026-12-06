# container-security-audit

Checks how a repo builds, scans, ships and runs containers, and gives you a report before it changes anything.

It's the same list of checks as my Fix It lab [We switched to slim](https://aakash.nullcloud.in/lab/slim-image-cves/) and the post [Image scanning that doesn't flood your team](https://aakash.nullcloud.in/blog/image-scanning-without-the-noise/). In the lab you fix one Dockerfile by hand. This is for doing the same across your real repos, with an agent doing the reading.

## What it checks

- **Dockerfile**: final base image, build tools left in, digest pinning, non-root user, lockfile installs without dev dependencies, start command, secrets, `.dockerignore`.
- **Scanning**: runs Trivy if you have it (fixable CRITICAL/HIGH gate, full scan, secrets, misconfig) and splits findings into fixable now, no fix yet, and ignored. Flags ignore entries that hide fixable CVEs.
- **CI**: scan before push, scan actually fails the job, actions pinned to commit SHAs, OIDC instead of stored registry keys.
- **Registry**: ECR basic vs enhanced scanning and tag immutability, ACR scanning through Defender for Containers, Artifact Registry scanning and leftover Container Registry use. Read-only, and only if your CLI is already logged in.
- **Runtime**: Docker Compose and Kubernetes security settings.

## What it won't do

- Change anything in the first run. You get `container-audit.md` and pick what to apply.
- Push images, change registry or cloud settings, delete anything, or rotate secrets. It writes the command, you run it.
- Make a scan pass by hiding findings.

## Install

Claude Code, for every project:

```bash
mkdir -p ~/.claude/skills
cp -r container-security-audit ~/.claude/skills/
```

Only for one repo: copy it to `.claude/skills/container-security-audit/` in that repo.

Other agents that support [Agent Skills](https://agentskills.io/): copy the folder to `~/.agents/skills/` (or `.agents/skills/` in the repo), or wherever your tool's docs say.

No skills support: use [PROMPT.md](PROMPT.md).

## Use

Ask in plain words:

> Audit the containers in this repo.

or

> Use container-security-audit on the api service only.

Read the report like you'd read a pull request from someone new to the team. Most suggestions will be right. Some will break something only you know about, which is why it asks first.

Trivy makes the report much better. If it's missing, the skill tells you how to install a pinned, checksum-checked version.

## Files

```
container-security-audit/
├── SKILL.md                    what the agent reads first: rules and the three phases
├── PROMPT.md                   same idea, for chat tools without skills
├── references/
│   ├── dockerfile.md
│   ├── scanning.md
│   ├── ci.md
│   ├── registry.md
│   └── runtime.md
└── assets/
    └── report-template.md
```
