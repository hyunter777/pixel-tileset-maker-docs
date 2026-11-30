# Quick start

## 1. Install

1. Make sure the project has the **2D Tilemap Extras** and **2D Sprite** packages (Window ▸ Package Manager). A new
   Unity 2022.3 or Unity 6 project made from the 2D template already has both.
2. Import the Pixel Tileset Maker package. Everything goes into `Assets/PixelTilesetStudio/`.

## 2. Open a sample scene

Open `Assets/PixelTilesetStudio/Samples/Scenes/Meadow.unity`. It is a small map built only from the Meadow biome's
RuleTiles, cliff brush and prop prefabs. Every preset biome has a scene of its own, with its own layout, plus
**Village** and **Regenerate Demo**: 12 scenes in all. See [Sample scenes](samples.md).

![The Meadow sample scene](assets/images/scene-meadow.png)

## 3. Make your own biome

1. Choose **Tools ▸ Pixel Tileset Maker ▸ Biome Maker**.
2. On the left, pick a preset, for example **Meadow**. The centre shows a map made from the generated tiles.
3. On the right, click a palette swatch and change its colour, or type a new **Seed**. The preview regenerates.
4. Click **Save as**, give the biome a name and confirm. It appears under **My biomes**.

The save writes a folder in `Assets/PixelTilesetStudio/Biomes/<name>/` with the tiles, a Tile Palette and prefabs.
See [What a save writes](output.md).

## 4. Generate a map

After **Save**, press **Generate Map…** in the Biome Maker's status bar (or **Tools ▸ Pixel Tileset Maker ▸ Generate
Map**). Pick a size and a seed, turn on **River** or **Village** if you like, and press **Generate**. You get a
playable map of ordinary tilemaps and prefabs. See [Generate a map](map-generator.md).

## 5. Paint a map

1. Choose **Tools ▸ Pixel Tileset Maker ▸ Create Map Setup**. It adds a grid with the ground, paths-and-water and
   buildings tilemaps, a Props object and a camera that sorts by height.
2. Open **Window ▸ 2D ▸ Tile Palette** (or **Tile Palette** in the Biome Maker's status bar) and pick your biome's
   palette.
3. Pick the **Ground** tile and fill the area on **Ground**, then paint **Path**, **Water**, **Bridge EW** /
   **Bridge NS** and the other sets on **Paths and water**. Edges join by themselves.

See [Painting with the Tile Palette](painting.md) for layers and sorting, and [Cliffs and stairs](cliffs.md) for raised
ground.

## 6. Change it later

Open the biome again in Biome Maker, change it and click **Save**. The same folder is written again, so maps built
with it pick up the new look. The **Regenerate Demo** scene shows this: see [Sample scenes](samples.md).
