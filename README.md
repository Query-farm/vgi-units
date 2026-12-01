<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Physical Unit Conversion & Dimensional Analysis in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-units/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-units/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-units/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-units?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/units/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-units</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **runtime, string-driven physical
unit conversion** and **dimensional analysis** to DuckDB over Apache Arrow.
Convert a value between any two units given as plain strings
(`convert(1, 'mi', 'km')`), parse quantities out of text (`'5 km'`), ask a unit's
dimension, and check whether two units are compatible — across **14 physical
dimensions** (length, mass, time, temperature, data, energy, pressure, speed, …)
and ~300 unit strings. Units resolve at *runtime* from a curated table, so
neither side has to be known when the query is written; an incompatible
conversion (km → kg) is a clear error rather than a wrong number.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/units/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'units' AS units (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-units'
);

-- Convert a marathon distance from miles to kilometres.
SELECT units.main.convert(26.2, 'mi', 'km') AS km;

-- Reduce 1 GiB to bytes via the SI base unit.
SELECT units.main.to_base(1, 'GiB') AS bytes;

-- Look up the physical dimension of a unit.
SELECT units.main.dimension('kWh') AS dim;
```

## Documentation

- **[Orchard: Physical Unit Conversion & Dimensional Analysis](https://query.farm/products/orchard/connectors/units/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/units/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make test       # cargo unit/integration tests + SQL E2E
make test-unit  # cargo test --workspace
make test-sql   # build release worker + DuckDB sqllogictest suite (haybarn-unittest)
make lint       # clippy (deny warnings) + rustfmt --check
make fmt        # rustfmt the workspace
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
