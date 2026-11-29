# Pixel Tileset Maker

Pixel Tileset Maker is a **biome tileset generator for Unity 6**. You pick a biome, change its 24 palette colours, its
seed and a few edge values, and the Biome Maker window builds a complete 32 px top-down tileset in a couple of
seconds. Save it, and you get RuleTiles, a Tile Palette, prop prefabs and a cliff brush, ready to paint maps with
Unity's own Tile Palette.

![The Biome Maker window](assets/images/biome-maker.png)

## What ships with the package

- **The Biome Maker window** (**Tools ▸ Pixel Tileset Maker ▸ Biome Maker**): live preview, 24-slot palette, seed,
  edge and water values, prop selection, save. See [Biome Maker](biome-maker.md).
- **6 preset biomes, already saved:** Meadow, Snowfield, Autumn Forest and Desert (outdoor), Dungeon and Lava Cave
  (indoor). See [The preset biomes](biomes.md).
- **Ready Unity assets for each biome:** autotiling RuleTiles (47 joins each), a Tile Palette, prop, flame and wall
  decoration prefabs, and a cliff set. See [What a save writes](output.md).
- **A cliff brush** that lays out cliff tops, faces, shadows and stairs while you paint plateau cells. See
  [Cliffs and stairs](cliffs.md).
- **7 sample scenes:** one per biome and one that shows a saved biome updating after you change it. See
  [Sample scenes](samples.md).

The package makes **tiles and props**. You build maps with Unity's Tile Palette; there is no separate map editor.

## Start here

1. Follow the [quick start](quick-start.md): open a sample scene, then make your own biome.
2. Paint a map with [Painting with the Tile Palette](painting.md).
3. Add raised ground with [Cliffs and stairs](cliffs.md).

## Tested environment

- Unity **6000.0.47f1** or newer (Unity 6).
- The **2D Tilemap Extras** (`com.unity.2d.tilemap.extras`) and **2D Sprite** (`com.unity.2d.sprite`) packages, both
  included in Unity's 2D template.
- The Built-in render pipeline.
- Pixel contract: 32 pixels per unit, Point filtering, no compression, no mipmaps.
