# Quick start

## 1. Install

1. Make sure the project has the **2D Tilemap Extras** and **2D Sprite** packages (Window ▸ Package Manager). A new
   Unity 6 project made from the 2D template already has both.
2. Import the Pixel Tileset Maker package. Everything goes into `Assets/PixelTilesetStudio/`.

## 2. Open a sample scene

Open `Assets/PixelTilesetStudio/Samples/Scenes/Meadow.unity`. It is a small map built only from the Meadow biome's
RuleTiles, cliff brush and prop prefabs. Lava Cave, Dungeon, Desert, Autumn Forest and Snowfield have a scene each.

![The Meadow sample scene](assets/images/scene-meadow.png)

## 3. Make your own biome

1. Choose **Tools ▸ Pixel Tileset Maker ▸ Biome Maker**.
2. On the left, pick a preset, for example **Meadow**. The centre shows a map made from the generated tiles.
3. On the right, click a palette swatch and change its colour, or type a new **Seed**. The preview regenerates.
4. Click **Save as**, give the biome a name and confirm. It appears under **My biomes**.

The save writes a folder in `Assets/PixelTilesetStudio/Biomes/<name>/` with the tiles, a Tile Palette and prefabs.
See [What a save writes](output.md).

## 4. Paint a map

1. In a scene, create a tilemap: **GameObject ▸ 2D Object ▸ Tilemap ▸ Rectangular**.
2. Open **Window ▸ 2D ▸ Tile Palette** and pick your biome's palette in the palette list.
3. Pick the **Ground** tile and fill the area, then paint **Path**, **Water** and the other sets on a second tilemap
   above it. Edges join by themselves.

See [Painting with the Tile Palette](painting.md) for layers and sorting, and [Cliffs and stairs](cliffs.md) for raised
ground.

## 5. Change it later

Open the biome again in Biome Maker, change it and click **Save**. The same folder is written again, so maps built
with it pick up the new look. The **Regenerate Demo** scene shows this: see [Sample scenes](samples.md).
