# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## How this file is used

`.github/workflows/release.yml` extracts the section matching the version
being released and uses it verbatim as the GitHub Release notes. An empty or
missing section fails the run, so the section must exist before the release
is cut.

The order is:

1. Write what changed under `[Unreleased]`, commit, and push to `main`.
2. Run the `Release to PyPI` workflow.

It renames `[Unreleased]` to the version being released, adds a fresh empty
`[Unreleased]` above it, and pushes that change to `main` itself. It rejects
an `[Unreleased]` section that still holds only the empty `### Added` /
`### Changed` / `### Fixed` skeleton, since there is nothing to rename.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.0.57] - 2026-12-09

### Added

### Changed

### Fixed

- Upgraded `dnspython` to 2.9.2 and `filelock` to 4.4.1 to fix known
  vulnerabilities.

## [0.0.56] - 2026-10-20

### Added

- `calculator://operations` resource listing the calculator tool names.

### Changed

- CLI usage, `--version`, and error messages use `calculator-mcp`.
- Tools reject non-number arguments, such as JSON booleans.
- `solve_word_problem` rejects a blank problem and asks for a final answer.
- Loosened dependency lower bounds to `major.minor`.
- Removed AI-assistance notes from files other than `AI_DISCLAIMER.md` and
  `README.md`.

### Fixed

- `nth_root` rejects a fractional root of a negative number.
- Invalid logging config or a non-UTF-8 config file reports a config
  error instead of a traceback.

## [0.0.55] - 2026-10-12

### Added

### Changed

- Renamed workflow `ACA Create and Deploy` to `ACA Build and Deploy`.

### Fixed

## [0.0.54] - 2026-10-12

### Added

- `ca-mathagent` Azure CLI commands in `docs/DEMO.md`.

### Changed

- Default `server.host` in `config/config.yaml` is now `0.0.0.0`.

### Fixed

## [0.0.53] - 2026-10-12

### Added

### Changed

- Renamed workflows: `Build and Deploy to ACA` to `ACA Create and Deploy`,
  and `Delete Image Repo and ACA` to `ACA Delete and Destroy`.

### Fixed

## [0.0.52] - 2026-10-11

### Added

### Changed

- `build-deploy` workflow reads the workload from the `TF_VAR_WORKLOAD`
  Actions variable, managed by `scripts/initvars.sh`.

### Fixed

## [0.0.51] - 2026-10-10

### Added

### Changed

- `docs/DEMO.md` Azure commands parameterized by `ENV` (`dev` or `lab`),
  with notes on internal ingress FQDNs and resetting the terminal after
  leaving the `nettools` console.

### Fixed

## [0.0.50] - 2026-10-10

### Added

### Changed

### Fixed

- Horizon build failing in `fastmcp inspect` with "attempted relative
  import with no known parent package"; `server.py` now uses absolute
  imports.

## [0.0.49] - 2026-10-10

### Added

### Changed

- `app.py` renamed to `server.py` for Prefect Horizon deployment; the
  module is now `calculator_mcp.server` and `fastmcp run` targets
  `calculator_mcp/server.py:mcp`.

### Fixed

## [0.0.48] - 2026-10-09

### Added

### Changed

- `aca-destroy.yml`, renamed to `Delete Repo and Destroy ACA`, now also
  deletes the app's ACR repository after destroying the container app.

### Fixed

### Removed

- `.github/workflows/repo-delete.yml`; `aca-destroy.yml` now deletes the
  ACR repository.

## [0.0.47] - 2026-10-09

### Added

- `build-deploy.yml` provisions the container app and its dependencies via
  `azure-iac`'s `aca-create.yml` before building and deploying, skipping
  this step when the container app already exists.

### Changed

- Workflow input `environment` renamed to `environment_name` in
  `build-deploy.yml` and `repo-delete.yml`.
- `build-verify.yml` workflow renamed to `Python Build and Verify`.

### Removed

- `.github/workflows/aca-create.yml`; `build-deploy.yml` now provisions the
  container app.

