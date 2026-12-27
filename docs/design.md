# World generator — design

Date: 2026-12-27. Status: **approved by the owner**. Decisions: [DECISIONS.md](../DECISIONS.md), order of
work: [roadmap.md](roadmap.md).

Marks: **[owner]** is what the owner decided; everything else is a proposal of the coordinator.

## 1. Intent

A small team gets a large, believable world without hundreds of hours of shaping it by hand, and can still correct it by hand.

- **[owner]** The main world for games is **our Earth**. A player who lands in a familiar place recognizes the **relief and the nature**.
- **[owner]** Invented planets, flat worlds and 2D maps as well.
- **[owner]** A world can be made by the developer in the editor, and by the player's machine when a game begins.
- **[owner]** The Earth is coarse, small forms are invented.
- **[owner]** The generator and **Physis work in tandem for a believable nature of the planet** (section 4): the generator says what the world
  is made of, Physis what happens in it, and each reads the other.
- **[owner]** A plugin of its own; sliders, nodes, and maps that the developer paints or imports.

- **[owner]** It has to be **believable and very fast**. For speed it may take liberties with nature (section 5).

- **[owner]** **The developer controls everything**, and leaves out what the game does not need (section 6).

**Not goals:** natural science; cities, roads and buildings; the Earth exact to the metre; a service on the internet; drawing; loading of places
(the engine does it); plates and ages of erosion while playing.

**It has failed if** nature is scenery, with rain that wets nothing and rivers that know of no rain; if the ground that is seen is not the ground that is driven on; if an update of the generator changes a world that
people have built in; if a game that does not use it pays for it; if a player's machine makes a world that cannot be played.

## 2. Approaches

| | What | For | Against |
|---|---|---|---|
| **A, chosen by the owner** | Coarse data for the whole Earth; finer data for places that the developer marks; the rest invented by rules | works without the internet, small, the same way serves invented planets | away from the marked places a mountain is recognized, a hill behind the village is not |
| B | The whole Earth at 30 m from a server | recognized everywhere | some 330 GB of heights for the land alone; a server, its cost and the internet for ever |
| C | Small forms put together from samples of real ground | the most natural mountains | seams and repetition; how good it gets is not known before |

A leaves room for both: B is another data source behind the same interface, C is one more node.

## 3. How a world is put together

```
 base            the developer's      detail             changes
 Earth data  or  maps and strokes  →  from the seed   →  players and Physis  →  the ground
 a draft         (stored, small)      (never stored)     (stored, only where
 (stored)                                                 something happened)
```

Each layer is laid over the one before. Everybody asks for the finished ground: renderer, Physis, AI, plants, water.

### 3.1 Shapes and addresses

- A **planet** is a cube laid on a sphere, six sides, each divided into four again and again. On the Earth 16 divisions of a side of
  about 10,000 km give tiles of some 150 m. A **flat world** is one side with an edge or endless; a **2D map** is a flat world of
  tiles or a line of heights seen from the side.
- A place is a side and two **32-bit whole numbers**, on the Earth about 2 mm a step. Rules read these numbers and never a
  float position, so a place has one address on every machine.
- Values at the edge of a side are worked out from the direction in space, so there is no seam and no pole that shows.

### 3.2 The base: the Earth

| Map | Step | Source to be used | Terms |
|---|---|---|---|
| Heights and sea floor | 460 m; also 1.8 km | GEBCO or ETOPO 2022 | public domain; CC0 |
| Heights of marked places | 30 m | Copernicus DEM GLO-30 | free, with a notice; read again before use |
| Forest, grass, desert, ice, water | averaged to 460 m | ESA WorldCover | CC BY 4.0 |
| Climate | 1 km | Köppen-Geiger maps of Beck and others | CC BY 4.0 |
| Rivers and lakes | lines | worked out from the heights, checked against a free set (Natural Earth is the candidate, its terms not checked yet) | |

Not to be used without permission: WorldClim, and HydroSHEDS unless its terms turn out to allow it.

- Heights at 460 m take 7.5 GB raw and at 1.8 km about 0.5 GB; a place of 100 by 100 km at 30 m takes 22 MB. Compression is measured.
- The data is **no part of the repository or of the plugin**. A tool turns the files that a developer has downloaded into a package
  for the engine: resampled to the cube, compressed, in tiles, with the notices of its sources in it. Whether ready packages are
  offered for download is asked when the tool works.
