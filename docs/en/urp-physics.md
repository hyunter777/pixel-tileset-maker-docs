# URP and 2D physics

The package works in the **Built-in** render pipeline and in **URP with the 2D Renderer**. It has no compile-time
dependency on URP: the URP menu items find URP when it is installed and are greyed out when it is not.

## Map setup

**Tools ▸ Pixel Tileset Maker ▸ Create Map Setup** adds a ready Grid to the open scene:

| Object | What it is |
|---|---|
| **Ground** | Tilemap, Order in Layer 0 |
| **Paths and water** | Tilemap, Order in Layer 1, with a collider |
| **Buildings** | Tilemap for walls and roofs, rendered just below the props (order 8), with a collider |
| **Props** | Empty parent for prop prefabs |
| Camera | Gets **Sort By Y** (Custom Axis 0, 1, 0) |

Under URP it also adds a **Global Light 2D** if the scene has none, switches the map's sprites and tilemaps to
URP's lit sprite material so 2D lights shade them, and sets your 2D Renderer to sort by height (next section).

## Sort by height under URP

URP's **2D Renderer** does not use the camera's sort axis. Out of the box it sorts like a plain orthographic camera,
so props and characters on the same order do not overlap by height. **Tools ▸ Pixel Tileset Maker ▸ Set URP 2D
Renderer to Sort By Y** sets **Transparency Sort Mode** to **Custom Axis (0, 1, 0)** on every 2D Renderer of the
active URP asset. **Create Map Setup** and **Add 2D Lights to Flames** run it for you. It changes that Renderer
asset in your project (the Console names it), and you can set it back in the asset's Inspector.

## 2D lights (URP)

**Tools ▸ Pixel Tileset Maker ▸ Add 2D Lights to Flames (URP)** puts a warm point light on every lit torch,
brazier flame, candle and campfire in the open scenes. Lower the **Global Light 2D** intensity (for example to 0.35)
for a dark dungeon lit by its torches.

- The flames themselves keep the unlit material, so they always glow.
- Sprites and tilemaps that use Unity's default sprite material are switched to the lit one. A material you set
  yourself is left alone.

## Normal maps

Turn on **URP normal maps** next to **Save** in Biome Maker and save again. Every sprite texture of the biome gets a
normal map in `normals/`, set as the sprite's `_NormalMap` secondary texture. URP 2D lights with **Normal Maps**
turned on then light the edges of tiles, cliffs and props as raised shapes. The Graveyard preset has it on.

- The normal maps are made from each sprite's own shape and shading; nothing is added to the colour images.
- Turn the toggle off and save again to remove the secondary textures. Built-in rendering ignores them.

## Colliders

Each biome is saved with **2D colliders** on by default (the toggle is next to **Save** in Biome Maker).

| Blocks | Does not block |
|---|---|
| Water, room walls, room void, room pools | Ground, floor, paths, corridors, paving, mud, gravel, tall grass, flowers |
| Cliff faces and the plateau's west, east and north rims | Cliff tops inside the rim, stairs |
| Building walls and roofs, the market stall | Doors, windows, signs, chimneys |
| Solid props: trees, rocks, boulders, crates, barrels, fences, gravestones, and the like | Walk-over props: flowers, mushrooms, bones, shells, lily pads |

- Tile colliders cover whole cells and are merged by a **Composite Collider 2D** on each collision tilemap.
- A solid prop gets a **Box Collider 2D** around the base of the sprite, the part that stands on the ground.
- The cliff brush writes invisible blocking tiles on a **Cliff Collision** tilemap. Those cells have a tile with no
  image on purpose; leave them to the brush.
- You can walk onto a plateau only by its stairs. Its front edge above the faces stays open so a character on top can
  walk to the brink.

Turn **2D colliders** off and save again for a biome without colliders.
