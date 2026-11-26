# Commuting Zones Costa Rica

## Local checks

The repository's `.pre-commit-config.yaml` is run by [prek](https://prek.j178.dev/).
Install [uv](https://docs.astral.sh/uv/), then prepare the tools and install the
local Git pre-commit hook from the repository root:

```sh
uvx --isolated --refresh prek --version
uvx --isolated --refresh ruff --version
uvx --isolated --refresh ty version
uvx --offline --isolated prek install --hook-type pre-commit
uvx --offline --isolated prek run --all-files
```

The hook uses cached Ruff and ty, so it does not download or upgrade tools on
commit. Refresh those tools explicitly when updating the repository's checks.
Installing a local Git hook and running hooks in CI are separate operations;
this repository does not currently have a CI workflow.