- Built-up land becomes what is around it, by climate.
- A river has to run downhill after resampling: its bed is lowered until it does, and coarse data never leaves a lake on a slope.
- Real size by default. A smaller Earth is a number: distances shrink, and heights by a number of their own.

### 3.3 The base: an invented world

The **draft** makes the same maps as the Earth has:

1. Plates that move, and from them continents, seas, ranges and island arcs.
2. Erosion and rivers: water runs downhill, cuts valleys, fills basins and leaves plains.
3. Climate: from Physis, which runs the air of the planet over this ground (section 4.1). Without it a simple rule: latitude, height,
   prevailing wind and distance to the sea.
4. Biomes from climate and ground, in the same classes as the Earth.

| | Fast, on the player's machine | Careful, in the editor |
|---|---|---|
| Cells for a planet of the Earth's size | about 8 km, 8 million | about 2 km, 130 million |
| Time, to be measured | 10 s on four cores | minutes, can be stopped, goes on in the background |
| If it comes out badly | checked, another try, at most a few, then the best one with a warning | the developer sees it and changes it |

Checks of a fast world: the share of land that was asked for, somewhere to begin, no single biome over everything unless wanted. A game can add its own.
The two do not give the same planet from one seed, and the interface says so: a world keeps which of the two made it.

### 3.4 Detail

Rules make what is finer than the base, level by level, down to about 1 m:

- They read the slope, the height, the climate and the biome: scree in dry mountains, dunes with the wind, hills and streams in the taiga.
- **The base stays true:** what a level adds is zero on average over a cell of the level above, so the mountain keeps its shape and height.
- Each level has a largest height that it may add. So a tile knows its bounds before it is made, which the renderer needs for what is
  hidden and behind the horizon.
- A tile needs only its address, the base and the seed, never a neighbour that was made before.
- **Places for plants and stones** come from the same rules: a kind, a place, a turn and a size. The renderer draws them, Physis
  gets those with a body.

**CPU and GPU.** The CPU makes the ground down to the step on which bodies stand, about 1 m; it is the only truth, and the renderer
gets those tiles. The GPU adds unevenness of a few centimetres that no wheel feels. No result comes back from the GPU, so replays and
network games stay exact.

## 4. In tandem with Physis

The generator owns **what is there**: heights, rock and soil, river beds, kinds of plants. Physis owns **what happens**: air, water, snow,
heat, movement. Neither does the work of the other.

### 4.1 While a world is made

```
 heights and seas ─► Physis S23: typical days of each season ─► mean rain, temperature, wind, seasons
        ▲                                                             │
        └── erosion, rivers, soil, biomes ◄───────────────────────────┘      one or two rounds
```

So rain falls where wind meets a mountain, the desert lies behind it, the river begins where it rains, and forest stands where
there is enough water. S23 is coarse, some 25,000 cells, and runs on the CPU with the same result everywhere; that it is cheap enough
for the fast mode is to be measured. **For the Earth** the real climate map is given and always wins; Physis makes only the weather around it.

### 4.2 While the game runs

| The generator gives Physis | For |
|---|---|
| Heights, seas, river beds with their slope and usual flow | S8b, S23, collision |
| Soil: hardness, friction, how fast water sinks in | S14, vehicles, puddles and mud |
| Roughness and warmth of the ground, forest or sand | wind near the ground (S3), S22, S23 |
| Plants: how dry and how easily they burn, how stiff | S9 fire, S19 wind in the trees |

| Physis gives back | What nature does with it |
|---|---|
| Rain and melting snow in the land above a river | the river rises, floods and falls again |
| Snow and frost | white ground and ice, higher up first; gone in spring |
| Wet or dry for long | mud, puddles, green or yellow grass, cracked ground, danger of fire |
| Fire, flood, storm | burnt or broken plants, which grow again over game time |
| Tracks, craters, washing out | changes of the ground (4.3) |

**State of nature.** For this each cell of S23 and, near players, each tile keeps a few numbers: water in the soil, height of snow,
growth of plants, burnt. They change slowly, lie on the ground as a layer, and never move a rock or a tree. Far away only the coarse
numbers go on. When a player comes near, the tile starts from them, so a valley where it rained for a week is wet on arrival.

