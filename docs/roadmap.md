# Roadmap

Legend: ✅ done · 🚧 in progress · 📋 planned

Work on the code starts after the editor. What each milestone needs of others is agreed with them first.

| Milestone | Version | Essence | Needs | Status |
|---|---|---|---|---|
| M0 | 0.0.1 | Design: a terrain tool like that of Crysis ([design](design.md)) | | ✅ |
| M1 | 0.1.0 | Heights: first shape from a seed, import of height maps and of the relief of a real place, brushes, undo; the panel in the editor | renderer C1, editor | 📋 |
| M2 | 0.2.0 | Layers and plants: rules, painting, brushes with groups of models | renderer C3 | 📋 |
| M3 | 0.3.0 | Roads, rivers, caves | renderer C2, C4 | 📋 |
| M4 | 1.0.0 | Use while a game runs, 2D ground, own steps of the developer, review of the interface | all | 📋 |

## Done when

- **M1:** an island is shaped and walked on without leaving the editor; a stroke is seen in the next frame; every stroke is undone to the same bytes. A valley
  from a file of real heights has its true size and height, checked at known points, and no step at the edges of tiles or files.
- **M2:** a moved slider leaves painted places as they are; plants keep their places when the project is opened again.
- **M3:** a road is level across, a river runs downhill, a cave has no gap at its border.
- **M4:** an endless world from a seed runs on the public interface alone, and so does an example with its own source of heights.

Times are goals until they are measured.
