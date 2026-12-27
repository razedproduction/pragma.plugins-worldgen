# Decisions

A decision changes only through a new entry with a reason. The old one stays and is marked "superseded by #N".

| # | Decision | Choice | Why | Date |
|---|---|---|---|---|
| 1 | A plugin of its own (accepted) | The generator is a plugin of the pragma engine in this repository. It belongs neither to the renderer nor to Physis, uses their public interfaces, and none of them depends on it | The owner's decision. A game without it pays nothing, and a developer can use another generator. The renderer draws land and Physis moves things on it; neither should decide how it was formed | 2026-12-27 |
| 2 | Two scales (accepted) | A draft of the whole world, made once and stored as maps, and detail near the players that is made from the seed and never stored. Only changes by players are saved | A planet in full detail fits into no memory; detail alone gives no rivers, climate or continents, which need the whole world | 2026-12-27 |
| 3 | Not only planets (accepted) | Planets, flat worlds and 2D maps come from the same steps | The engine is for all kinds of games | 2026-12-27 |
| 4 | The developer's maps come first (accepted) | Sliders for a start, nodes for more; any map can be painted or imported, and the generator fills in the rest | A generator that cannot be corrected by hand is of little use for a game with a story | 2026-12-27 |
