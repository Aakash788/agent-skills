# Container audit: <repo name>

Date: <date> | Checked by: <agent> using container-security-audit | Mode: dry run, nothing changed

## Summary

- Images checked: <n> (<list>)
- Fixable CRITICAL / HIGH findings: <n> / <n> (Trivy <version>, or "not scanned")
- Top three to fix first:
  1. <one line>
  2. <one line>
  3. <one line>

## <image or Dockerfile path>

Scan: <total> findings, <fixable> with a fix. CRITICAL <n>, HIGH <n>, MEDIUM <n>, LOW <n>. <n> hidden by the ignore file.

| Finding | Where | Why it matters | Suggested change | Can break | Confidence |
| --- | --- | --- | --- | --- | --- |
| | `Dockerfile:1` | | | | high / medium / check first |

## CI

| Finding | Where | Why it matters | Suggested change | Can break | Confidence |
| --- | --- | --- | --- | --- | --- |

## Registry

| Finding | Where | Why it matters | Suggested change | Can break | Confidence |
| --- | --- | --- | --- | --- | --- |

## Runtime

| Finding | Where | Why it matters | Suggested change | Can break | Confidence |
| --- | --- | --- | --- | --- | --- |

## Commands for you to run

Things this audit doesn't do on its own (registry settings, secret rotation):

```bash
# <what it does>
<command>
```

## Not checked

- <what, and why: no Trivy, no cloud login, image not built, ...>

## After the fixes

<filled in after phase 3: before and after counts>
