# ci-templates

Reusable GitHub Actions workflows (`workflow_call`) for Node.js, Python, and Rust repositories.

## Available Workflows

| Workflow file | Workflow name | Job ID | Runner | Inputs | Secrets | Workflow `permissions` |
|---|---|---|---|---|---|---|
| [`.github/workflows/_node-ci.yml`](.github/workflows/_node-ci.yml) | `Reusable Node CI` | `test` | `ubuntu-latest` | `node-version` (`string`, default `'20'`) | None | Not declared in template (callers should set `contents: read`) |
| [`.github/workflows/_python-ci.yml`](.github/workflows/_python-ci.yml) | `Reusable Python CI` | `test` | `ubuntu-latest` | `python-version` (`string`, default `'3.12'`) | None | Not declared in template (callers should set `contents: read`) |
| [`.github/workflows/_rust-ci.yml`](.github/workflows/_rust-ci.yml) | `Reusable Rust CI` | `check-and-test` | `ubuntu-latest` | `working-directory` (`string`, default `'.'`) | None | Not declared in template (callers should set `contents: read`) |

> **Security note:** None of these workflows declare `secrets:` or top-level `permissions:` on `main`. Set least-privilege `permissions: { contents: read }` in your caller workflow and pin the reusable workflow reference to a full commit SHA instead of `@main` for immutable builds. (See [SECURITY.md](SECURITY.md) for reporting and pinning guidance.)

---

## Reusable Node CI (`_node-ci.yml`)

Checks out the repository, installs Node.js, runs `npm ci` when `package-lock.json` is present (otherwise `npm install`), and executes `npm test --if-present`.

- **Inputs**
  - `node-version` (`string`, optional, default: `'20'`) — Passed to `actions/setup-node`.
- **Secrets:** None required.
- **Permissions:** Not set in the reusable workflow; set `contents: read` in the caller.
- **Job / Runner:** `test` on `ubuntu-latest`.
- **Actions used (on `main`):** `actions/checkout@v4`, `actions/setup-node@v4`.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  node:
    uses: tanushgargjanuary-bot/ci-templates/.github/workflows/_node-ci.yml@main # Pin to a full commit SHA in production
    with:
      node-version: "20"
```

---

## Reusable Python CI (`_python-ci.yml`)

Checks out the repository, installs Python, upgrades `pip`, installs `requirements.txt` if present, installs `pytest`, and runs `pytest`.

- **Inputs**
  - `python-version` (`string`, optional, default: `'3.12'`) — Passed to `actions/setup-python`.
- **Secrets:** None required.
- **Permissions:** Not set in the reusable workflow; set `contents: read` in the caller.
- **Job / Runner:** `test` on `ubuntu-latest`.
- **Actions used (on `main`):** `actions/checkout@v4`, `actions/setup-python@v5`.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  python:
    uses: tanushgargjanuary-bot/ci-templates/.github/workflows/_python-ci.yml@main # Pin to a full commit SHA in production
    with:
      python-version: "3.12"
```

---

## Reusable Rust CI (`_rust-ci.yml`)

Checks out the repository, installs the `stable` Rust toolchain, restores/saves build cache with `cache-on-failure: true`, and runs `cargo check --tests --workspace` followed by `cargo test --workspace` in `working-directory`.

- **Inputs**
  - `working-directory` (`string`, optional, default: `'.'`) — Directory used for `Swatinem/rust-cache` `workspaces` and both `cargo` commands.
- **Secrets:** None required.
- **Permissions:** Not set in the reusable workflow; set `contents: read` in the caller.
- **Job / Runner:** `check-and-test` on `ubuntu-latest`.
- **Actions used (on `main`):** `actions/checkout@v4`, `dtolnay/rust-toolchain@stable`, `Swatinem/rust-cache@v2`.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  rust:
    uses: tanushgargjanuary-bot/ci-templates/.github/workflows/_rust-ci.yml@main # Pin to a full commit SHA in production
    with:
      working-directory: "."
```

## License

Licensed under the [MIT License](LICENSE).
