# Frigate

Simple Frigate setup using Docker Compose.

## Overview

This repository provides a lightweight Frigate-based setup orchestrated with `docker-compose`. Core files:

- `docker-compose.yml` — service definitions and startup
- `config.yml` — primary configuration used by the service

## Prerequisites

- Docker
- Docker Compose

## Quick start

1. Configure `config.yml` to your needs.
2. Start services:

```bash
docker compose pull
docker compose up -d
```

3. Check logs:

```bash
docker compose logs -f
```

## Configuration

Edit `config.yml` in this repo to change service behavior, cameras, and other options.

## Contributing

Contributions and issues are welcome. Open a PR or issue with a clear description and reproduction steps.

## License

See the repository or project owner for licensing details.
