### Backup

#### local

```shell
docker compose exec --user postgres database \
  pg_dump --column-inserts --on-conflict-do-nothing --section data --table meals --table meals_by_time --username seblm-meals | grep INSERT > backup/insert.sql
```

#### remote

```shell
docker run --env PGPASSWORD=${POSTGRESQL_ADDON_PASSWORD} --rm postgres:15.20 \
  pg_dump --column-inserts --no-subscriptions --on-conflict-do-nothing --section data --table meals --table meals_by_time \
    --db ${POSTGRESQL_ADDON_DB} --host ${POSTGRESQL_ADDON_HOST} --port ${POSTGRESQL_ADDON_PORT} --username ${POSTGRESQL_ADDON_USER} | grep INSERT > backup/insert.sql
```

### Restore

#### local

```shell
cat backup/truncate.sql backup/insert.sql | docker compose exec --no-TTY --user postgres database \
  psql --username seblm-meals
```

#### remote

```shell
cat backup/truncate.sql backup/insert.sql | docker run --env PGPASSWORD=${POSTGRESQL_ADDON_PASSWORD} --interactive --rm postgres:15.20 \
  psql --db ${POSTGRESQL_ADDON_DB} --host ${POSTGRESQL_ADDON_HOST} --port ${POSTGRESQL_ADDON_PORT} --username ${POSTGRESQL_ADDON_USER}
```
