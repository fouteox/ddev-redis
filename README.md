[![tests](https://github.com/fouteox/ddev-redis/actions/workflows/tests.yml/badge.svg)](https://github.com/fouteox/ddev-redis/actions/workflows/tests.yml) ![project is maintained](https://img.shields.io/maintenance/yes/2025.svg)

* [Introduction](#introduction)
* [Installation](#installation)

## Introduction

This repository allows you to quickly install [Redis](https://redis.io/) into a [DDEV](https://ddev.readthedocs.io) project using the instructions below.

## Installation

For DDEV v1.23.5 or above run

```sh
ddev add-on get fouteox/ddev-redis
```

Then restart your project

```sh
ddev restart
```

## Explanation

This Redis recipe for [DDEV](https://ddev.readthedocs.io) installs a [`.ddev/docker-compose.redis.yaml`](docker-compose.redis.yaml) using the `redis` Docker image.

## Interacting with Redis

* To reach the Redis CLI interface, run `ddev redis-cli` to begin a session. You can also run Redis CLI commands directly on the command-line, e.g., `ddev redis-cli INFO`.

**Contributed and maintained by [fouteox](https://github.com/fouteox)**
