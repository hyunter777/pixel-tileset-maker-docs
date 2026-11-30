# Painting with the Tile Palette

Maps are built with Unity's own **Tile Palette**. Every saved biome has a palette with its RuleTiles; the tiles
pick the right edge and corner piece as you paint.

![The Meadow palette](assets/images/palette-meadow.png)

## Set up a scene

The quickest way: **Tools ▸ Pixel Tileset Maker ▸ Create Map Setup** adds a Grid with the tilemaps below, a Props
parent and a camera that sorts by height. See [URP and 2D physics](urp-physics.md#map-setup). To set it up by hand:

1. **GameObject ▸ 2D Object ▸ Tilemap ▸ Rectangular** creates a Grid with one tilemap. Name it `Ground`.
2. Right-click the Grid ▸ **2D Object ▸ Tilemap ▸ Rectangular** again for a second tilemap, `Paths and water`.
3. Give the tilemaps' **Tilemap Renderer ▸ Order in Layer** these values:

| Layer | Order in Layer |
|---|---|
| Ground (or Floor indoors) | 0 |
| Paths, water, mud, rooms … | 1 |
| Cliff layers (made by the cliff brush) | 2 to 5 |
| Buildings (walls and roofs, Mode = Individual) | 10 |
| Props, units | 10 |
| Flames (set inside the flame prefabs) | 11 |

4. Open **Window ▸ 2D ▸ Tile Palette** and choose the biome's palette, for example **Meadow**.

## Paint

- Select the **Ground** tile and fill the whole `Ground` tilemap (the box fill tool, **U**, is fastest). Ground
  tiles scatter their variants evenly.
- Switch the active tilemap to `Paths and water` and paint **Path**, **Water**, **Mud** and the other sets. Each set
  joins to itself; where it meets nothing it shows its edge over the ground below.
- Water and indoor pools animate in Play mode.
- Paint **Bridge EW** (east-west) or **Bridge NS** (north-south) on the same tilemap as the water, across it. The water
  joins the bridge without a shore, the bridge animates with the water below it, and it has no collider, so
  characters cross it.

Indoor biomes work the same way: fill **Floor**, then on the second tilemap paint **Room Void** where the
outside is, **Room Wall** for walls, **Room Floor** inside, and **Room Pool** or **Corridor** where you need them.
Paint all the room sets on that **same tilemap**: a RuleTile only sees neighbours on its own tilemap, so walls,
floors and pools join correctly only when they share one.
The Dungeon and Lava Cave sample scenes show a finished layout set up this way.

## Props

Drag prefabs from the biome's `Prefabs/Props/`, `Prefabs/Wall/` and `Prefabs/Fx/` folders into the scene. Their
pivot is at the foot, so place them where they stand.

Props on the same sorting order should be sorted front to back by their height on the screen. Add **Pixel Tileset
Maker ▸ Sort By Y** to your camera (the sample scenes already have it), or set **Project Settings ▸ Graphics ▸
Transparency Sort Mode** to **Custom Axis** with axis **(0, 1, 0)** to apply it to every camera and the Scene view. Under URP the 2D Renderer ignores the camera's sort axis: run **Tools ▸ Pixel Tileset Maker ▸ Set URP 2D Renderer to Sort By Y** once (Create Map Setup and Add 2D Lights do it for you).

Outdoor biomes also have two waterfall prefabs, `waterfall` and `waterfall_wide`, in `Prefabs/Props/`. Place one
on a cliff face with its foot on the water below.

Flowers and reeds sway gently in Play mode, and the campfire burns. Both are flipbooks of the biome's own pixels.

## Scatter brush

Each outdoor biome has a **<biome> Scatter Brush** with its walk-over props (flowers, mushrooms, pebbles, shells and
the like). Pick it in the Tile Palette's brush list and paint on any tilemap of the Grid:

- Every cell inside the circle gets a random prop at the **Density** you set, nudged off the cell centre by up to
  **Jitter**, and flipped at random.
- Cells that already hold a prop, or that block movement (water, walls, cliff faces, trees), are skipped.
- Erase (**D**, or Shift-click) removes the brush's own props inside the circle; other props stay.
- Each stroke is one undo step.

The props go under the map's **Props** object. Change the list in the brush asset's Inspector to scatter other
prefabs.

## Pixel-perfect display

The tiles are 32 px. For a sharp result, use an orthographic camera and a size that maps whole pixels to the screen,
or add Unity's **Pixel Perfect Camera** with **Assets Pixels Per Unit = 32**.
