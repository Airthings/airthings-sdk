[![Airthings][logo]](https://www.airthings.com)

# Airthings API SDK for Python

API SDK for Airthings consumer products.

## Prerequisites

- [Python](https://www.python.org/downloads/) 3.10+ (`.python-version` pins 3.14 for development)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Getting started

```bash
uv sync --locked
```

`prek install` at the repository root wires up the git hooks (gitleaks, ruff and ty).

## Available commands

| Command | Description |
|---------|-------------|
| `uv sync --locked` | Install dependencies |
| `uv run ruff format` | Format code |
| `uv run ruff check` | Lint code |
| `uv run ty check` | Type-check code |

The generated `airthings_api_client/` is excluded from ruff and ty.

## Regenerating the API client

The `airthings_api_client/` package is auto-generated from `openapi.yaml` using `openapi-python-client`. Do not edit it manually.

```bash
make generate
```

[logo]: https://upload.wikimedia.org/wikipedia/commons/d/d1/Airthings_logo.svg