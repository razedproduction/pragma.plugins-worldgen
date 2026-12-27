# Contributing

The repository is in M0: a design and no code. Read the [design](docs/design.md), the [roadmap](docs/roadmap.md) and the
[decisions](DECISIONS.md) first. A change of direction is a new entry in `DECISIONS.md`.

1. Public interfaces of the pragma components only. If one lacks something, add it there first.
2. The same seed gives the same world: no order of visits, no worker count, no hash map order and no clock may show in a result.
3. No panics in library code: typed errors, and limits checked before memory is taken.
4. Pure Rust, no `unsafe`. A speed-up comes with a measurement.
5. Everything in the repository is written in English. Commits follow Conventional Commits.