### Fixed

- `build-deploy.yml` fails on an unknown environment instead of continuing
  with an empty registry name.

## [0.0.46] - 2026-10-07

### Added

- `python -m calculator_mcp` runs the server.

### Changed

- CLI entry point moved from `calculator_mcp.app:main` to
  `calculator_mcp.cli:main`.
- `--help` shows the package summary.
- `calculator-lib-rubens` dependency updated to 0.2.5.
- Dev and test dependencies updated.
- `README.md`: SonarQube Cloud note uses an `[!IMPORTANT]` callout.

### Fixed

## [0.0.45] - 2026-10-05

### Added

### Changed

- `fastmcp` dependency updated to 4.0.11
- `mcp` dependency updated to 2.3.0

### Fixed

## [0.0.44] - 2026-10-04

### Added

### Changed

### Fixed

- `README.md`: "Open Source Project Information" link text for the GitHub
  organization and SonarQube Cloud.

## [0.0.43] - 2026-10-04

### Added

- `README.md`: "Open Source Project Information" section.

### Changed

### Fixed

## [0.0.42] - 2026-10-03

### Added

### Changed

- Logging config: per-module `mcp.*` loggers consolidated into a single
  `mcp` logger; `uvicorn.access` logger removed; root level set to `WARNING`.
- `docs/INTEGRATION_TEST.md`: `curl` examples pipe output to `jq`.
- `uv.lock` removed and ignored; `poetry.lock` is authoritative.

### Fixed

## [0.0.41] - 2026-10-02

### Added

- Log message on application shutdown.
- `docs/PYCHARM.md`: PyCharm version, clone/install, interpreter, terminal
  emulation, and debug sections, with screenshots.

### Changed

- `docs/PYCHARM.md`: run configuration steps updated for the project.

### Fixed

## [0.0.40] - 2026-10-02

### Added

- `docs/INTEGRATION_TEST.md`: legacy `tools/call` examples for missing and
  unknown session IDs.

### Changed

- `calculator-lib-rubens` dependency updated to 0.2.5
- `openapi-pydantic` dependency updated to 0.6.0
- `docs/INTEGRATION_TEST.md`: headings now name the method and MCP era.

### Fixed

- `docs/INTEGRATION_TEST.md`: stray quote in the `prompts/get` heading.

## [0.0.39] - 2026-10-02

### Added

- `README.md` link to `docs/DEMO.md`.

### Changed

### Fixed

- Grammar in `AI_DISCLAIMER.md` and `README.md`.

## [0.0.38] - 2026-10-02

### Added

### Changed

- `calculator-lib-rubens` dependency updated to 0.2.4
- README: refreshed badges, simplified installation and uninstall steps

### Fixed

- README: `calculator-lib` PyPI link pointed to `calculator-mcp-rubens`

## [0.0.37] - 2026-10-02

### Added

### Changed

- `build-verify` runs Sonar only when dispatched with `run-sonar` checked;
  it no longer runs on push or by default
- `build-verify` job name marks the SonarCloud scan as optional

### Fixed

## [0.0.36] - 2026-10-01

### Added

### Changed

- `release.yml` now builds and publishes via the reusable
  `poetry-publish-pypi.yml` workflow from `azure-workflows`

### Fixed

## [0.0.35] - 2026-10-01

### Added

### Changed

- `server.homepage` removed from config; the homepage URL is now read from
  `[project.urls]` in `pyproject.toml`.
- `mcp` declared as a direct dependency; unused `key-value` removed.
- `cryptography` and `py-key-value-aio` moved to the `test` group.
- `config.yaml` is no longer validated at import; an invalid config is
  reported when `main()` starts, or by the lifespan for `fastmcp run`.

### Fixed

## [0.0.34] - 2026-10-01

### Added

- `stdio` transport, selected with `server.transport: "stdio"`; `host`
  and `port` are then ignored.

### Changed

- Config is immutable once loaded; `server.port` must be 1-65535.
- `main.py` merged into `app.py`; the `calculator-mcp` script now runs
  `calculator_mcp.app:main`.
