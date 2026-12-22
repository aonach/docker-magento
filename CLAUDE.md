# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Aonach's fork (`aonach/docker-magento`) of [markshust/docker-magento](https://github.com/markshust/docker-magento), the Docker Compose dev environment for Magento 2. It isn't an application. It ships a `compose/` template (compose files, `env/*.env`, `bin/*` helpers, `lib/versions.*`) that each local `~/dev/<site>/dock-<site>/` stack is installed from, plus upstream's `images/` Dockerfiles. Upstream's README documents every `bin/*` helper.

Stacks are built by **[`aonach/aonach-docker-setup`](https://github.com/aonach/aonach-docker-setup)'s `setup2.sh`**, run from a site repo's root. It fetches this fork's `lib/template` from `main`, then adds site-specific pieces from the site's `docker-resources/`: `env.php`, `nginx.conf.sample`, the database, and an optional `compose.override.yaml`. Changes here that affect setup (script names, mounts, nginx, search) need checking against `setup2.sh`.

Remotes: `origin` is the fork and `upstream` is markshust. **The fork exists for supply-chain protection.** Nothing should fetch scripts from upstream or pull an image by a tag that can be re-pushed.

## This repository is public

**Never name a client, a client's site or store, a domain, or a person** in anything that reaches this repo: files, commit messages, branch names, PR titles and descriptions, and review or issue comments. Describe the case instead ("a 2.4.7 site that runs OpenSearch live", "a site whose composer.json is renamed"). Commit messages can't be rewritten without a force-push, and GitHub keeps every edit of a PR description in a public history, so get it right first time. Site-specific detail belongs in the private `aonach/aonach-docker-setup` repo, or in the site's own repo.

## Branches

- `main` is the single branch for every Magento version. It's upstream's release (currently 53.2.0) plus the Aonach delta below. Work goes on a branch cut from `main` with a PR back into it. There's no `test` branch.
- The old per-PHP branches (`master`, `20240502-update-php8.2`, `36546506-update-php8.3`, `36850584-update-php8.5`) were deleted once every local stack had moved to `main`. Don't recreate per-version branches: a new Magento or PHP version is a row in `compose/lib/versions.tsv`.
- **Pulling in a new upstream release:** `git fetch upstream --tags`, branch from `main`, `git merge <tag>`, then re-check the delta: image pins in `compose*.yaml` and `compose/lib/image-digests.tsv`, the Aonach rows in `versions.tsv`, and anything upstream changed in the scripts listed below. Merge, don't rebase.

## Aonach delta over upstream

Keep it small and marked with `Aonach:` comments so upstream merges stay easy.

- **Mounts:** `./src` and `./wordpress` are bind-mounted into `/var/www` (in real stacks both are symlinks to the site repo's `../src` and `../wordpress`). `~/.ssh` is never mounted: every site uses `preferred-install: dist` with tokens in `~/.composer/auth.json`. If a site ever needs git-over-SSH in the container, forward the SSH agent socket in its `compose.override.yaml`, mounted outside `/var/www`.
- **`bin/fixowns`** (no argument) re-owns everything under `/var/www` except the host-home mounts `.composer` and `.ssh`. Upstream's recursive chown re-owned those host files to the container's uid 1000 and broke host ssh/git.
- **Image pinning:** every image is `tag@sha256:<multi-arch index digest>`, in `compose*.yaml` and in `compose/lib/image-digests.tsv` (which `bin/detect-versions` appends to generated pins). To bump an image, pull or inspect the new tag, take its index digest (`docker images --digests`, or the registry's `Docker-Content-Digest`), update both places, and test.
- **Versions** (`compose/lib/versions.tsv`): the 2.4.7/2.4.8/2.4.9 rows match the live fleet: PHP 8.2/8.3/8.4, Elasticsearch 7.17 for 2.4.7/2.4.8, OpenSearch 3 for 2.4.9, MariaDB 11.8. `bin/download`/`bin/setup`/`bin/detect-versions` write `compose.versions.yaml` from the matching row. `compose.yaml` defaults are the 2.4.7 row.
- **Per-site exceptions** go in the stack's `compose.override.yaml`, which wins over `compose.versions.yaml` (e.g. a 2.4.7 site on PHP 8.3 overrides `phpfpm` and `phpfpm-xdebug`; an OpenSearch site overrides `opensearch`). Use pinned refs there too.
- **Search:** one service named `opensearch` runs either Elasticsearch or OpenSearch. The search column of `versions.tsv` takes a full image ref when it contains a `/`. The service has the network alias `elasticsearch`, so sites configured with either hostname work, and `bin/setup-install` detects the engine (`elasticsearch7`/`elasticsearch8`/`opensearch`).
- **MariaDB:** the `db` service sets `MARIADB_AUTO_UPGRADE=1` so an existing 10.4 volume upgrades in place, plus `MYSQL_HOST=localhost`. Without the latter, the entrypoint's upgrade client reads `MYSQL_HOST=db` from `env/db.env`, tries TCP against a server with networking off, and the container won't start.
- **nginx fallback upstream** `fastcgi_backend` (`template/nginx/fastcgi-backend.conf`), described under "How the template works" below.
- **`bin/setup-nginx`** edits `nginx.conf.sample` inside the phpfpm container when it's running, because a host-side write fails once `src` is uid-1000 owned. Before the stack is up (as `setup2.sh` calls it), it edits on the host with `sed -i.bak`, which keeps the file mode. It fails loudly if the line isn't there afterwards.
- **`bin/update-repo-db`** (Aonach) dumps the local database into `../docker-resources/database.tar.gz` for committing. It used to be embedded in `setup2.sh`.
- **Runtime downloads are pinned with checksums:** `bin/install-php-extensions` and `bin/n98-magerun2` (version plus sha256), and `bin/cache-clean` (exact `mage-os/magento-cache-clean` version). Choose releases at least two weeks old when bumping.
- `lib/template`, `lib/onelinesetup`, `compose/bin/update` and the README install commands point at this fork's `main`.
- Upstream's image-build workflows, Claude workflow, `.claude/` release skill and `FUNDING.yml` are removed. The ShellCheck workflow's actions are pinned to commit SHAs. Aonach uses upstream's published images and doesn't build its own.

## How the template works

- `bin/docker-compose` merges `compose.yaml` + `compose.healthcheck.yaml` + `compose.dev.yaml` (only the first two with `--no-dev`), then `compose.versions.yaml` and `compose.override.yaml` when present. Stacks run in dev mode: only `compose.dev.yaml` mounts `src/nginx.conf.sample` as nginx's `nginx.conf`.
- Xdebug runs in its own `phpfpm-xdebug` container. nginx routes requests carrying the `XDEBUG_SESSION=PHPSTORM` cookie there, but only once `nginx.conf.sample` says `fastcgi_pass $fastcgi_backend;` (`bin/setup-nginx` makes that change). Magento's stock line, `fastcgi_pass fastcgi_backend;`, still works because of an Aonach fallback upstream (`template/nginx/fastcgi-backend.conf`, mounted as an nginx config), which sends everything to plain `phpfpm`. Without that fallback the 53.x nginx image won't start on the stock file, and `composer install` re-deploys the stock file whenever it installs `magento/magento2-base`.
- Most helpers wrap `bin/docker-compose exec phpfpm ...`: `bin/cli`, `bin/clinotty` (no TTY, for scripts), `bin/root`, `bin/magento`, `bin/composer`. They call each other by relative path, so run them from the `dock-` folder. `bin/start` ends with a background `cache-clean --watch` that keeps its output open. For scripted restarts, use `bin/docker-compose up -d --remove-orphans`.
- The compose project name is the stack folder's name. Two `dock-<name>` folders with the same name share containers and volumes.
- Fresh installs (`bin/setup`) aren't Aonach's workflow. It runs `rm -rf src`, which only removes the symlink in a real stack. Stacks are built around an existing site repo instead.
- **The container user is uid 1000**, baked into upstream's images at build time. On a host where your uid differs, files `bin/fixowns` touches in `src` become 1000-owned on the host. Fixing that properly means building images with a different `APP_ID`.
- **Docker Compose here is 2.6.0**, which doesn't support the `!override` YAML tag or `depends_on.required`, so override files can add or replace keys but can't remove list entries.

## Checks

There's no unit test suite. CI runs ShellCheck over `compose/bin` (`.github/workflows/shellcheck.yml`). Locally (ShellCheck isn't installed; use its image):

```bash
docker run --rm -v "$PWD:/mnt:ro" -w /mnt koalaman/shellcheck:v0.10.0 -x -e SC2181 -P compose/bin -P compose/env $(find compose/bin -type f) compose/lib/versions.sh lib/template lib/onelinesetup
cd compose && mkdir -p src wordpress && docker compose -f compose.yaml -f compose.healthcheck.yaml -f compose.dev.yaml config -q; rmdir src wordpress
for v in 2.4.7-p10 2.4.8-p5 2.4.9; do bin/detect-versions magento $v && grep image: compose.versions.yaml; done; rm compose.versions.yaml
```

For anything touching images, mounts or scripts, test on a throwaway stack. Copy `compose/` into a scratch `dock-<name>/` with `src` and `wordpress` symlinked to sibling folders and host ports shifted so it can't clash with a running stack. Install Mage-OS 1.0.x (Magento 2.4.7-p4-based, public repo; needs `--no-security-blocking`). Add the `MariaDB-(11.4-11.8)` line from a real 2.4.7-p10 site's `app/etc/di.xml` (p4 predates MariaDB 11 support), then run `bin/setup-install`. Don't pass a client's repo.magento.com credentials into a test container.
