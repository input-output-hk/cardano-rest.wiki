Docker builds of [cardano-explorer-api](https://hub.docker.com/repository/docker/inputoutput/cardano-explorer-api) and [cardano-submit-api](https://hub.docker.com/repository/docker/inputoutput/cardano-submit-api) are available on Docker Hub.

The [docker-compose.yaml](./docker-compose.yml) in this repo provides a working reference, and can be used as-is with the addition of database configuration files created, or used as a starting point to manage the stack of Cardano services.

## Required config files
**./config/pgpass**

[PostgreSQL Documentation](https://www.postgresql.org/docs/current/libpq-pgpass.html)
```
postgres:5432:cexplorer:postgres:a-secret-password
```
and `chmod 0600 ./config/pgpass`

**./config/secrets/postgres_db**
```
cexplorer
```
**./config/secrets/postgres_password**
```
a-secret-password
```
**./config/secrets/postgres_user**
```
postgres
```
## Run
```
NETWORK=testnet docker-compose up
```
## Stop
```
docker-compose down
```
or if wishing to remove data volumes
```
docker-compose down -v
```
## Building the Docker image locally

Ensure that you have Nix installed and the IOHK binary cache enabled
([instructions](https://github.com/input-output-hk/iohk-nix/blob/master/docs/nix.md)).

Then run these commands from the `cardano-rest` git repo:

```
docker load -i $(nix-build -A dockerImages.submitApi --no-out-link)
docker load -i $(nix-build -A dockerImages.explorerApi --no-out-link)
```

If you have no local changes, the build should be downloaded from
the [IOHK binary cache](https://hydra.iohk.io/jobset/Cardano/cardano-rest)
then loaded into the local Docker registry.
