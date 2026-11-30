# FAQ and troubleshooting

## Do I need Biome Maker to use the tiles?

No. The ten preset biomes are already saved with their RuleTiles, palettes and prefabs. Biome Maker is for changing
them or making new ones. It runs in the Unity Editor only; nothing from it is needed in a build.

## Can I use the tiles in my game?

Yes. Tiles and prefabs you generate, and the preset biomes, can be used in the games you make under the Unity Asset
Store EULA. See [Support and licenses](support.md).

## Is there a map editor?

Maps are built with Unity's Tile Palette, which every Unity 2D project has, and **Generate Map** makes a whole
playable map in one click that you can then paint over. See [Generate a map](map-generator.md) and
[Painting with the Tile Palette](painting.md).

## Does it work with URP?

Yes, with the 2D Renderer. **Create Map Setup** switches the map to URP's lit sprite material and adds a Global Light
2D; **Add 2D Lights to Flames (URP)** lights the torches. See [URP and 2D physics](urp-physics.md).

## My character walks through walls or off a plateau

Save the biome with **2D colliders** on (the default) and give your character a Rigidbody 2D and a collider. The
blocking tiles are on tilemaps with a Composite Collider 2D; the cliff brush adds a **Cliff Collision** tilemap. See
[URP and 2D physics](urp-physics.md#colliders).

## An imported palette puts a colour in an odd place

The palette importer gives each of the 24 slots the closest colour to its role. With a small palette, the same colour
can land on, say, a pine highlight and a rock rim. Click a slot in the Palette panel and pick another colour for it;
the change is one undo step.

## The Biome Maker menu item is missing

Check the Console for compile errors. The package needs **2D Tilemap Extras** (`com.unity.2d.tilemap.extras`) and **2D Sprite**
(`com.unity.2d.sprite`); install them from the Package Manager if your project was not made from the 2D template.

## "Not saved: … seam errors"

The values you set produced tiles that do not join cleanly. Undo the last change (Ctrl+Z) and save again. The sliders
are already limited to safe ranges; this message is a last check.

## Trees or props overlap in the wrong order

Add **Pixel Tileset Maker ▸ Sort By Y** to the camera, or set **Project Settings ▸ Graphics ▸ Transparency Sort Mode**
to **Custom Axis (0, 1, 0)**. Under URP 2D, run **Tools ▸ Pixel Tileset Maker ▸ Set URP 2D Renderer to Sort By Y**
once. See [URP and 2D physics](urp-physics.md#sort-by-height-under-urp).

## The tiles look blurry or have thin lines between them

Keep the import settings of the biome images: Point filter, no compression, 32 pixels per unit. Use a camera size
that maps whole pixels to the screen, or Unity's Pixel Perfect Camera.

## The cliff brush does nothing

The Tile Palette needs an active tilemap under a Grid, and the brush needs a **Cliff Set** (each biome's own brush
already has one). In Stair mode, click a cell on the plateau's bottom edge whose right neighbour is also plateau.

## A map shows empty cells after I deleted or renamed a biome

Tilemaps keep references to the biome's tile assets. Renaming the folder in the Project window keeps them; deleting it
removes the tiles.
