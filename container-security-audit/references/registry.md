# Registry checklist

CI scans an image once, when it's built. New CVEs come out every week for images that are already running. The registry can rescan them. These checks need cloud access: run only read commands, and only if the user's CLI is already logged in. Otherwise list them under "Not checked" with the command.

Never change these settings yourself. Put the command under "Commands for you to run".

## Amazon ECR

Read:

```bash
aws ecr get-registry-scanning-configuration
aws ecr describe-repositories \
  --query 'repositories[].{name:repositoryName,tags:imageTagMutability,scanOnPush:imageScanningConfiguration.scanOnPush}'
```

What to report:

- **Basic scanning** looks at OS packages only, on push or when started by hand. It won't see npm, pip or Go findings.
- **Enhanced scanning** runs through Amazon Inspector: OS and language packages, and with `CONTINUOUS_SCAN` it rechecks images when a new CVE is published. It's billed by Inspector, so mention the cost. Switching between basic and enhanced drops the old scan results.
- Tag mutability `MUTABLE`: the same tag can point to a different image tomorrow. Suggest `IMMUTABLE` and deploying by commit SHA tags or digests.

For the user to run (example):

```bash
aws ecr put-registry-scanning-configuration --scan-type ENHANCED \
  --rules '[{"scanFrequency":"CONTINUOUS_SCAN","repositoryFilters":[{"filter":"*","filterType":"WILDCARD"}]}]'
aws ecr put-image-tag-mutability --repository-name <repo> --image-tag-mutability IMMUTABLE
```

## Azure Container Registry

Image scanning for ACR is part of Microsoft Defender for Containers (Defender for Cloud). It scans images when they're pushed, through the plan's registry access extension.

Read:

```bash
az security pricing show --name Containers
```

`pricingTier: Standard` means the Containers plan is on. Then check that the registry access / vulnerability assessment extension is enabled in the plan settings; if you can't tell from the output, say so and point the user to Defender for Cloud > Environment settings. Mention the plan costs money.

The older "Defender for Container Registries" plan is deprecated. If it shows up, say so.

## Google Artifact Registry

Container Registry (`gcr.io/<your-project>`) is shut down: writes stopped on 18 March 2025, reads on 3 June 2025. Report any image references or pipelines still pushing to a project's own `gcr.io` / `*.gcr.io`. Google's public images like `gcr.io/distroless/*` still work, they're served from Artifact Registry now.

Read:

```bash
gcloud services list --enabled --filter="name:containerscanning.googleapis.com"
gcloud artifacts repositories list
gcloud artifacts docker images list <LOCATION>-docker.pkg.dev/<PROJECT>/<REPO> --show-occurrences
```

If the Container Scanning API isn't enabled, new images aren't scanned. Mention the per-image cost. Scan results older than 90 days without updates get archived and only show up through the API.

## Any registry

- Old images with critical findings still in the registry can be deployed by mistake. Suggest a lifecycle / cleanup policy, but never one that could delete a tag that's running. Flag that as "check first".
