[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/frega/ddev-microsoft-apm/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/frega/ddev-microsoft-apm/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/frega/ddev-microsoft-apm)](https://github.com/frega/ddev-microsoft-apm/commits)
[![release](https://img.shields.io/github/v/release/frega/ddev-microsoft-apm)](https://github.com/frega/ddev-microsoft-apm/releases/latest)

# DDEV Microsoft Apm

## Overview

This add-on integrates Microsoft Apm into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get frega/ddev-microsoft-apm
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev describe` | View service status and used ports for Microsoft Apm |
| `ddev logs -s microsoft-apm` | Check Microsoft Apm logs |

## Advanced Customization

To change the Docker image:

```bash
ddev dotenv set .ddev/.env.microsoft-apm --microsoft-apm-docker-image="ddev/ddev-utilities:latest"
ddev add-on get frega/ddev-microsoft-apm
ddev restart
```

Make sure to commit the `.ddev/.env.microsoft-apm` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `MICROSOFT_APM_DOCKER_IMAGE` | `--microsoft-apm-docker-image` | `ddev/ddev-utilities:latest` |

## Credits

**Contributed and maintained by [@frega](https://github.com/frega)**
