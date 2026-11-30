# Sample scenes

`Assets/PixelTilesetStudio/Samples/Scenes/` holds 12 scenes. Each map is built only from what a biome save writes:
its RuleTiles, its cliff brush and its prefabs.

| Scene | What it shows |
|---|---|
| **Meadow**, **Snowfield**, **Autumn Forest**, **Desert**, **Swamp**, **Graveyard**, **Ancient Ruins**, **Coast** | An outdoor map: ground, path, pond, a plateau with stairs, the biome's props. |
| **Village** | Houses, a shop with a sign, a market row, a well and a campfire, built from the Meadow building kit. |
| **Dungeon**, **Lava Cave** | Two rooms joined by a doorway: walls, void, floor, a pool, props, lit torches and flames. |
| **Regenerate Demo** | The outdoor map made with the saved biome **Demo Remix**. |

![The Lava Cave sample scene](assets/images/scene-lava-cave.png)

Water, pools, flames and the swaying flowers and reeds animate in Play mode. The camera has **Sort By Y**, so props overlap in the right order. Under URP 2D, run **Tools ▸ Pixel Tileset Maker ▸ Set URP 2D Renderer to Sort By Y** once (see [URP and 2D physics](urp-physics.md#sort-by-height-under-urp)).

The characters standing in the scenes are static sample sprites in `Samples/Units/`.

## Regenerate Demo

![The Regenerate Demo scene](assets/images/scene-regenerate.png)

1. Open `Regenerate Demo.unity`.
2. Open **Tools ▸ Pixel Tileset Maker ▸ Biome Maker** and click **Demo Remix** under **My biomes**.
3. Change some colours or the seed and click **Save**.
4. Look at the scene again: every tile, cliff and prop shows the new look. Nothing in the scene was edited.

This is how your own maps behave: keep painting with a biome and re-save it whenever you want to change its look.

## Using the samples

The scenes are examples. Copy one, or look at its tilemaps to see which tiles were placed where. You can delete the
`Samples` folder from your project at any time; the biomes do not need it.
