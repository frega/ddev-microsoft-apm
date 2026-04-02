[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/frega/ddev-microsoft-apm/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/frega/ddev-microsoft-apm/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/frega/ddev-microsoft-apm)](https://github.com/frega/ddev-microsoft-apm/commits)
[![release](https://img.shields.io/github/v/release/frega/ddev-microsoft-apm)](https://github.com/frega/ddev-microsoft-apm/releases/latest)

# DDEV Microsoft APM

## Overview

This add-on installs [Microsoft APM](https://microsoft.github.io/apm/) into the DDEV web container, making the `apm` CLI available inside your project environment.

## Installation

```bash
ddev add-on get frega/ddev-microsoft-apm
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

```bash
ddev apm --help
ddev apm install
```

| Command | Description |
| ------- | ----------- |
| `ddev apm [args]` | Run Microsoft APM inside the web container |

## Credits

**Contributed and maintained by [@frega](https://github.com/frega)**
