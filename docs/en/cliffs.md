# Cliffs and stairs

Each biome has a **cliff brush** for raised ground. You paint plateau cells; the brush works out every cliff top,
face piece, cast shadow and stair from the shape and places them for you.

![A cliff made with the brush](assets/images/cliff-demo.png)

## Paint a plateau

1. The scene needs a Grid with at least one tilemap (see [Painting with the Tile Palette](painting.md)), and that
   tilemap must be the active target in the Tile Palette.
2. In the Tile Palette, open the brush list under the palette and pick **<biome> Cliff Brush**, for example
   **Meadow Cliff Brush**. Its **Cliff Set** already points at the biome.
3. Leave **Mode** on **Plateau** and paint, or drag a box with the box fill tool (**U**). Erase (**D**, or Shift-click)
   removes plateau cells.

The brush keeps its own four tilemaps under the Grid: **Cliff Shadow**, **Cliff Face**, **Cliff Top** and
**Cliff Stair** (Order in Layer 2 to 5). Leave them to the brush; painting on them by hand is overwritten on the next
stroke.

## Add stairs

1. Set **Mode** to **Stair**.
2. Click a cell on the plateau's **front (bottom) edge**. A stair is 2 cells wide: the cell you click and the one to
   its right. Both must be front-edge plateau cells.
3. A new stair that overlaps another replaces it. Erase in Stair mode removes a stair.

Stairs that no longer fit (for example after you erase the plateau under them) are dropped automatically.

## Change the look

The cliff art comes from the biome's palette. Change the colours in Biome Maker and **Save**; cliffs already placed
with the brush pick up the new pieces.

## Use another biome's cliffs

Pick another biome's cliff brush, or set **Cliff Set** to another biome's `Cliff Set.asset`. Each Grid keeps one set
of cliff layers, so use one cliff brush per Grid.
