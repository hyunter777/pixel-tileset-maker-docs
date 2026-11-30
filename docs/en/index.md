# Pixel Tileset Maker

Pixel Tileset Maker is a **biome tileset generator for Unity 2022.3 LTS and Unity 6**. You pick a biome, change its 24 palette colours, its
seed and a few edge values, and the Biome Maker window builds a complete 32 px top-down tileset in a couple of
seconds. Save it, and you get RuleTiles, a Tile Palette, prop prefabs and a cliff brush, ready to paint maps with
Unity's own Tile Palette.

![The Biome Maker window](assets/images/biome-maker.png)

## What ships with the package

- **The Biome Maker window** (**Tools ▸ Pixel Tileset Maker ▸ Biome Maker**): live preview, 24-slot palette with
  palette import and moods, ground, path, tree and wall styles, seed, edge and water values, prop selection, save.
  See [Biome Maker](biome-maker.md).
- **10 preset biomes, already saved:** Meadow, Snowfield, Autumn Forest, Desert, Swamp, Graveyard, Ancient Ruins
  and Coast (outdoor), Dungeon and Lava Cave (indoor). See [The preset biomes](biomes.md).
- **Ready Unity assets for each biome:** autotiling RuleTiles, a Tile Palette, prop, flame and wall decoration
  prefabs, a cliff set and, outdoors, a building kit and a scatter brush. See [What a save writes](output.md).
- **A one-click map generator** for outdoor maps and multi-room indoor maps, every cell reachable. See
  [Generate a map](map-generator.md).
- **Brushes:** a cliff brush that lays out cliff tops, faces, shadows and stairs, and a scatter brush for flowers and
  small props. See [Cliffs and stairs](cliffs.md) and [Painting with the Tile Palette](painting.md#scatter-brush).
- **Buildings:** walls, roofs, door, windows, chimney, market stall and sign in each outdoor biome's colours. See
  [Buildings](buildings.md).
- **2D colliders and URP 2D lights:** walls, water, cliffs and solid props block; torches light the dungeon under
  URP. See [URP and 2D physics](urp-physics.md).
- **12 sample scenes:** one per biome, a village, and one that shows a saved biome updating after you change it.
  See [Sample scenes](samples.md).

## Start here

1. Follow the [quick start](quick-start.md): open a sample scene, then make your own biome.
2. Generate a map with [Generate a map](map-generator.md), or paint one with [Painting with the Tile Palette](painting.md).
3. Add raised ground with [Cliffs and stairs](cliffs.md).

## Tested environment

- Unity **2022.3 LTS** (tested 2022.3.57f1) or **Unity 6** (tested 6000.0.47f1 and 6000.4.1f1).
- The **2D Tilemap Extras** (`com.unity.2d.tilemap.extras`) and **2D Sprite** (`com.unity.2d.sprite`) packages, both
  included in Unity's 2D template.
- The Built-in render pipeline, or URP with the 2D Renderer (URP tested on Unity 6).
- Pixel contract: 32 pixels per unit, Point filtering, no compression, no mipmaps.
