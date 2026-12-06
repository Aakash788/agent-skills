# Scanning with Trivy

## If Trivy isn't installed

Don't install it yourself. Tell the user to pick one of these:

- A release from https://github.com/aquasecurity/trivy/releases, a fixed version, checked against the `trivy_<version>_checksums.txt` file from the same release.
- The official image pinned by digest: `docker run --rm aquasec/trivy:<version>@sha256:<digest> ...`. Get the digest with `docker buildx imagetools inspect aquasec/trivy:<version>`.

Avoid the versions from the March 2026 supply chain attack: the v0.69.4 binary and the v0.69.5 / v0.69.6 images on Docker Hub were malicious ([advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)).

## What to run

Ask before building or pulling an image just to scan it. Scanning images that are already local, and scanning files, is fine in the dry run.

```bash
# The gate: what CI should fail on. Fixable CRITICAL and HIGH only.
trivy image --severity CRITICAL,HIGH --ignore-unfixed <image>

# The full picture, as JSON so you can count
trivy image --format json --output trivy-full.json <image>

# Secrets baked into layers
trivy image --scanners secret <image>

# Misconfigurations in Dockerfiles, Kubernetes manifests, Helm charts, Terraform
trivy config .

# Dependencies from lockfiles, before any image exists
trivy fs --scanners vuln .
```

If the repo has `.trivyignore` or `.trivyignore.yaml`, Trivy uses it from the current folder. Run once with it and, for the report, note how many findings it hides (`--show-suppressed` lists them).

## Reading the results

For each image, split findings into three groups and give counts per severity:

1. **Fixable now**: there's a `FixedVersion`. These are the real to-do list.
2. **No fix yet**: status `affected`, `will_not_fix`, `fix_deferred`, `end_of_life`. `--ignore-unfixed` skips these. They're the main reason a smaller base image helps: fewer packages, fewer of these.
3. **Ignored on purpose**: in the ignore file.

Then say where the fixable ones come from:

- **OS packages** (Target is the OS, e.g. `debian 12.x`, Type `debian`/`alpine`): fixed by a newer base image digest or a smaller base.
- **Language packages** (Type `node-pkg`, `python-pkg`, `gobinary`, `jar`, ...): fixed by bumping the dependency. Find which direct dependency pulls it in (`npm ls <pkg>`, `pip show`, `go mod why`) and suggest bumping that, then updating the lockfile.
- Packages under the runtime's own folders (e.g. npm's bundled packages in `/usr/local/lib/node_modules/npm`) come with the base image, not the app. A final image without npm removes them.

Never print a CVE ID, count or version you didn't see in the output.

## Ignore file

Report entries that:

- ignore a CVE that now has a `FixedVersion` (should be fixed, not ignored),
- have no reason (`statement` in `.trivyignore.yaml`, or a comment in `.trivyignore`),
- have no end date (`expired_at` in YAML, `exp:YYYY-MM-DD` in the plain file).

Example of a good entry:

```yaml
vulnerabilities:
  - id: CVE-XXXX-XXXXX
    statement: Only reachable through the admin CLI, which this image doesn't include
    expired_at: 2027-03-01
```
