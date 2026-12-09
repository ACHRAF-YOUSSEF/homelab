# Immich

Immich runs as part of the root Compose stack. The web interface is published
from host loopback `127.0.0.1:2283` to container port `2283`, so it is available
at `http://localhost:2283` on the Docker host. No LAN interface or public route
is configured. Immich's server, Valkey, PostgreSQL, and machine-learning
service use a dedicated Docker network.

## Setup

Set `IMMICH_DB_PASSWORD` to a strong alphanumeric value in the ignored root
`.env` before the first stack start. PostgreSQL requires the value. The image
version defaults to `v3.4.2`, and uploads default to `../immich-data/upload`
relative to `compose/`, which resolves to the ignored `immich-data/upload`
directory at the repository root. Set `IMMICH_UPLOAD_LOCATION` to an absolute
host path to store media elsewhere.

Run Compose from the repository root. Configuration may contain interpolated
secrets, so use quiet validation. To start Immich without starting other
services, target the server. Compose starts its dependencies automatically.

```shell
docker compose config --quiet
docker compose up -d immich-server
```

The standard `docker compose up -d` and the repository's daily update script
also start Immich. Both Immich services that use NVIDIA hardware and Tdarr
reserve GPU access. On a host without NVIDIA support, use targeted startup
commands and leave `immich-server` and `tdarr` out.

## Access and exposure

Open `http://localhost:2283` in a browser on the Docker host. Complete Immich's
initial administrator setup there. The configured host bind is loopback-only,
so other LAN devices cannot connect through the host's LAN address. Do not add
a router forward, public tunnel route, or reverse-proxy route for this port if
you intend to keep Immich local to the host.

You can review the mapping with:

```shell
docker compose ps immich-server
```

Confirm the published host address is `127.0.0.1:2283`. Compose configuration
does not validate host firewall rules or other manually created network routes.

## Moving from the former Tailscale setup

Apply the new Compose configuration and start Immich. If an earlier deployment
created an `immich-tailscale` container, locate it by its Compose service label:

```shell
docker ps -a --filter label=com.docker.compose.service=immich-tailscale --format '{{.Names}}'
```

For each result, inspect the Compose project and service labels before removing
anything. Replace `<old-container-name>` with the exact name returned above:

```shell
docker inspect <old-container-name> --format '{{ index .Config.Labels "com.docker.compose.project" }} {{ index .Config.Labels "com.docker.compose.service" }}'
docker rm -f <old-container-name>
```

Remove only the container whose labels identify the prior Immich project and
the `immich-tailscale` service. This does not remove Compose volumes. If that
sidecar registered a device in a Tailscale account, remove the obsolete device
from the Tailscale admin console as a separate cleanup step. The local Immich
setup no longer uses that account entry or sidecar state.

## GPU settings

The server has Immich's NVENC transcoding configuration and requires NVIDIA GPU
support in Docker. In Immich Administration, enable NVENC for video transcoding.
The machine-learning image uses the CUDA variant and reserves a GPU. Confirm
that the host's Docker runtime exposes the GPU, then inspect service logs and
Immich's hardware acceleration status. Compose validation does not prove that
the host driver, GPU runtime, or encoding capabilities work.

## Storage, backup, and upgrades

PostgreSQL data and the machine-learning model cache use named Docker volumes
`immich_db_data` and `immich_model_cache`. Back up the upload directory and
database. Follow the [Immich backup and restore guide](https://docs.immich.app/administration/backup-and-restore/)
for database-consistent backups and restores. Keep `.env`, media, and database
files out of version control.

When moving only the upload directory, stop `immich-server`, copy the existing
directory including hidden `.immich` markers, and verify the copy before
changing `IMMICH_UPLOAD_LOCATION`. If Compose runs in an integrated WSL distro,
use the absolute path to the destination as seen from that distro.

Changing environment values requires recreating affected containers. Update
Immich with the same Compose files used to start it, and follow the
[upstream upgrade guide](https://docs.immich.app/install/upgrading/).

### Missing storage marker at startup

An `ENOENT` error for `/data/encoded-video/.immich` means Immich could not
find a marker it previously wrote. Inspect the server's `/data` bind mount
from the repository root:

```shell
docker inspect $(docker compose ps -a -q immich-server) --format '{{range .Mounts}}{{println .Destination .Source}}{{end}}'
```

Check that the source is the expected `IMMICH_UPLOAD_LOCATION` and that the host directory
contains the existing Immich data. A missing drive or an empty bind source can
produce the same error as a deleted marker. Restore the original mount before
following the [Immich folder checks guide](https://docs.immich.app/administration/system-integrity/#folder-checks)
for any remaining marker errors.

Once the correct storage is available and the database and Valkey are running,
use the existing project name and Compose files to recreate the server:

```shell
docker compose up -d --no-deps --wait immich-server
```

## Upstream references

- [Immich Docker Compose installation](https://docs.immich.app/install/docker-compose/)
- [Immich environment variables](https://docs.immich.app/install/environment-variables/)
- [Immich NVIDIA transcoding](https://docs.immich.app/features/hardware-transcoding/)
- [Immich machine-learning acceleration](https://docs.immich.app/features/ml-hardware-acceleration/)
