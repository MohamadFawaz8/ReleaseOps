# Verification

Run the following commands in an Ubuntu terminal from the repository root. Use
`docker version` to confirm that the CLI can reach the engine first.

| Check | Command or job | What a pass proves |
| --- | --- | --- |
| Code and dependencies | `bash scripts/check.sh` | Locked dependency setup, Ruff lint and formatting, and the API tests pass. |
| Compose integration | `bash scripts/compose-smoke.sh` | A fresh order reaches completion through Nginx, a retry returns the same order, a changed payload conflicts, orders recover during a Redis outage, and a dump restores into a separate database. |
| Monitoring | `VERIFY_MONITORING=1 bash scripts/compose-smoke.sh` | Prometheus config and rules pass validation, scrape targets answer, Grafana loads the provisioned data source and dashboard, and Alertmanager responds. |
| Image scan | `bash scripts/build.sh` followed by `bash scripts/scan-images.sh` | The API and web images build and pass the HIGH/CRITICAL vulnerability gate with the scanner's current database. |
| Jenkins release | `releaseops-ci` with `DEPLOY_PREVIEW=true` | The agent runs the checks, starts the preview with its own data, and verifies completion of a fresh order through the preview. |

The ReleaseOps CI workflow runs the checks and Jenkins jobs on temporary runners.
Use their logs to confirm results for the specific commit under review. The
Compose smoke script creates a uniquely named test project and removes its test
data at the end. Use free monitoring ports when running the optional monitoring
test alongside other local deployments.

A smoke pass verifies the behavior it exercises. Treat an image scan as evidence
for the scanned image and database at that time. Alert rules and the Alertmanager
API can be healthy even before an alert fires, and local alert routing does not
test delivery to an external contact.