- `server.py` renamed to `app.py`; `fastmcp run` targets
  `calculator_mcp/app.py:mcp`.
- `CALCULATOR_MCP_CONFIG` environment variable renamed to
  `CALCULATORMCP_CONFIG`.
- `prompts.py`, `resources.py`, and `tools.py` moved to the
  `calculator_mcp.mcp` package.

### Removed

- `LoggingMiddleware` and its `calculator_mcp.requests` logger: inbound
  MCP messages are no longer logged.
- `server.stateless` from `config.yaml`: legacy clients always get a
  session. The setting is ignored if still present.
- `config/config_stateful.yaml`.

### Fixed

- A missing or invalid config file exits with a one-line error naming
  the file instead of a traceback.

## [0.0.33] - 2026-10-01

### Added

- `resources.py`: `calculator://constants` resource and
  `calculator://operations/{name}` resource template.
- `prompts.py`: `solve_word_problem` prompt.
- Integration client lists and reads resources and gets prompts.
- `docs/INTEGRATION_TEST.md`: verbose `curl` samples for each request.

### Changed

- `config.py` and `config.yaml` moved to the `calculator_mcp.config`
  package; `from calculator_mcp.config import get_config` is unchanged.
- Tools moved from `server.py` to a `tools.py` FastMCP server that
  `server.py` mounts; tool names are unchanged.
- Startup log names both MCP protocols and whether legacy sessions are
  enabled.

### Removed

- `server.timeout` from `config.yaml`: FastMCP cannot enforce a timeout on
  sync tools. The setting is ignored if still present.

### Fixed

- README and `config.yaml` comments: both MCP protocols are served
  regardless of `stateless`, which only controls legacy sessions; the
  server does support Streamable HTTP.
- `docs/INTEGRATION_TEST.md`: `notifications/initialized` samples no
  longer send an `id`, which made the server reply "Method not found".

## [0.0.32] - 2026-09-30

### Added

### Changed

### Fixed

- Workflow inputs are passed to `run` steps via environment variables to
  prevent script injection.
- Sonar analyzes `.github` and reports to `rubensgomes-org_calculator-mcp`
  instead of the shared `rubensgomes-org` key; `build-verify` and
  `release` run Sonar by default.

## [0.0.31] - 2026-09-30

### Added

### Changed

- Tools no longer log each call; `LoggingMiddleware` covers it.
  `/health` logs at DEBUG.

### Fixed

- Complex, infinite, and NaN tool results now return a tool error instead
  of breaking MCP client output validation.

## [0.0.30] - 2026-09-29

### Added

- README Poetry and Azure badges and a Links section to project docs.

### Changed

- README Python badge now shows `3.14+`.
- `docs/AZ_CMD.md` retitled "Azure CLI Commands" with flattened headings.

### Fixed

## [0.0.29] - 2026-09-29

### Added

### Changed

### Fixed

- Image version label set from the `APP_VERSION` build argument, which
  `build-deploy` passes; images were labeled `0.0.0-dev`.

## [0.0.28] - 2026-09-28

### Added

- README uninstall instructions.

### Changed

- README configuration instructions now copy `config/config.yaml` to
  `${HOME}/cfg/calculator-mcp/config.yaml`.

### Fixed

## [0.0.27] - 2026-09-28

### Added

- `docs/INTEGRATION_TEST.md` with integration test instructions moved from
  the README.
- Integration test client accepts an optional config file path argument.

### Changed

- **Breaking:** the `client` section moved out of the server `config.yaml`
  into `tests/integration/config.yaml`.
- Renamed `config/config_local.yaml` to `config/config.yaml` and
  `config/config_local_stateful.yaml` to `config/config_stateful.yaml`.
- Moved `config/config_remote.yaml` to `tests/integration/`.
- README installation and configuration sections simplified.
- Build requires `poetry-core` 2.5 or later.

### Fixed

## [0.0.26] - 2026-09-28

