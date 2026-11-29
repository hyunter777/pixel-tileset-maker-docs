# FAQ and troubleshooting

## Do I need Biome Maker to use the tiles?

No. The six preset biomes are already saved with their RuleTiles, palettes and prefabs. Biome Maker is for changing
them or making new ones. It runs in the Unity Editor only; nothing from it is needed in a build.

## Can I use the tiles in my game?

Yes. Tiles and prefabs you generate, and the preset biomes, can be used in the games you make under the Unity Asset
Store EULA. See [Support and licenses](support.md).

## Is there a map editor?

Maps are built with Unity's Tile Palette, which every Unity 6 project has. See
[Painting with the Tile Palette](painting.md).

## The Biome Maker menu item is missing

Check the Console for compile errors. The package needs **2D Tilemap Extras** (`com.unity.2d.tilemap.extras`) and **2D Sprite**
(`com.unity.2d.sprite`); install them from the Package Manager if your project was not made from the 2D template.

## "Not saved: … seam errors"

The values you set produced tiles that do not join cleanly. Undo the last change (Ctrl+Z) and save again. The sliders
are already limited to safe ranges; this message is a last check.

## Trees or props overlap in the wrong order

Add **Pixel Tileset Maker ▸ Sort By Y** to the camera, or set **Project Settings ▸ Graphics ▸ Transparency Sort Mode**
to **Custom Axis (0, 1, 0)**. See [Painting with the Tile Palette](painting.md#props).

## The tiles look blurry or have thin lines between them

Keep the import settings of the biome images: Point filter, no compression, 32 pixels per unit. Use a camera size
that maps whole pixels to the screen, or Unity's Pixel Perfect Camera.

## The cliff brush does nothing

The Tile Palette needs an active tilemap under a Grid, and the brush needs a **Cliff Set** (each biome's own brush
already has one). In Stair mode, click a cell on the plateau's bottom edge whose right neighbour is also plateau.

## A map shows empty cells after I deleted or renamed a biome

Tilemaps keep references to the biome's tile assets. Renaming the folder in the Project window keeps them; deleting it
removes the tiles.

## Does it work with URP?

Version 1.0.0 is made and tested for the Built-in render pipeline. The tiles and prefabs use Unity's default sprite
material, but URP has not been tested yet.
