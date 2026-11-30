# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Aonach's fork (`aonach/docker-magento`) of [markshust/docker-magento](https://github.com/markshust/docker-magento), the Docker Compose dev environment for Magento 2. It isn't an application. It ships a `compose/` template (compose files, `env/*.env` and the `bin/*` helper scripts) that each local `~/dev/<site>/dock-<site>/` stack is installed from, plus upstream's `images/` Dockerfiles. Upstream's README documents every `bin/*` helper.

Remotes: `origin` is the Aonach fork and `upstream` is markshust. The fork exists so that installs don't pull scripts or images straight from upstream (supply-chain protection). Keep it that way.

## Branch model

There's no `master` and no `test` branch. Each PHP/Magento version line is its own long-lived, protected branch (one approving review, no force-push or delete):

| Branch | Live sites | Stack |
|---|---|---|
| `20240502-update-php8.2` (default) | Magento 2.4.7, PHP 8.2 | Elasticsearch 7.17, MariaDB 10.4 |
| `36546506-update-php8.3` | 2.4.7/2.4.8, PHP 8.3 | Elasticsearch 7.17, MariaDB 10.4 |
| `36850584-update-php8.5` | 2.4.9, **PHP 8.4** (the name predates the switch to 8.4 to match live) | OpenSearch 3, MariaDB 11.8, Valkey; based on upstream 53.0.1 |

`upstream-53.0.1` is an untouched copy of upstream and the base of the PR that shows the 2.4.9 line's Aonach delta. Changes to a version line go through a branch cut from that line's branch, with a PR back into it. A new version line should be cut from the matching upstream release, not made by bumping tags on an older branch (upstream 53.x changed the FPM socket and nginx routing, so old nginx and new PHP images don't mix).

Each branch's `lib/template`, `lib/onelinesetup` and `compose/bin/update` must point at **that same branch of the fork**, never at markshust. Update all three when a branch is created or renamed.

## Aonach delta over upstream

Keep it small so upstream merges stay easy:

- `./src` and `./wordpress` are bind-mounted into `/var/www` (some sites run WordPress alongside Magento).
- `extra_hosts: host.docker.internal:host-gateway` is enabled for Xdebug on Linux.
- **Every image is pinned as `tag@sha256:digest`**, because Docker Hub tags like `magento-php:8.2-fpm` and `mariadb:10.4` get re-pushed. Bumping an image means choosing a new digest on purpose. Get it with `docker images --digests` after pulling, or from the registry, and use the multi-arch index digest. On the 2.4.9 branch, also update the `magento 2.4.9` row of `compose/lib/versions.tsv`: `bin/detect-versions` generates `compose.versions.yaml` from it on download/setup, and that file overrides `compose.yaml`.
- **No `~/.ssh` mounts.** `bin/fixowns` with no argument runs `chown -R app:app /var/www/`, which follows bind mounts and re-owned the host's `~/.ssh` files to the container's uid 1000, breaking host `git push`. Composer doesn't need SSH: every site uses `preferred-install: dist` with tokens in `~/.composer/auth.json`. If a site ever needs git-over-SSH in the container, forward the SSH agent socket in that site's `compose.override.yaml`, mounted **outside `/var/www`** so `fixowns` can't reach it. Don't mount a key.
- Search engine swaps (Elasticsearch vs OpenSearch) go in both `compose.yaml` and `compose.healthcheck.yaml`, and `bin/setup` passes the host from the matching env file.

## How the template works

- `bin/docker-compose` merges `compose.yaml` + `compose.healthcheck.yaml` + `compose.dev.yaml` (only the first two with `--no-dev`), plus `compose.versions.yaml` and `compose.override.yaml` when present on newer branches. `compose.dev-linux.yaml` and `compose.dev-ssh.yaml` are alternatives a project copies over `compose.dev.yaml`.
- Most helpers wrap `bin/docker-compose exec phpfpm ...`: `bin/cli` (TTY), `bin/clinotty` (no TTY, for scripts), `bin/root`, `bin/magento`, `bin/composer`. Scripts call each other by relative path, so they assume the project root is the working directory.
- `bin/start` parses `compose.dev.yaml` with an inline YAML parser to check host-mounted files exist, then ends in a foreground `cache-clean --watch`. To restart a stack non-interactively, use `bin/docker-compose up -d --remove-orphans --force-recreate`.
- `compose/Makefile` forwards `make <cmd>` to `bin/<cmd>`. A new `bin/` script needs a help line and target there.
- The compose project name is the stack's folder name. Two `dock-<name>` folders with the same name share containers and volumes.

## Checks

There's no test suite. CI runs ShellCheck over `compose/bin` (`.github/workflows/shellcheck.yml`). Locally:

```bash
cd compose && shellcheck -x -e SC2181 -P bin -P env bin/*
mkdir -p src wordpress && docker compose -f compose.yaml -f compose.healthcheck.yaml -f compose.dev.yaml config -q; rmdir src wordpress
```

The `build-*.yml` workflows are manual and push to upstream's `markoshust/*` Docker Hub repos. Aonach doesn't build its own images, so leave `images/` and those workflows alone unless asked.