### Added

- `docs/OAUTH_DIAGRAM.md` sequence diagram of the OAuth authentication flow.

### Changed

### Fixed

## [0.0.25] - 2026-09-27

### Added

- FastMCP `LoggingMiddleware` logs each inbound MCP message and payload at
  DEBUG level to the `calculator_mcp.requests` logger.
- `fastmcp.server.server` logger at DEBUG level in `config.yaml` and
  `config_stateful.yaml`.
- README lists supported JSON-RPC methods, MCP protocol versions, and
  non-supported features.

### Changed

- `config.yaml` sets the root, FastMCP, MCP, HTTP, and uvicorn
  loggers to DEBUG level.
- `health_check` writes a single INFO log line.

### Fixed

## [0.0.24] - 2026-09-26

### Added

- README step for stopping the locally running server.

### Changed

### Fixed

- `scripts/initvars.sh` no longer references the removed `docs/SETUP.md`.

## [0.0.23] - 2026-09-25

### Added

### Changed

- `docs/SETUP.md` split into `docs/DEVELOPMENT_SETUP.md`, `docs/MISC.md`,
  and `docs/PYCHARM.md`; `docs/DOCKER.md` trimmed.
- README Legacy MCP examples cover session setup and an invalid session.
- `docker-compose.yml` publishes port `8080` instead of `9999`.
- Bumped `fastmcp` dependency to `>=4.0.10`; removed `poetry` dev dependency.
- `app_config` test fixture moved from `tests/conftest.py` to
  `tests/test_config.py`.

### Fixed

- Typos in `AI_DISCLAIMER.md` and `README.md`.

## [0.0.22] - 2026-09-25

### Added

- Debug log of each tool's result.

### Changed

- Docker image sets `NO_COLOR` to disable colored log output.
- README reorganized, with `curl` examples for the Modern (2026-07-28) and
  Legacy (2025-06-18) MCP protocols.

### Fixed

- pytest did not collect coverage, since `addopts` omitted `--cov`.
- Tool debug logs named the wrong library method for `ceil` and `exp`, and
  omitted it for `sqrt`.

## [0.0.21] - 2026-09-25

### Added

### Changed

- SonarCloud analysis targets Python 3.14.

### Fixed

- Docker build failed because its smoke test imported the removed
  `get_host()`, `get_port()`, and `get_transport()` getters.
- SonarCloud reported 0% coverage; pytest now writes `coverage.xml` and
  SonarCloud reads it.

## [0.0.20] - 2026-09-25

### Added

- Colored log level names in console output via `colorlog`; plain when
  stderr is not a terminal or `NO_COLOR` is set.
- `uvicorn` logger in the bundled and sample configs, so server startup and
  error logs use the project's log format.

### Changed

- Log format adds source file and line number; timestamps show time only.
- `mcp.*` and `httpx` loggers default to `INFO`, and `root` to `WARNING`.
- FastMCP and uvicorn logs use the project's log format instead of their
  own console handlers.
- `config.yaml` is parsed once into typed pydantic models by `get_config()`,
  replacing the `get_*()` and `is_oauth()` getters; an invalid
  `server.transport` now fails validation at startup.
- Only the `http` transport is supported; `stdio` was removed from
  `main.py` and the integration client.
- Logging is configured once at startup, by `main()` or the server lifespan,
  instead of on import of `config.py`.

### Fixed

## [0.0.19] - 2026-09-24

### Added

- `config/config.yaml` and `config/config_remote.yaml`: sample
  configurations for the local and Horizon-hosted integration tests.

### Changed

- `README.md`: split into Installation, Configuration, Running and Usage
  sections; added clone-based install, run and integration test steps.
- Bundled `config.yaml`: shortened comments and reordered `server` keys.
- `tests/integration/client.py`: removed the initial `ping()` call.

### Fixed

## [0.0.18] - 2026-09-24

### Added

- `.github/dependabot.yml`: daily version updates for Poetry dependencies
  (minor and patch grouped) and GitHub Actions.
