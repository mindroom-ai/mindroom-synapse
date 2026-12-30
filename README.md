# MindRoom Synapse

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/mindroom-ai/mindroom/main/assets/logo/logo-mark-animated.svg" />
  <img src="https://raw.githubusercontent.com/mindroom-ai/mindroom/main/assets/logo/logo-mark.svg" alt="MindRoom Logo" align="right" width="120" />
</picture>

> This is the MindRoom fork of Element Synapse. It exists to support MindRoom Matrix workloads, including high-frequency edit streaming, while keeping compatibility with the Matrix ecosystem.

This repository tracks upstream Synapse and carries a small set of fork-specific changes.

## Fork-specific additions
- Compact edit timeline mode to collapse superseded `m.replace` events in client-facing timelines.
- Optional storage purge for superseded edits (`experimental_features.mindroom_edit_purge`), including a background job and admin trigger API (`POST /_synapse/admin/v1/purge_edits`).
- `/versions` unstable feature advertisement for `org.mindroom.compact_edits`.
- Fork CI and Docker publishing workflows for `ghcr.io/mindroom-ai/mindroom-synapse`.
- Nix shell entrypoint (`shell.nix`) for local development on NixOS.

## Install MindRoom Synapse

`pip install matrix-synapse` installs upstream Element Synapse from PyPI, not this fork.
Use the fork's container image or install from this checkout for MindRoom features.

### Docker (recommended)

Fork images are published to [GHCR](https://github.com/mindroom-ai/mindroom-synapse/pkgs/container/mindroom-synapse) with branch tags such as `develop` and short commit tags such as `commit-491840d`.
Use a tag to find a build, but pin the manifest digest in your configuration because tags can move.
For example, this multi-platform digest identifies the fork image built from commit `491840d`:

```sh
docker pull ghcr.io/mindroom-ai/mindroom-synapse@sha256:4bb0feacb47b5356892321c5d9286f0762ea7b6322bb8eda792ceb1bc2a736f9
```

To select a newer build, run `docker buildx imagetools inspect ghcr.io/mindroom-ai/mindroom-synapse:commit-<short-sha>` and append the top-level `Digest` (including `sha256:`) to `ghcr.io/mindroom-ai/mindroom-synapse@`.
After pulling by digest, use `docker image inspect` to confirm the `org.opencontainers.image.revision` label matches the intended commit.
Use that digest reference in place of the image name in the [Docker setup instructions](./docker/README.md).

### From source

Install a supported Python (3.10 or later) with virtual environment support, a C compiler and Python development headers, and [Rust and Cargo](https://rustup.rs/) on `PATH` (CI uses Rust 1.87.0).
On Debian or Ubuntu, start with `build-essential`, `python3-dev`, and `python3-venv`.
For `.[all]` or `.[postgres]`, also install PostgreSQL development headers and `pg_config` (provided by `libpq-dev` on Debian or Ubuntu) so `psycopg2` can build.
See the [upstream system prerequisites](./docs/setup/installation.md#platform-specific-prerequisites) for additional platform-specific packages.

```sh
git clone --branch develop https://github.com/mindroom-ai/mindroom-synapse.git
cd mindroom-synapse
python3 -m venv .venv
.venv/bin/python -m pip install .
```

Use `.[all]` in place of `.` if you want all standard optional features.

From the checkout, use the installed entry point to generate `homeserver.yaml` and its signing key in a private runtime directory.
Replace `matrix.example.com` with your [chosen server name](./docs/setup/installation.md#choosing-your-server-name).

```sh
synapse_checkout="$PWD"
mkdir -p -m 700 "$HOME/synapse-data"
cd "$HOME/synapse-data"
"$synapse_checkout/.venv/bin/synapse_homeserver" \
    --server-name matrix.example.com \
    --config-path homeserver.yaml \
    --generate-config \
    --report-stats=no
```

Review `homeserver.yaml` before starting.
The generated config uses SQLite for local testing; see [Setting up Synapse](./docs/setup/installation.md#setting-up-synapse) for PostgreSQL, TLS, and other deployment settings.
In the same shell and runtime directory, start Synapse in the foreground:

```sh
"$synapse_checkout/.venv/bin/synapse_homeserver" --config-path homeserver.yaml
```

For development with the dependencies pinned in `poetry.lock`, use `poetry install --extras all` as a separate development setup.

## Upstream documentation

See the [upstream Synapse documentation](https://element-hq.github.io/synapse/latest/) for configuration and operation, but use the install instructions above to get this fork.

## Fork change log
See [FORK_CHANGES.md](./FORK_CHANGES.md) for a commit-by-commit changelog and operational runbook for fork-specific behavior.
