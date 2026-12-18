# modelhub-cli

Python 3.11+ CLI package for the non-KYC AI model hub on Ethereum Sepolia
(chain ID **11155111**). It provides the packaging foundation for offline model
manifests, storage provider integration, and registry and reputation commands.
Command implementations and the pinned deployment ABIs are integrated separately.

The public entry points are `modelhub`, `modelhub-cli`, and
`python -m modelhub_cli`; all delegate to `modelhub_cli.cli:main`.
Importing `modelhub_cli` is safe without RPC configuration or credentials.

## Safety defaults

The CLI is designed for explicit `--dry-run` / `--send` gating, with address and
chain checks before sending. No private keys or RPC URLs are bundled. Configure
them through the command layer once integrated. Manifest references must be
immutable IPFS CIDs or Arweave transaction IDs.

SecurityStaking v1 is frozen/read-only by default pending the REL-01,
same-commit voting, SS-02, and SS-06 fixes. Any supported write requires explicit
`--force-v1-staking`; forced writes are restricted to `stakeWithTerms` and
`commitChallengeInRound`. The ABI loader must use the published deployment at
`26d45bc689fe20edbc608eb0ce85fbf14816e75d` from
`identity-md-launches/launch-3792-deploy-goal-s-three-contracts`.

## Install and check

From a checkout, using Python 3.11 or newer:

```sh
python3 -m venv test/scratch/venv
. test/scratch/venv/bin/activate
export PYTHONDONTWRITEBYTECODE=1
export PIP_CACHE_DIR="$PWD/test/scratch/pip-cache"
python -m pip install -e '.[test]'
python -m pytest
```

Pytest uses `tests/` and adds `src/` to the import path; its cache is disabled.
Package tests use offline fakes and do not send transactions or upload files.
Build release archives in a temporary project copy under `test/scratch/` with
`python -m build`. Wheels and source distributions include `py.typed`,
`abis/*.json`, and `abis/SHA256SUMS` when the ABI owner supplies them.