- `pip-audit` dev dependency for dependency vulnerability scanning.
- `.github/workflows/aca-create.yml`: passes
  `health_probe_paths: '{"mathmcp":"/health"}'` so ACA probes `/health`
  over HTTP (requires the next `azure-iac` `v0` release).

### Changed

- Bundled `config.yaml`: all loggers, including `root`, default to `DEBUG`;
  client section documents the Horizon-hosted OAuth endpoint.
- `README.md`: removed the inlined `config.yaml` and replaced the curl
  examples with Modern Era `server/discover` and `tools/list` requests.
- `docs/DEMO.md`, `docs/MISC.md`, `docs/MCP.md`: added demo commands and
  Prefect Horizon deployment details.
- Bumped `uv` dev dependency to `>=0.12.18`.
- Bumped `fastmcp` dependency to `>=4.0.7`.
- `release.yml`: a `verify` job runs the `build-verify` checks and tests;
  the release job starts only after it passes.
- `Dockerfile`: clarified comments on the dependency layer, `ENV`,
  `EXPOSE` and `HEALTHCHECK` (the latter two are ignored by ACA).
- `docs/DOCKER.md`: environment variables table converted to a list;
  `FASTMCP_SHOW_SERVER_BANNER` documented as `true`.
- `README.md`: installation and protocol-era notes reworded.

### Removed

- `FASTMCP_STATELESS_HTTP` from the `Dockerfile`; `server.stateless` in
  `config.yaml` controls stateless mode.
- `docker-compose.yml`: `environment` and `healthcheck` blocks that
  duplicated the image.
- `.mcp.json`, `docs/oauth-troubleshooting.md` and the `pypi-plan-rel`
  Claude Code skill.

### Fixed

- `pip-audit` failure on `diskcache` (PYSEC-2026-2447): the integration
  client stores OAuth tokens in a `FileTreeStore` instead of a `DiskStore`,
  and the `diskcache` and `pathvalidate` test dependencies are removed.

## [0.0.17] - 2026-09-22

### Added

### Changed

- update documentation

### Fixed

## [0.0.16] - 2026-09-22

### Added

### Changed

- `README.md`: restructured the Installation and Legacy Era sections, and
  wrapped long lines to keep Markdown within the 80-character limit.

### Fixed

- `README.md`: fixed typos (`depdencies`, `serever`), a wrong install
  comment, and a broken reference to a nonexistent step 4 in the
  `Mcp-Session-Id` reuse note.

## [0.0.15] - 2026-09-21

### Added

### Changed

- `.github/workflows/build-deploy.yml`, `aca-create.yml` and
  `repo-delete.yml` now derive the registry name from the selected
  environment instead of taking it as a manual input.
- `.github/workflows/aca-create.yml` and `aca-destroy.yml`: removed the
  `app_name` input; the app name is now the constant `mathmcp`.

### Fixed

## [0.0.13] - 2026-09-21

### Added

### Changed

- `fastmcp` bumped to `>=4.0.5`; `calculator-lib-rubens` upper bound
  narrowed to `<1.0.0`; `py-key-value-aio` bumped to `>=0.4.6` and no
  longer pins the `[disk]` extra; added `cryptography` and `key-value`
  dependencies.

### Fixed

## [0.0.12] - 2026-09-21

### Added

- `docs/AZ_CMD.md`: commands to show the ACA scale setting, shut down all
  replicas, open a debug container shell, and find the HTTP endpoint URL.

### Changed

- `.github/workflows/build-deploy.yml` now calls the
  `acr-build-push-python.yml` reusable workflow instead of
  `acr-build-deploy-python.yml`.
- `README.md`: license/AI-disclaimer badges now link to GitHub instead of
  local files; MCP usage steps note their JSON-RPC method names.
- `.github/workflows/acr-repo-delete.yml` renamed to `repo-delete.yml`.

### Fixed

## [0.0.11] - 2026-09-20

### Added

- `scripts/initvars.sh`: manages the `TF_VAR_TARGET_PORT` repository
  variable.
