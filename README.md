# sg-vul-app-catalog-service

Catalog service: a service in the fictional sg-vul-app platform (Sourcegraph demo data).

- Owner: `team-growth`
- Version: 2.7.1

## Build

```
docker build -t catalog-service .
```

## Local development

Use `Dockerfile.dev` (or the devcontainer) for a hot-reload JVM with a debug port on 5005.

## Operations

Helm values live in `deploy/values.yaml`. Page `team-growth` for incidents.
