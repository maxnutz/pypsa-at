# CLAUDE.sensitivities.md — Sensitivities Fork

This repository is a **soft fork of PyPSA-AT** (`upstream` = `AGGM-AG/pypsa-at`). It holds
the general tools for sensitivity analyses. The project forks `pypsa-at-cross-sec` and
`pypsa-at-infra-ensure` hold the project-specific sensitivities.
Everything in `CLAUDE.md` applies, except where this file says otherwise. This file wins.
The structure is the same in all soft forks and comes from `pypsa-at-carbon-accounting`.

## Path ownership

Every path is either **fork-owned** (edit freely; PyPSA-AT never touches it) or
**AT-owned** (identical to `upstream/main`, apart from fenced hook blocks).

| Fork-owned path | Content |
|---|---|
| `evals/sensitivities/` | solving times of finished runs (`solve_benchmarks.py`) |
| `config/config.sensitivities.yaml` | minimal model for sensitivity runs (`--configfile` overlay) |
| `test/test_sensitivities/` | all tests of the fork, mirroring the packages above |
| `docs-sensitivities/` | specs, explanations, how-to guides; plain Markdown, not rendered |
| `CHANGELOG.sensitivities.md`, `CLAUDE.sensitivities.md` | changelog and rules of this fork |
| `.github/workflows/sensitivities-fork-guard.yaml` | CI: fork guard and weekly merge check against PyPSA-AT |

Everything else is AT-owned. Do not edit AT logic in place. When the fork needs to change
AT behaviour, add code in a fork-owned path and call it from a hook.

`evals/sensitivities/`, `docs-sensitivities/` and `config/config.sensitivities.yaml` are shared with
`pypsa-at-cross-sec`. Change them here first, then copy them there.

## Hooks in AT-owned files

AT-owned files may differ from `upstream/main` only inside fenced blocks. Keep hooks
one-liners where possible, and explain why in the block:

```python
# --- START: Block Maintained by Sensitivities ---
# why the hook is needed
...
# --- END: Block Maintained by Sensitivities ---
```

Use the comment syntax of the file (`#` in Python, YAML, TOML and Snakemake,
`<!-- ... -->` in Markdown). The current hooks:

| File | Hook |
|---|---|
| `Snakefile` | `clean` keeps `results/` and `purge`, which deletes `results/`, is disabled |
| `pixi.toml` | `solve-benchmarks` and `workflow-sensitivities` tasks; `pixi run reset` keeps `results/` |
| `scripts/build_co2_prices.py` | selects the price columns by name; PyPSA-AT has the same fix, so the hook goes with the next upstream sync |
| `CLAUDE.md` | imports this file |
| `.github/pull_request_template.md` | changelog and docs item for changes of the fork |

A new hook needs a reason why no fork-owned path can do the job. Add it to this table and
to `HOOKED` in `test/test_sensitivities/test_fork_guard.py`; a hook that replaces PyPSA-AT
lines lists them in `REPLACED` there; a new fork-owned path goes to `FORK_OWNED`.

## Results

Results are kept and curated manually. Never delete anything in `results/`.

- `pixi run reset` wipes `logs/`, `resources/`, `benchmarks/` and `.snakemake/`, but keeps
  `results/` (`CLAUDE.md` still lists it, as in PyPSA-AT)
- `snakemake clean` only wipes `resources/`; `snakemake purge` is disabled
- `test/test_sensitivities/test_results_protection.py` checks this

## Guards

- `test/test_sensitivities/test_fork_guard.py` fails when a file outside the fork-owned paths
  differs from PyPSA-AT (merge base with `upstream/main`) without being listed as hooked,
  when a hooked file changes outside a fenced block, or when it drops or changes a
  PyPSA-AT line that is not listed in `REPLACED` there. It skips without the
  `upstream/main` ref; run it locally after `git fetch upstream`.
- `.github/workflows/sensitivities-fork-guard.yaml` runs the guard on every PR and push to
  `main`, and every Monday checks with `git merge-tree` that `main` still merges
  `upstream/main` without conflicts. A failing merge check means: open a sync PR now.

## Rules that differ from CLAUDE.md

- **Changelog:** changes of the fork go to `CHANGELOG.sensitivities.md`. `CHANGELOG.AT.md` stays identical
  to PyPSA-AT.
- **Orchestrators:** re-export them from `mods/sensitivities/__init__.py` and import them from
  `mods.sensitivities`. `mods/__init__.py` stays untouched.
- **Config:** sensitivity settings go to `config/config.sensitivities.yaml`, which is an
  overlay passed with `--configfile` and not loaded by default. Never add them to
  `config/config.at.yaml`.
- **Tests:** tests of the fork go to `test/test_sensitivities/`.
- **Docs:** docs of the fork go to `docs-sensitivities/` as plain Markdown (GitHub alerts, relative
  links). Do not add pages to `docs-at/` or `mkdocs.yml`.

## Branches and upstream sync

`main` is the fork. There is no mirror branch and no rebasing. PyPSA-AT updates come in
through a sync PR:

```bash
git fetch upstream
git switch -c chore/sync-upstream-$(date +%F) origin/main
git merge upstream/main          # conflicts only inside fenced hooks, if any
pixi run pytest test/test_sensitivities   # includes the fork guard
```

Then add an entry to `CHANGELOG.sensitivities.md` naming the synced upstream commit, and open the PR.
Generally useful changes go to PyPSA-AT as a PR and come back with the next sync.

Workflows that need AGGM infrastructure (Push images, Release, Update locked envs,
Validator Bot) and the Link Check are disabled in the GitHub settings of the fork. Their
files stay identical to PyPSA-AT.
