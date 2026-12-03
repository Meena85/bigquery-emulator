# BigQuery Emulator Runbook

```env
# @env-file .env.local

QUARKUS_BANNER_ENABLED=false
```

## Start quarkus server

Start quarkus server in 'dev' mode

```sh id=start
./mvnw quarkus:dev
```

## Build

Maven clean and package (skip tests)

```sh id=build
./mvnw clean package -DskipTests
```

## Podman Build

Build podman image called 'localhost/bigquery-emulator:native'

```sh id=podman requires=podman
podman build -t localhost/bigquery-emulator:native .
```

## Native Start

Start the native executable in /target

```sh id=native
./target/bigquery-emulator-1.0-SNAPSHOT-runner
```