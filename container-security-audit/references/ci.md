# CI checklist

Look at every pipeline that builds or pushes an image.

## The scan gate

- Is there a scan at all? If not, suggest one between build and push.
- Order: **build, scan, push**. A scan after the push means a failing image is already in the registry and can be deployed.
- Does it fail the job? Report any of these:
  - `exit-code: 0` / `--exit-code 0`, or no exit code (Trivy and trivy-action default to 0)
  - `continue-on-error: true` on the scan step (GitHub Actions), `allow_failure: true` (GitLab)
  - `|| true` after the scan command
- What does it fail on? Suggest `CRITICAL,HIGH` with ignore-unfixed. Failing on every severity, including findings with no fix, is how teams end up turning the scan off.

GitHub Actions example:

```yaml
- name: Scan
  uses: aquasecurity/trivy-action@<full commit sha> # vX.Y.Z
  with:
    image-ref: ${{ env.IMAGE }}
    severity: CRITICAL,HIGH
    ignore-unfixed: true
    exit-code: "1"
```

Plain CLI (GitLab, Jenkins, anything): `trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$IMAGE"`.

## Pinning third party actions

- `uses: owner/action@v1` or `@main` can change under you. A tag can be moved to any commit. In March 2026 almost every `aquasecurity/trivy-action` tag was moved to a commit that stole CI secrets ([Aqua's write-up](https://www.aquasec.com/blog/trivy-supply-chain-attack/)).
- Suggest pinning to the full 40 character commit SHA with the version in a comment. Get the SHA from the release page, or `git ls-remote https://github.com/<owner>/<action> refs/tags/<tag>` (for annotated tags, use the `^{}` line).
- Highest priority: actions that run in jobs with secrets, cloud credentials or `id-token: write`. Actions from `actions/*` are lower risk but still worth pinning.
- Pinned without updates means stuck. Suggest Dependabot with `package-ecosystem: github-actions` (it updates SHAs and the version comment) or Renovate.
- If the repo used a version of trivy-action, setup-trivy or Trivy from the March 2026 incident during that window, put it in "Commands for you to run": rotate the secrets that job could read and check the cloud audit logs for that time. Don't do it yourself.

## Credentials to the registry

- Stored long-lived keys (`AWS_ACCESS_KEY_ID`, service account JSON keys, ACR admin user passwords) in CI secrets: suggest OIDC instead.
  - AWS: `aws-actions/configure-aws-credentials` with `role-to-assume`, and `permissions: id-token: write`.
  - Azure: `azure/login` with a federated credential.
  - Google Cloud: `google-github-actions/auth` with Workload Identity Federation.
- Workflow `permissions:` not set, or `write-all`: suggest the least the job needs (`contents: read`, `id-token: write` for OIDC, `packages: write` only to push to GHCR).

## Tags

- Pushing only `:latest`: suggest the commit SHA as the tag (and deploy by digest), so you always know what's running.
