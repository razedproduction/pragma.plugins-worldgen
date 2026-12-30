# Terrain tool — design

Marks: **[owner]** is what the owner decided; everything else is a proposal of the coordinator.

It replaces the design of planets and a whole Earth of 2026-12-27, which was too much (DECISIONS #9). That one is in the history of this file.

## 1. Intent

**[owner]** Land is easier to make with a tool than by hand or by numbers, and the example is the editor of Crysis: the
land is shaped with brushes in the scene itself, in the light and at the quality of the game, and a key press later one walks on it.

- One person makes a believable island of some square kilometres in an evening.
- A seed gives a first shape in seconds, so nobody begins with an empty plain. From there on the hand decides.
- **[owner]** No planets, no data of the Earth in what we ship, no climate. Who wants them builds them from the parts (section 5).

## 2. What it does

| Step | Tool |
|---|---|
| First shape | a seed and a few sliders (size, height, roughness, share of water), an imported height map, a piece of a real place (section 4), or a flat plain |
| Shape | brushes: raise, lower, flatten to a height, smooth, roughen, erode by water; size, strength and softness |
| Layers | grass, rock, sand, snow: laid by rules for height and slope, and painted over by hand; what is painted wins over the rule |
| Plants and stones | a brush with groups of models: how many, how large, on which slope, height and layer; single ones can be moved and deleted |
| Roads and rivers | a line of points: the ground under a road becomes level across it, a river cuts its bed and runs downhill, plants make room |
| Caves and overhangs | a region of the SDF terrain of the renderer inside of the height map |
| Trying it | the same key as everywhere in the editor: play from where the camera stands, and back |

The same tool makes the ground of a **2D game**: a line of heights seen from the side, or a map of tiles from above, by the same seed and rules.

## 3. How it feels

- Everything is seen at once in the scene, with its shadows and plants. No "generate" button that hides the result for minutes.
- Every stroke can be undone. A slider that is moved later does not wipe out what was made by hand.
- Few tools, visible at the start; the rest by search, as in the whole editor.
- Work that takes longer, such as erosion of all of the land, runs in the background and can be stopped.

## 4. How it is made

- **Data:** a map of heights and one of layer weights in tiles, a list of rules, lines, and brush strokes of plants. The
  finished maps are stored; plants laid by a rule are made from their seed when they come near and only changes are stored.
- **Order:** first shape → strokes → roads and rivers → layers by rules → painted layers → plants. Each step can be left out or
  replaced by the developer's own, by the public interface.
- **Library and editor:** all operations are a library without an interface. The panel is an extension of the editor. So a game can use
  the same operations while it runs: an endless world from a seed, digging, a map editor for players.
- **One ground for everybody:** renderer, Physis, plants, water and AI read the same heights and layers.
- **A real place (2026-12-30):** the developer downloads a file of heights, such as a GeoTIFF of Copernicus GLO-30 with a step of 30 m,
  picks a rectangle on it, and gets its relief in metres and true to scale. The reader knows where the file lies on the Earth, turns
  degrees into metres, fills holes in the data, and keeps the notice that the source asks for beside the project. Such data has mountains and valleys but no
  stones or ditches: rules add detail finer than the file, and the brushes do the rest. No connection to map services in the editor: they
  have keys, prices and terms that change without us. Which part of GeoTIFF is read, and by which pure Rust reader, is decided with M1.
- **Repeatable:** the same seed, rules and strokes give the same bytes on any number of workers.

## 5. Ground for more

**[owner]** What we leave out has to be possible for a developer. So nothing here may stand in the way of it:

- A developer's own source of heights, layers and plants can take the place of any step, tile by tile, also while the game runs.
- Tiles do not assume a flat world without an end: where a tile lies comes from its frame in space, which the renderer and Physis have.
- The size of the land is limited by memory and storage, not by the format.

## 6. Goals, to be measured

| | Goal |
|---|---|
| A stroke of a brush 100 m wide, until it is seen | the next frame |
| First shape of 4 by 4 km at 1 m | 5 s on four cores |
| Time in a frame of the running game without changes | next to nothing: tiles are only loaded |

## 7. Not here

Planets, data of the Earth that comes with the engine, downloads from map services, satellite pictures as textures, climate, living nature, cities and buildings, painting of textures, modelling of plants.

## 8. Order and tests

The [roadmap](roadmap.md) has the milestones. Tested are: undo of every operation back to the same bytes; the same bytes on 1, 2 and N
workers; no seams between tiles; rivers never run uphill; a painted place survives every slider; a project with every step replaced.
