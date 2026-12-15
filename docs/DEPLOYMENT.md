# Deployment

## 1. Prepare Windows and Ubuntu

1. Install [VS Code](https://code.visualstudio.com/download), its Microsoft WSL
   extension and [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/).
   This personal project uses no paid cloud subscription.
2. On Windows, install WSL/Ubuntu if absent with `wsl --install -d Ubuntu-22.04`
   from an administrator PowerShell, restart if requested, then create a personal
   Ubuntu user. Do not reinstall an existing distribution.
3. Start Docker Desktop. Under Settings → General select the WSL 2 engine. Under
   Resources → WSL Integration enable **Ubuntu-22.04**, then Apply & restart.
4. In VS Code select **WSL: Connect to WSL using Distro** → Ubuntu-22.04. Open the
   repository folder. In its Ubuntu terminal confirm:

   ```bash
   whoami
   cat /etc/os-release
   docker version
   docker compose version
   ```

   Docker must show a Server section. Run the commands below in the Ubuntu shell.
5. Clone if necessary using `git clone https://github.com/MohamadFawaz8/ReleaseOps.git`
   and enter the resulting directory. A Linux-home checkout improves I/O compared
   with `/mnt/c`; the existing Windows-mounted checkout also works.
6. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) using its
   official standalone installer, reopen the terminal and run `uv --version`.
   The project uses uv 0.13.5 and Python 3.14.9; `uv python install` reads the
   project's Python selection. Leave Ubuntu's system Python in place.

## 2. Start the application

From the repository root:

```bash
bash scripts/local-secrets.sh
uv python install
bash scripts/check.sh
bash scripts/build.sh
docker compose up -d --wait
docker compose ps -a
docker compose exec -T -e BASE_URL=http://web:8080 api python - < scripts/smoke.py
```

Stop at the first error and inspect it before continuing. `local-secrets.sh`
creates `.env` with random credentials and refuses to overwrite an existing file.
Do not publish `.env` or resolved Compose output containing passwords. The schema
initializer should exit 0; the long-running services should be up.

Open [the application](http://127.0.0.1:8080). PostgreSQL and Redis are internal
services with no host-published ports. `docker compose down` retains data.
Use `docker compose logs --tail=80 SERVICE` for startup problems.

## 3. Add monitoring

```bash
docker compose --profile monitoring up -d
docker compose --profile monitoring ps
```

- [Prometheus targets](http://127.0.0.1:9090/targets): API and worker should be up.
- [Grafana](http://127.0.0.1:3000): use `GRAFANA_ADMIN_USER` and the generated
  `GRAFANA_ADMIN_PASSWORD` from the ignored `.env`. Open the ReleaseOps dashboard.
- [Alertmanager](http://127.0.0.1:9093): local groups; no external notifications.

Run `bash scripts/recovery-check.sh` to exercise worker/database recovery. See the
[operations runbook](OPERATIONS.md) for backups and failure diagnosis.

## 4. Use GitHub Actions

The workflow runs for pushes to `main`, pull requests targeting `main`, and a
manual dispatch. A feature branch needs a pull request to trigger its PR checks.
Open Actions → ReleaseOps CI → run → checks to inspect each command.

The `checks` job installs locked dependencies, runs Ruff and pytest, and builds a
disposable Compose stack. It verifies order completion, Redis outage recovery,
database restore, and monitoring, then scans both runtime images for HIGH and
CRITICAL vulnerabilities. The `jenkins` job separately starts a controller, agent,
and Docker engine on its runner and exercises the preview release. Both jobs
clean up their temporary resources. The preview on your computer is released
through your local Jenkins job.

## 5. Start local Jenkins

Allow disk space and memory for the controller, agent, Docker engine, and caches.

```bash
bash scripts/jenkins-setup.sh
cat .secrets/jenkins-admin-password
```

Open [Jenkins](http://127.0.0.1:8081), sign in as `releaseops` with that local
password. Wait for `releaseops-agent` to be online, open `releaseops-ci`, then
**Build with Parameters**. Leave `DEPLOY_PREVIEW` false for verification, or select
it to deploy to [the preview](http://127.0.0.1:8083). The initial job definition
already registers this parameter before the first build.

The controller schedules jobs with zero executors. Its agent runs checks/builds
against explicitly mounted source. This is a trusted local-workspace job, not an
untrusted public-PR runner or automatic webhook integration. Restart the controller
after changing Jenkinsfile so its initialized job definition updates. The isolated
privileged Docker engine uses mutual TLS on an internal network; neither the host
socket nor the Docker API is published.

For management commands load the local credential into the Ubuntu shell first:

```bash
export JENKINS_ADMIN_PASSWORD="$(cat .secrets/jenkins-admin-password)"
docker compose -f compose.jenkins.yaml logs --tail=80 jenkins agent engine
docker compose -f compose.jenkins.yaml down
unset JENKINS_ADMIN_PASSWORD
```

Stopping preserves Jenkins and preview data. Deleting this project's volumes
deletes its job/build records, preview database and Docker cache.
