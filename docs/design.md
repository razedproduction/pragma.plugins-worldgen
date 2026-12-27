# Design

Status: **first outline** (2026-12-27). What the owner decided is in [DECISIONS.md](../DECISIONS.md). The rest is a proposal, and
numbers come from measurement.

## 1. Two scales

Nobody can store a planet in full detail, and nobody can work it out at once.

**The draft** covers the whole world and is made once, in the editor or when a world is created:

1. Plates, and from them continents, seas and mountain ranges.
2. Erosion by water: valleys, rivers and lakes that flow downhill to a sea or a basin.
3. Climate from latitude, height, the prevailing wind and the nearness of the sea.
4. Biomes from climate and ground: desert, forest, tundra, ice.

Its result is a set of maps: heights, water, climate, biomes. They are assets and can be stored, painted and replaced.

**The detail** is made near the players from the draft and the seed: small forms of the ground, rocks, places for plants. It
fades in with the levels of the terrain, from orbit down to the ground. It is not stored. Changes by players are kept apart
and laid over it.

## 2. Rules

- **The same seed gives the same world,** whatever the order in which places are visited, the number of workers and the platform.
  A place depends on the seed, the version of the generator and its position, never on its neighbours having been made before.
- **A new version of the generator must not change an old world.** A world names the version it was made with.
- **One ground for everybody.** Picture, collision and navigation read the same heights. If the detail is made on the GPU, the CPU
  has to find the same numbers near the player.
- **Shape is an input.** Sphere, plane and 2D map share the steps; only the mapping differs. A sphere has no seams and no poles that show.
- **Time is bounded.** Detail is made under a budget for each frame. What is not ready shows its coarser form.
- **No panics,** typed errors, limits checked before memory is taken.

## 3. For the developer

- Sliders: size, share of water, mountains, temperature, age, seed.
- Nodes in the graph editor shared with materials and animation, for whoever wants more.
- Any map can be painted or imported, real data for one, and the generator fills in the rest.

## 4. Not here

- Plates and erosion while the game runs. Physis changes the ground near the player.
- Cities, roads and buildings: a plugin of their own.
- Drawing. The renderer draws terrain and planets.
- Loading and unloading of places: the engine does it.

## 5. Open questions

- Is the detail made on the CPU or the GPU? It decides how the second rule of "one ground" is kept.
- The form and the size of the maps, for planets from a small moon to the size of the Earth.
- Noise: `pragma.component-math` leaves it out on purpose. Here, or a crate of its own?
- A public name in the Greek line of the ecosystem.