**Without Physis,** or with those solvers off, the world stands as it was made, with seasons by date. A 2D game or a small one needs no
more. Each row of the tables can be missing by itself.

**Order in a frame.** Physis reads the ground and the state of the frame before; the generator takes what Physis gave for the next. So there is
no circle inside of a frame, and a replay stays exact.

### 4.3 Changes of the ground, by players and by Physis

- Physis changes the ground where its solvers run: tracks and craters, digging and snow (S14), washing out by water (S8b),
  later the weather of a planet (S22, S23). The generator does not solve physics.
- A change is a difference of height and of material on tiles, handed over as an input of the frame, so a replay has it too. It is kept in
  the save of the game. The finished ground goes to everybody at once.
- Tiles without changes take no room. A budget limits the rest: the oldest slight changes, such as tracks, fade out first; what
  a game marks as lasting never does.
- Washing out by water runs only near players and only if a game wants it. A river does not dig for years on the far side.
- Caves and overhangs are not heights. They are the SDF regions of the renderer (C2) and are left out here at first.

## 5. Speed before exactness

**[owner]** This is no attempt at real life: **the player has to believe it**. So the question for each part is whether a player would
notice, not whether it is right. What nobody notices is not worked out.

What makes a player believe, in this order:

1. **Things fit together:** rivers run downhill, forest stands where it is wet, snow lies on top, nothing floats.
2. **Causes have effects that are seen:** it rained, so there is mud and the river is high.
3. **The world remembers:** what was burnt or dug is still so on return.
4. **It never stands quite still:** wind, clouds, water, seasons.
5. **No place repeats** in a way that is seen.

A cheap trick that does this is better than a solver. A solver of Physis is used where it runs anyway, or where a trick is seen through.

**Budgets,** goals to be measured on a processor with four cores, for a planet of the Earth's size:

| What | Goal |
|---|---|
| Nature and its state while playing, all on the CPU | 0.3 ms a frame on average, 1 ms at most |
| Tiles of ground | on workers beside the game, never waited for; a coarser form is shown until they come |
| A fast world on the player's machine | 10 s, with the climate |
| State of nature in the picture | a few more reads in the material of the ground, no pass of its own |
| All of it off | nothing |

A part that breaks its budget is simplified or done less often, before the budget is raised.

**Liberties taken:**

| In nature | Here |
|---|---|
| Water flows down the whole river | a river is a tree of lines with one number each, its level: rain above it arrives later, by length. Water that really flows (S8b) only near a player and only in a flood |
| Every place changes all the time | a tile near players is brought up to date when it is seen, in one step from the time that has gone by; far away only the coarse cells go on, a few in each frame |
| Snow piles up, soil soaks | one number for a place; the material shows it. Heights change only where something drives, digs or washes out |
| Forest burns tree by tree | fire goes from cell to cell; trees of a burnt cell are drawn burnt |
| Years of weather form a climate | a few typical days of each season, at the coarsest step, one or two rounds |
| Ages of erosion | a direct solution along the rivers instead of many small steps; fine valleys come from the rules of the detail |
| Plants grow | a number for the cell chooses size and color |

**Levels:** off, `Low`, `Medium`, `High`: they change how near nature is exact and how often it goes on, never which world it is, so that players
with different machines stand in the same place. Whatever touches the game, such as the level of a river, is the same in all of them.

## 6. For the developer

1. New world → **Earth**, **planet**, **flat world**, **2D map**.
2. Earth: mark places for finer data on a map; choose real size or smaller. Planet: size, share of water, mountains, temperature, age, seed.
3. The world turns in view while the sliders move: a coarse draft at once, the careful one when they rest.
4. Corrections: paint heights, biomes and rivers, or put a map in place of one. Painted places are kept when a slider moves later.
5. Whoever wants more opens the nodes: the whole of 3.3 and 3.4 is a graph in the shared graph editor, with its own set of nodes, and a
   program can add nodes.

**Nothing is forced.** The developer decides about each part by itself, and the plugin never turns on what was not asked for:

