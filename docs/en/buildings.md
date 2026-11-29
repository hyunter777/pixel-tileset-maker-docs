# Buildings

Every outdoor biome is saved with a small building kit in its own palette: three wall styles, two roof styles,
a door, two windows, a chimney, a market stall and a sign board. Houses use the same top-down view and 32 px grid as
the rest of the biome.

![A village built from the kit](assets/images/village.png)

## The pieces

| Piece | Where it is | How to use it |
|---|---|---|
| **Wall Timber**, **Wall Plank**, **Wall Stone** | Tiles in the biome's Tile Palette | Paint the front of a house, one or more rows high |
| **Roof Shingle**, **Roof Thatch** | Tiles in the biome's Tile Palette | Paint the roof above the wall rows |
| **door**, **window**, **window_shutters** | `Prefabs/Building/` | Drop onto the wall |
| **chimney** | `Prefabs/Building/` | Drop onto the roof |
| **market_stall**, **sign_board** | `Prefabs/Building/` | A stall in the square, a sign beside a door |

The wall and roof tiles pick their own pieces as you paint: a corner post or quoin at each end, a stone plinth on
the bottom row, a shadow under the eave, a ridge on the top roof row, an eave on the bottom roof row and a gable
board at each end.

## Build a house

1. Use **Tools ▸ Pixel Tileset Maker ▸ Create Map Setup**, or add a tilemap named **Buildings** with
   **Mode = Individual** and **Order in Layer = 8**, just below props (10), so doors, windows and signs always draw over the walls in Built-in and URP 2D.
2. In the Tile Palette, pick the biome's palette and the **Buildings** tilemap.
3. Paint a block of roof, for example 5 cells wide and 3 high, then a block of wall right below it, 5 wide and 2 high.
4. Drag a **door** onto the bottom wall row so its foot sits on the bottom edge of the wall, then add windows and a
   chimney.

Walls and roofs of different styles can be mixed on one map. Each style joins only to wall or roof tiles, so two
houses side by side get their own end pieces when a gap of one cell separates them.

## Collisions

With **2D colliders** on, wall and roof cells block movement, so a character walks around a house. Doors, windows,
signs and chimneys are decoration only; add your own trigger to a door to enter a building. The market stall blocks
at its counter.
