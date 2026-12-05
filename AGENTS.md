# AGENTS.md

## Repo shape

- Joomla site template; runtime lives in Docker Swarm on top of the external `lampy` infra.
- `apps/` (Joomla core, gitignored) is downloaded by `task create:apps`; `lampy/` (gitignored) must be cloned separately.
- `taskfiles/` is a git submodule; `conf/`, `database_init/` are versioned.

## Setup

- Copy `.env.example` to `.env` and adjust (notably `FOLDERLAMPY`, default `./lampy`).
- Node version is pinned by `.nvmrc` (`24`); CI uses it.
- Clone lampy first, then bring it up before this project: `cd lampy && task exec`.

## Common commands

- `task lint:all` — YAML/Markdown/Action/Docker lint (pre-commit runs this).
- `task hooks:install` — activates `.githooks/` (pre-commit + Conventional Commits check).
- `task exec` — full local deploy: copy SQL, create apps, pull images, fetch Apache config, deploy stack, wait.
- `task create:apps` — downloads Joomla 4.2.6 into `apps/`.
- `npm install` then `task create:apps` for a fresh checkout.

## Task naming

- Tasks are unprefixed (`task exec`, `task copysql`, `task deploy`, ...). Do not use legacy `joomla:` prefixes.

## Testing

- Cypress E2E (`cypress/e2e/spec.cy.js`) hits `https://${SERVERNAME}`; needs the deployed stack. Run with `npx cypress run` after `task exec`.
- CI runs Cypress with `continue-on-error: true`.

## Gotchas

- `composer:*` tasks call an undefined `cmd-exec` task; they currently fail. Do not rely on them.
- Docker networks `proxylampy`/`serverlampy` come from lampy; deploy lampy first or `task exec` fails.
- `getapacheconf` rewrites Apache config using `SERVERNAME`; needs a running container.
- `lint:docker` warns about Swarm-only deploy labels; harmless.