| Part | Choices |
|---|---|
| Base | the Earth, a draft, own maps, flat |
| Detail | all rules, some of them, own ones, none |
| Climate | from Physis, the simple rule, painted, one for all |
| Rivers, seasons, snow, wet and dry, fire, growing again | each on or off, by itself, for the world or for a region |
| Changes of the ground | by players, by Physis, both, none; what is kept in a save and for how long |
| Numbers | every one has a default and can be set: how fast grass turns yellow, how high a river may rise |

- **What the developer sets wins** over the generator and over Physis: a painted river stays where it is, a region can be kept dry or in winter.
- While the game runs the program can do the same: start a flood, stop a fire, make it spring.
- What is off costs no time and no memory, and what a game leaves out while building is not in it.
- Parts can do without each other. Where one needs another, the editor says so and turns on nothing by itself.
- Few choices at first sight: a new world starts from a template (**only the ground**, **living nature**, **2D**), and the rest is one step deeper.

Without the editor everything works from a text file and the public interface; the editor is one user of it.

## 7. Rules

- **One seed, one world:** the same bytes on 1 and N workers, in any order of visits, on every platform. Whole numbers and the functions of
  `pragma.component-math`; no platform sine, no order of a hash map, no clock.
- **Old worlds stay.** A world keeps the version of each node it was made with. From 1.0 on a node that changes its result gets a new version, and
  the old one stays. Before 1.0 there is no such promise, and a world says so.
- **Time is bounded.** Tiles are made on the pool of `pragma.core` under a budget for each frame; what is not ready shows its coarser
  form. No allocation in a steady state.
- **No panics.** Typed errors, limits checked before memory is taken. Files are not trusted: a broken package gives an error, not a wrong world.
- Pure Rust, no `unsafe`.

## 8. Parts and borders

| Crate | What |
|---|---|
| `pragma_worldgen` | addresses, layers, rules, draft; needs only math and core |
| `pragma_worldgen_data` | the tool that makes packages from files, and their reader |
| `pragma_worldgen_plugin` | gives the ground to renderer, Physis, AI and the engine; the graph nodes |

What the others have to offer, to be agreed with them:

- **Renderer C1, C1b:** tiles given from outside with bounds and materials; partial updates. **C3:** plants from a list of places. **C4:** rivers, lakes and seas.
- **Physis:** a height field on tiles in a frame of the planet, with changes at run time; S14 hands out its changes and takes the base as input.
  S23 reads climate, seas and heights, can be run ahead before a game and gives the means of those days; the tables of 4.2 as fields.
- **Engine and runtime:** which places are needed, the budget of memory, the save of changes. **Graph model:** a domain for worlds.

## 9. Order

In [roadmap.md](roadmap.md). The Earth comes before invented worlds because it is the main case, and because it shows whether
detail looks right: there is something to compare with.

## 10. Tests

**Believed or not:** people who do not know the project look at pictures and a short flight and say what looks wrong; the list is
worked off from the top. A difference that nobody names is no fault. Everything else is checked by the machine:

Equality of bytes over workers, orders and platforms; joins at the edges of sides and tiles; downhill rivers; the average that a detail level leaves unchanged;
bounds that hold; broken and too large files; a thousand seeds; time and memory of a tile, a draft and a flight at speed. Pictures at 1920 by
1080, on the Earth beside real ones.

## 11. Left to the builder

Which plate and erosion methods; the form and compression of tiles; the first set of nodes; the size of tiles; how many tries a fast world has.

## 12. Risks

- **Physis comes late:** S14 in its M15, S8b and S22 in M10, S23 in M16. Until then the simple rule for climate and seasons by date stand in,
  and M3 and M4 are finished in full only with those solvers. The tables of 4.2 are agreed early, so that nothing is built twice.
- **Nature that swings out of bounds** over years: all rivers dry, everything snow. Tested over 100 years of game time; the climate map pulls it back.
- **Detail that looks invented.** The largest one. M2 compares with real places; if rules are not enough, samples (approach C) come as a node.
- **Rivers on coarse data** in plains and deltas, where 460 m say little. Lines from a free set lead them there.
- **The speed of flight:** low and fast over ground needs many tiles a second. Measured in M1.
- **Keeping old versions** costs code that is never deleted. Few, well chosen nodes at 1.0.