- `docs/AZ_CMD.md`: commands to delete an ACR image and show the ACA
  ingress target port.

### Changed

- Application now listens on port `8080` instead of `9000`, so its
  bind port matches the Azure Container Apps ingress target port
  (`config.yaml`, `Dockerfile`, `docker-compose.yml`, `README.md`,
  `docs/DOCKER.md`, `docs/MISC.md`, `docs/MCP.md`, and the
  `pypi-plan-rel` skill).

### Fixed

## [0.0.10] - 2026-09-19

### Added

- `aca-create.yml` and `aca-destroy.yml`: `app_name` input (default
  `mathmcp`), passed to the callee `azure-iac` reusable workflows as `apps`.

### Changed

- `scripts/initvars.sh` no longer manages `TF_VAR_apps`; it deletes the
  variable from the repository instead.
- `scripts/initvars.sh` now creates all Actions variable names upper-cased
  (e.g. `TF_VAR_BACKEND_RESOURCE_GROUP_NAME`), matching how GitHub stores
  them.

### Fixed

## [0.0.9] - 2026-09-19

### Added

- `docs/AZ_CMD.md`: reference of `az acr` CLI commands used in this project.

### Changed

- `aca-create.yml` and `aca-destroy.yml` now call the `azure-iac` reusable
  workflows at `@v0` instead of a pinned patch version.

### Fixed

## [0.0.8] - 2026-09-18

### Added

- `.github/workflows/release.yml` now renames `[Unreleased]` to the release
  version and commits a fresh empty `[Unreleased]` to `main` itself, so
  that step no longer needs to be done manually before running the workflow.
- `.github/workflows/acr-build-deploy.yml`: manually-triggered workflow to
  build the application, publish its container image to an Azure Container
  Registry, and purge orphaned untagged manifests. Requires
  `AZURE_CLIENT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT_ID` Actions
  variables and an `AZURE_CLIENT_SECRET` Actions secret.

### Fixed

- `Dockerfile` no longer uses BuildKit-only `RUN --mount=type=cache`: `az acr
  build` (ACR Tasks) builds without BuildKit and failed with "the --mount
  option requires BuildKit".

## [0.0.7] - 2026-09-17

### Added

- `.github/workflows/acr-repo-delete.yml`: manually-triggered, destructive
  workflow to delete a repository (all tags and manifests) from an Azure
  Container Registry. Requires `AZURE_CLIENT_ID`, `AZURE_SUBSCRIPTION_ID`,
  `AZURE_TENANT_ID` Actions variables and an `AZURE_CLIENT_SECRET` Actions
  secret.
- `scripts/initvars.sh` and `docs/MISC.md` now manage the above Azure
  Actions variables/secret.

## [0.0.6] - 2026-09-17

### Added

- sonar-project.properties file
- `.github/workflows/release.yml`: resolves the version, verifies the
  CHANGELOG, builds the package, and publishes it to PyPI and GitHub. Fails
  fast if the resolved tag already exists, instead of failing inside
  `poetry publish`. Bumps `pyproject.toml` to the next patch version and
  pushes it to main after a successful release.

### Fixed

- `docker-compose.yml` healthcheck now also verifies the response body,
  matching the Dockerfile's `HEALTHCHECK`.

## [0.0.5] - 2026-09-17

### Added

- SonarQube static analysis via `pysonar`, run during release when
  `SONAR_TOKEN` is set.

## [0.0.4] - 2026-09-16

### Changed

- README install instructions clarified: recommend `pip cache purge`
  after uninstall, and use `--no-cache-dir -U` on install.

## [0.0.3] - 2026-09-16

### Changed

- Docker container now publishes on host port `9999` instead of `9000`
  (internal container port and `config.yaml` remain `9000`).

## [0.0.2] - 2026-09-16

### Added

- Initial release: MCP server exposing 16 arithmetic tools over Streamable
  HTTP, with optional OAuth-protected transport.
- Docker image with health check endpoint.
