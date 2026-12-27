# pragma.plugins-worldgen

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

A pure-Rust world generator for the [pragma engine](https://github.com/razedproduction/pragma.engine): planets, flat worlds
and 2D maps, made from a seed.

## Status

**0.0.1: the design is approved.** There is no code yet. Work starts with the plugins, after the editor; see the
[roadmap](docs/roadmap.md).

## What it will do

- **A draft of the whole world, made once:** continents and seas, mountains where plates meet, valleys, rivers and lakes cut by
  water, climate, and biomes from that.
- **Detail near the player, made as they come:** rocks, hills, places for trees and grass. It is never stored, because the
  same seed always gives the same place. Only changes made by players are saved.
- **Our Earth out of the box,** coarse data with invented detail, so that relief and nature are recognized.
- **A nature that lives,** together with Physis: rain raises rivers, snow comes and goes, burnt woods grow again. It is made to be believed, not
  to be exact, and to be very fast.
- **The developer controls everything:** each part can be set, painted, replaced or left out.

It is a plugin, so a game without it pays nothing, and another generator can take its place.

## Place in the pragma ecosystem

It uses public interfaces only, and no component depends on it.

| Component | What it gets from here |
|---|---|
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | Heights and material layers for terrain and planets, places for plants, rivers and seas |
| [Physis, pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | The same heights for collision; heights, seas and climate for the air of a planet (S23) |
| [pragma.component-ai](https://github.com/razedproduction/pragma.component-ai) | The ground for navigation |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | Sliders, nodes and a view of the world while it is changed |

Details: [design](docs/design.md), [roadmap](docs/roadmap.md), [decisions](DECISIONS.md).

## License

[Apache-2.0](LICENSE) © 2026 razed.production.
