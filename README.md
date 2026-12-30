# pragma.plugins-worldgen

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

A pure-Rust terrain tool for the [pragma engine](https://github.com/razedproduction/pragma.engine): land is shaped with brushes in
the scene itself, as in the editor of Crysis.

## Status

**0.0.1: design.** There is no code yet. Work starts after the editor; see the [roadmap](docs/roadmap.md).

## What it will do

- **A first shape in seconds,** from a seed and a few sliders, from an imported height map, or from the heights of a real place.
- **Brushes** that raise, lower, flatten, smooth and erode, seen at once in the light of the game.
- **Layers** of grass, rock, sand and snow by height and slope, painted over by hand where wanted.
- **Plants and stones** by brush, **roads and rivers** by a line, **caves** where they are needed.
- **The same operations in a running game,** for endless worlds from a seed, digging, or a map editor for players.

It is a plugin, so a game without it pays nothing. Each step can be left out or replaced by the developer's own. It makes no planets, but
does not stand in the way of someone who wants to build one from these parts.

## Place in the pragma ecosystem

It uses public interfaces only, and no component depends on it.

| Component | What it gets from here |
|---|---|
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | Heights and layers of the terrain, places of plants, beds of rivers |
| [Physis, pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | The same heights for collision |
| [pragma.component-ai](https://github.com/razedproduction/pragma.component-ai) | The ground for navigation |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | The panel with the brushes |

Details: [design](docs/design.md), [roadmap](docs/roadmap.md), [decisions](DECISIONS.md).

## License

[Apache-2.0](LICENSE) © 2026 razed.production.
