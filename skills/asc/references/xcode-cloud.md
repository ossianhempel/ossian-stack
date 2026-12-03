# asc Xcode Cloud

Use this reference to find, start, watch, and diagnose Xcode Cloud build runs, and to check Apple service health before blaming the code.

## Find the workflow and its runs

```bash
asc xcode-cloud products --app "APP_ID" --output table
asc xcode-cloud workflows --app "APP_ID" --output table
asc xcode-cloud build-runs --workflow-id "WORKFLOW_ID" --sort -number --limit 10 --output table
asc xcode-cloud build-runs view --id "BUILD_RUN_ID"
asc xcode-cloud build-runs builds --run-id "BUILD_RUN_ID"
```

- `build-runs` lists oldest first unless you pass `--sort -number`. If you list without it, add `--paginate` and sort by `createdDate` yourself before calling anything "latest".
- A build run ID is a UUID. It is not the run number shown in Xcode, the commit SHA, or the App Store Connect build ID. `status`, `doctor`, `actions`, and `issues` all take the run UUID.

## Diagnose a run

```bash
asc xcode-cloud status --run-id "BUILD_RUN_ID"
asc xcode-cloud doctor --run-id "BUILD_RUN_ID" --output table
asc xcode-cloud doctor --run-id "BUILD_RUN_ID" --wait --save-logs ./xcode-cloud-logs
asc xcode-cloud actions --run-id "BUILD_RUN_ID" --output table
asc xcode-cloud issues list --run-id "BUILD_RUN_ID"
```

`doctor` combines status, actions, issues, and artifacts, and reads failed-action log bundles. A failed build is report data, so `doctor` still exits 0. Read the report, not the exit code.

## Start a run

Starting a run spends compute minutes and may upload a build. Confirm scope first.

```bash
asc xcode-cloud run --app "APP_ID" --workflow "Release" --branch "main" --wait --doctor
asc xcode-cloud run --workflow-id "WORKFLOW_ID" --git-reference-id "REF_ID"
asc xcode-cloud run --source-run-id "BUILD_RUN_ID" --clean
```

`--wait --doctor` returns the doctor report when the run ends.

## Apple service health and quota

```bash
asc system-status --service "Xcode Cloud,App Store Connect,TestFlight" --output table
asc system-status --issues-only
asc web xcode-cloud usage summary --output table
asc web xcode-cloud settings next-build-number show --product-id "PRODUCT_ID"
```

`system-status` reads Apple's public status feed and needs no auth. The `asc web` commands need a web session (`asc web auth login`).

## Troubleshooting

### Runs cancel within seconds, with no actions

Symptom: new runs show CANCELED about 5 seconds after creation with zero actions, a manual `asc xcode-cloud run` returns HTTP 500, and `asc system-status` shows every service operational. Xcode Cloud is refusing to start runs for this team or product. It is not a code or workflow-script failure, because nothing ran. Check App Store Connect > Xcode Cloud > Usage (or `asc web xcode-cloud usage summary`) before changing code. The root cause is not confirmed, so report what you observed and do not name a cause. While it lasts, use the local upload fallback in [xcode-build.md](xcode-build.md).

### Local build number collides with a CI run

Xcode Cloud derives build numbers from its run number. A local upload needs an explicit build number: pick one above the latest Xcode Cloud run number (`asc xcode-cloud build-runs --workflow-id "WORKFLOW_ID" --sort -number --limit 1`) and above `asc builds next-build-number`. Expect the CI run that later reaches that number to fail its upload as a duplicate; rerun it once, or raise the next Xcode Cloud build number in App Store Connect.
