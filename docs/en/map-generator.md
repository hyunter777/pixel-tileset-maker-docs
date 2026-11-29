# Generate a map

**Tools ▸ Pixel Tileset Maker ▸ Generate Map** builds a complete, playable map from a saved biome in one click. The
result is ordinary tilemaps and prefabs in your open scene, so you can keep painting on it with the Tile Palette, the
cliff brush and the scatter brush.

![A generated meadow map](assets/images/mapgen-meadow.png)

## Use it

1. Open **Tools ▸ Pixel Tileset Maker ▸ Generate Map**.
2. Pick a **Biome**. Every saved biome is listed; indoor biomes are marked **(indoor)**.
3. Set the **Width** and **Height** in cells and a **Seed**, or press **Random**.
4. Press **Generate**. **Again (next seed)** makes the next variation.

With **Replace the last generated map** on, Generate and Again swap the previous result for the new one. Each
generation is a single undo step (**Ctrl+Z**).

## Outdoor maps

| Slider | What it changes |
|---|---|
| **Water** | Number and size of ponds |
| **Trees** | How densely trees fill the open ground |
| **Props** | Rocks, flowers, fences and the biome's other props |
| **Cliffs** | Plateaus with cliff faces and a stair |
| **Patches** | Flowers, tall grass, gravel and mud patches |

Paths run from the map edges to a crossing near the middle. Ponds get lily pads in biomes that have them.

## Indoor maps

| Slider | What it changes |
|---|---|
| **Rooms** | Number of rooms (2 to 9) |
| **Pools** | Chance of a water or lava pool in a room |
| **Props** | Crates, barrels, pillars, braziers and the biome's other props |

Rooms are joined by corridors two cells wide. Walls get torches and the biome's wall decorations.

## Every map can be walked

The generator checks every map before it hands it over. Every walkable cell can be reached from every other one:
a pond, plateau or prop that would cut off part of the map is left out. The window's report line says how many
cells are walkable and how many props were left out.

With the biome saved with **2D colliders** on (the default), water, walls, cliff faces, plateau rims and solid
props block movement, and paths, floors and stairs do not. See [URP and 2D physics](urp-physics.md).

## Change it afterwards

- Paint over any cell with the Tile Palette; the RuleTiles fix their edges.
- Add or remove plateaus with the biome's cliff brush. See [Cliffs and stairs](cliffs.md).
- Add flowers, mushrooms and pebbles with the scatter brush. See [Painting with the Tile Palette](painting.md#scatter-brush).
- Delete or move any prop under **Props**.
