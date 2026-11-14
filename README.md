# executor-selfhost

Vuk's self-hosted Executor, deployed by xCloud from this repo (Docker Compose mode, host port 4400).

- Data (database, apps, keys) lives in the Docker volume `executor-data`. Never delete it.
- Upgrade: change the image tag in docker-compose.yml, push, then redeploy in xCloud. Back up the volume first.
