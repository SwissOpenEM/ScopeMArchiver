# ScopeMArchiver

[![release](https://github.com/SwissOpenEM/ScopeMArchiver/actions/workflows/release.yml/badge.svg)](https://github.com/SwissOpenEM/ScopeMArchiver/actions/workflows/release.yml)

An archiver service that allows uploading dataset and registering it with [SciCat](https://scicatproject.github.io). It is built on
[Prefect.io](prefect.io) to orchestrate the asynchronous jobs (called flows) to archive and retrieve datasets to/from the ETH LTS.

The full setup is containerized and requires a SciCat instance to run correctly.

Refer to the [Github pages](#github-pages) for more details.

## Quick start

Build all the services:

```bash
docker compose --env-file .env.prod --env-file .env.dev build
```

### Deploy Traefik

#### Crowdsec Bouncer Key and Metrics

Crowdsec, a [Traefik plugin](https://plugins.traefik.io/plugins/6335346ca4caa9ddeffda116/crowdsec-bouncer-traefik-plugin) is used to block malicious IPs.

#### Generate the bouncer API key

The Traefik bouncer authenticates to the CrowdSec LAPI with an API key. Generate one from the running CrowdSec container:

```bash
docker compose --env-file .env.prod -f traefik.docker-compose.yml exec crowdsec cscli bouncers add traefik-bouncer
```

Copy the printed key immediately. It is shown only once. Store it in `.secrets/crowdsec_bouncer_key.env`:

```bash
CROWDSEC_BOUNCER_KEY=<key>
```

#### Deploy Traefik with CrowdSec

Traefik will route to containers in different networks for different deployment environments (defined by `-p (dev|prod|qa)`).

```bash
docker compose --env-file .env.prod --env-file .secrets/crowdsec_bouncer_key.env -f traefik.docker-compose.yml up -d
```
  
Services that have no traffic routed through Traefik are setup in a separate network (i.e. `qa_internal`). Others, like API service, share a network with Traefik as well (i.e `qa_traefik_public`)

#### Inspect metrics

Overall agent and bouncer metrics:

```bash
docker compose --env-file .env.prod --env-file .secrets/crowdsec_bouncer_key.env -f traefik.docker-compose.yml exec crowdsec cscli metrics
```

Key sections to check:

- **Bouncers Metrics / Dropped requests:** requests blocked by the bouncer.
- **Local API Bouncers Decisions:** "Empty answers" (no ban for that IP) and "Non-empty answers" (a ban was returned). A rising non-empty count means the bouncer is receiving decisions.
- **Acquisition Metrics:** lines read per log source. Confirms CrowdSec is reading the Traefik access log.

### Deploy QA

```bash
# API server and Prefect
 docker compose --env-file .env.prod --env-file .env.qa -p qa -f archiver-service.docker-compose.yml -f archiver-service.docker-compose.qa.yml up -d

# Workers
 docker compose --env-file .env.prod --env-file .env.qa -p qa -f prefect-worker.docker-compose.yml up -d

```

### Deploy Prod

```bash
 docker compose --env-file .env.prod -p prod -f archiver-service.docker-compose.yml -f archiver-service.docker-compose.prod.yml up -d

 docker compose --env-file .env.prod -p prod -f prefect-worker.docker-compose.yml up -d

```

### Deploy Dev

```bash
# using the 
 docker compose --env-file .env.prod --env-file .env.dev -p dev -f archiver-service.docker-compose.yml -f archiver-service.docker-compose.dev.yml up -d

 docker compose --env-file .env.prod -p dev -f prefect-worker.docker-compose.yml up -d
```

## Deploy Local Flows

For development and debugging, a local process can serve flows, for example by running `python -m archiver.flows`. However, some more configuration is required to fully integration with the other services;
therefore a VS Code launch command `Prefect Flows` can be used in [launch.json](./backend/.vscode/launch.json)). This allows to debug flows locally and the registered flows have a prefix, `DEV_`.

## Github Pages

The latest documentation can be found in the [GitHub Pages](https://swissopenem.github.io/ScopeMArchiver/)

## Building Github Pages

Github pages are built on [mkdocs](https://hub.docker.com/r/squidfunk/mkdocs-material).

Build docker image first:

```bash
docker build . -f docs.Dockerfile -t ghcr.io/swissopenem/scopemarchiver-docs:latest
```

Start development server

```bash
docker run --rm -it -p 8000:8000 -v ${PWD}:/docs ghcr.io/swissopenem/scopemarchiver-docs:latest
```

Build documentation

```bash
docker run --rm -it -p 8000:8000 -v ${PWD}:/docs ghcr.io/swissopenem/scopemarchiver-docs:latest build
```

Deploy documentation to GitHub Pages

```bash
docker run --rm -it -v ~/.ssh:/root/.ssh:ro -v ${PWD}:/docs ghcr.io/swissopenem/scopemarchiver-docs:latest gh-deploy
```
