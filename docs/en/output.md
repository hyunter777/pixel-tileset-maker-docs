# What a save writes

**Save** and **Save as** write one folder per biome: `Assets/PixelTilesetStudio/Biomes/<name>/`. Saving again
rewrites the same files and updates the existing assets in place, so tilemaps, palettes and scene objects that use
them keep working and show the new look.

## Ready to use in Unity

| Path | What it is |
|---|---|
| `Tiles/<name> <set>.asset` | One RuleTile per set (Ground, Path, Water, …). Paint these. |
| `Palette/<name>.prefab` | A Tile Palette holding all the RuleTiles. It appears in **Window ▸ 2D ▸ Tile Palette**. |
| `<name> Cliff Brush.asset` | The cliff brush for this biome. See [Cliffs and stairs](cliffs.md). |
| `<name> Scatter Brush.asset` | Outdoor biomes: the scatter brush, loaded with the biome's walk-over props. See [Painting](painting.md#scatter-brush). |
| `Cliff Set.asset` | The cliff pieces the brush places (tops, faces, shadows, stairs). |
| `Prefabs/Props/` | One prefab per prop, with a SpriteRenderer and a foot pivot. Flowers and reeds sway; the campfire burns. Outdoors this includes the two waterfalls. |
| `Prefabs/Building/` | Outdoor biomes: door, windows, chimney, market stall and sign board. See [Buildings](buildings.md). |
| `Prefabs/Wall/` | Wall or cliff decorations. Indoor biomes also get `wall_torch_lit`, a torch with its flame. |
| `Prefabs/Fx/` | Animated flames: brazier, candle and wall torch indoors, the campfire flame outdoors. |

The RuleTiles are a Pixel Tileset Maker RuleTile type (`BiomeRuleTile`). They work like Unity's RuleTile and also
spread random variants evenly over the map.

## Source images

| Path | What it is |
|---|---|
| `blob47.png`, `blob47_water_f*.png` | Path and water atlases (one per water frame). |
| `paving47.png`, `mud47*.png`, `gravel47*.png`, `tallgrass47*.png`, `flowers47*.png` | The other 47-tile sets and their variants (`flowers47` is the Grass Patch set). |
| `dfloor.png`, `dwall47*.png`, `dvoid47.png`, `dwater47_f*.png`, `dover.png` | Indoor room sets. |
| `cliff_top.png`, `cliff_face.png`, `cliff_shadow.png`, `cliff_stair.png` | Cliff pieces. |
| `bridge.png` | Outdoor biomes: 16 east-west and 16 north-south bridge pieces over each water frame. |
| `normals/` | Only with **URP normal maps** on: a normal map for each sprite texture, at the same path. |
| `building/` | Wall and roof sheets (16 pieces each, 8 columns) and the building prefabs' images. |
| `mat/` | Ground base tiles, variants and small decals. |
| `props/`, `wall/`, `fx/` | Prop, wall decoration, flame and sway frame images. |
| `sprites.json`, `*.json` | Slicing data and tile order for each image. |
| `biome.json` | The biome itself: 24 colours, styles, values, seed and the props left out or added. Biome Maker opens this. |

All images are 32 pixels per unit, Point filtered, uncompressed and without mipmaps. Each 47-tile atlas has 8 columns,
one tile per join, in ascending join order. Wall and roof sheets hold piece *n* for the neighbour mask *n*
(north 1, east 2, south 4, west 8).

## Using the images elsewhere

The PNG files are plain sprite sheets. To use them outside Unity's Tile Palette, read the tile order from the JSON
file next to each atlas. **Export PNG sheet…** in Biome Maker packs every set into one PNG with a JSON index.

## Deleting a biome

Delete its folder in the Project window. Tilemaps that used its tiles show empty cells.
