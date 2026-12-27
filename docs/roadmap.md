# Roadmap

Legend: ✅ done · 🚧 in progress · 📋 planned

The order is a proposal. Work starts after the editor. Until then the renderer checks its planets (its stage C1b) with a small
generator among its own examples.

| Milestone | Version | Essence | Needs | Status |
|---|---|---|---|---|
| M0 | 0.0.1 | Design; the open questions answered | | 🚧 |
| M1 | 0.1.0 | Workspace and CI; heights from a seed for a plane and a sphere, with detail near the camera | renderer C1, C1b | 📋 |
| M2 | 0.2.0 | The draft: plates, erosion, rivers and lakes | M1 | 📋 |
| M3 | 0.3.0 | Climate and biomes; places for plants; maps for the air of a planet | renderer C3, C4; Physis S23 for the last | 📋 |
| M4 | 0.4.0 | Editor: sliders, nodes, painting and import of maps | editor | 📋 |
| M5 | 0.5.0 | 2D maps; changes by players saved over the detail | M1 to M3 | 📋 |
| M6 | 1.0.0 | Review of the API, limits, long runs | all | 📋 |

Checks for every milestone: the same bytes on 1, 2 and N workers and in any order of visits; rivers that never flow uphill; no
seam at the edges of a sphere's sides; time and memory measured; pictures of the same worlds to compare.
