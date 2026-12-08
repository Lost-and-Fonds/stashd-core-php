# Stashd PHP reference

This branch maintains the Tempest application as a behavioural reference. The
commands below are for this PHP checkout. See the
[repository transition notice](https://github.com/Lost-and-Fonds/docs/blob/main/repository-transition.md)
for the state of the Rust promotion and guidance for existing PHP installations.

## Local Vault browser

Open the existing Tempest application through Lerd to browse canonical Items,
select historical revisions and download their exact preserved Asset bytes.
See [launch instructions, limitations and running screenshots](docs/vault-browser/README.md).

Stashd's database-backed features require PostgreSQL 18 or later and PHP's
`pdo_pgsql` extension. For existing installations, see the
[PostgreSQL upgrade and rollback guide](docs/development/postgresql-18.md).

Filesystem Input/Broadcast configuration and manual Input discovery are available through the CLI; see
[setup, safety rules and milestone limits](docs/filesystem-round-trip.md).

## Tests

Run tests through the repository wrapper, which selects the Lerd or CI runtime
and uses four parallel Pest workers by default:

```sh
./bin/test.sh
./bin/test.sh tests/Acceptance/RecordsAndArchives
```

Set `STASHD_TEST_PROCESSES` to change the worker count. Use `1` for sequential
Pest execution:

```sh
STASHD_TEST_PROCESSES=1 ./bin/test.sh tests/Acceptance/RecordsAndArchives
```
