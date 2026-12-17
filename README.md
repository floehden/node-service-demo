# node-service-demo

[![CI](https://github.com/floehden/node-service-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/floehden/node-service-demo/actions/workflows/ci.yml)
[![Security scan](https://github.com/floehden/node-service-demo/actions/workflows/security.yml/badge.svg)](https://github.com/floehden/node-service-demo/actions/workflows/security.yml)

A Node.js HTTP service. Describe here what it does and who uses it.

## Quick start

Requirements: Node.js 24 (22 works), git, Docker for the image. `setup.sh` installs
[pre-commit](https://pre-commit.com/) if it's missing.

```bash
./scripts/setup.sh   # dependencies, git hooks, .env, tests
npm run dev          # http://localhost:3000, restarts on changes
```

## Commands

| Command                          | What                                                    |
| -------------------------------- | ------------------------------------------------------- |
| `npm run dev`                    | start with reload                                       |
| `npm start`                      | start                                                   |
| `npm test`                       | tests; fail below 80% line, branch or function coverage |
| `npm run lint`, `npm run format` | ESLint, Prettier                                        |
| `docker compose up --build`      | run the container image                                 |
| `pre-commit run --all-files`     | all hooks on all files, as CI does                      |

## Configuration

From environment variables; for development from `.env` (created from
[.env.example](.env.example), never committed).

| Variable    | Default       |                                  |
| ----------- | ------------- | -------------------------------- |
| `PORT`      | `3000`        | 0 picks a free port              |
| `LOG_LEVEL` | `info`        | `debug`, `info`, `warn`, `error` |
| `NODE_ENV`  | `development` | the image sets `production`      |

## Endpoints

| Path          |                                                      |
| ------------- | ---------------------------------------------------- |
| `GET /health` | `{"status":"ok"}`; used by the image's `HEALTHCHECK` |
| `GET /`       | name and version                                     |

## What runs where

| Check                                                                         | Commit | Push | CI              |
| ----------------------------------------------------------------------------- | ------ | ---- | --------------- |
| whitespace, YAML/JSON, large files, merge markers                             | ✓      |      | ✓               |
| secrets (gitleaks, private keys)                                              | ✓      |      | ✓               |
| ESLint, Prettier, ShellCheck                                                  | ✓      |      | ✓               |
| workflows (actionlint, zizmor)                                                | ✓      |      | ✓               |
| commit message ([Conventional Commits](https://www.conventionalcommits.org/)) | ✓      |      |                 |
| tests with coverage                                                           |        | ✓    | ✓ (Node 22, 24) |
| `npm audit`                                                                   |        |      | ✓               |
| image builds, gets healthy, stops on SIGTERM; Trivy                           |        |      | ✓               |

Weekly: a security scan of the dependencies and the image. Dependabot proposes updates for npm,
the actions and the base image.

## Docs

- [Architecture](docs/ARCHITECTURE.md)
- [Contributing](docs/CONTRIBUTING.md): workflow, commits, releases
- [Deployment](docs/DEPLOYMENT.md): image, releases, repository settings
- [Changelog](CHANGELOG.md), [Security policy](SECURITY.md)

## License

[MIT](LICENSE)
