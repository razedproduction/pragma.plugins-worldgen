# Roadmap

Legend: ✅ done · 🚧 in progress · 📋 planned

Work on the code starts after the editor. Until then the renderer checks its planets (its stage C1b) with a small generator among
its own examples. M1 to M4 do not need the editor. What each milestone needs of others is agreed with them first
([design](design.md), section 8).

| Milestone | Version | Essence | Needs | Status |
|---|---|---|---|---|
| M0 | 0.0.1 | Design | | ✅ |
| M1 | 0.1.0 | Addresses, layers, detail for sphere and plane | renderer C1, C1b | 📋 |
| M2 | 0.2.0 | The Earth: tool, package, rivers, biomes | M1; renderer C3, C4 to show plants and water | 📋 |
| M3 | 0.3.0 | Changes by players and Physis, state of nature, saving | Physis S14 (M15), S8b and S22 (M10), S23 (M16) | 📋 |
| M4 | 0.4.0 | Invented worlds: the draft with the climate of Physis, fast and careful | Physis S23 (M16); the simple rule until then | 📋 |
| M5 | 0.5.0 | Editor: templates, sliders, painting, nodes | editor, shared graph model | 📋 |
| M6 | 1.0.0 | 2D maps, review of the interface | all | 📋 |

## Done when

- **M1:** a flight from orbit to the ground without a seam or a jump; the same bytes on 1, 2 and N workers and in any order of visits; time and
  memory of a tile measured.
- **M2:** the Alps, the Nile, Kamchatka and the Sahara are recognized in pictures beside real ones; every river runs downhill; the notices of
  all sources are in the package.
- **M3:** a crater is there after a save, in the picture and under a wheel; after a week of rain the river is high and the ground is mud; 0.3 ms a
  frame on average; 100 years of game time without all rivers dry or everything under snow.
- **M4:** deserts lie behind mountains and rivers begin where it rains; a thousand seeds without a world that fails the checks; a fast world
  in 10 s on four cores.
- **M5:** a painted river survives a moved slider; a part that is off stays off.
- **M6:** every part can be off by itself, checked one by one, and costs nothing then.

In every milestone people who do not know the project look at pictures and say what looks wrong. Times are goals until they are measured.
