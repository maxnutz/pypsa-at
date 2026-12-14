# Changelog — Sensitivities

Changes of the sensitivities fork on top of PyPSA-AT. PyPSA-AT changes are in
`CHANGELOG.AT.md`. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Planned]

### Added
- Minimal model for sensitivity analyses (`config/config.sensitivities.yaml`, `pixi run workflow-sensitivities`): Austria at NUTS2 (AT10) and Gurobi; one planning horizon solves in about one minute
- `pixi run solve-benchmarks` collects the solving times of finished runs into a CSV history

### Changed
- The fork follows the structure of `pypsa-at-carbon-accounting`: fork-owned folders, `CLAUDE.sensitivities.md`, and a fork guard in pytest and CI
- `pixi run reset` and `snakemake clean` keep `results/`, and `snakemake purge` is disabled, because results are curated manually
