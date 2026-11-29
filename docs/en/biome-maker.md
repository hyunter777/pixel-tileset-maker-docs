# Biome Maker

Choose **Tools ▸ Pixel Tileset Maker ▸ Biome Maker**. The window generates a whole tileset from a biome's settings and
shows it live. Nothing is written to your project until you save.

![The Biome Maker window](assets/images/biome-maker.png)

## Left: biomes

- **Biomes** lists the 6 presets. The filter buttons show **All**, **Outdoor**, **Indoor** or **My biomes**, and the
  search box finds a biome by name.
- **My biomes** lists the biomes saved in `Assets/PixelTilesetStudio/Biomes/`. The presets that ship with the package
  are already saved there.
- Click a biome to open it. A preset opens as an unsaved copy: change it, then **Save as**.

## Top bar

| Button | What it does |
|---|---|
| **New** | Starts a new biome of the same kind (outdoor or indoor) with default colours and values. |
| **Save** | Writes the open biome to its folder again. Maps built with it update. |
| **Save as** | Saves under a new name, in a new folder. |
| **Undo** / **Redo** | Steps through your changes (Ctrl+Z / Ctrl+Y). Ctrl+S saves. |

The name next to the window title shows **Not saved yet**, **Unsaved changes** or **Saved**.

## Centre: preview

| Tab | What it shows |
|---|---|
| **Scene** | A small showcase map made from the generated sets and props. The cliff is shown on the **Cliff** set's tile sheet. |
| **10×10 random** | A random 10×10 map that mixes all the sets and props. **Reroll** makes another layout. |
| **Tile sheet** | The selected set's atlas as it will be saved: 8 columns, one tile per join. |
| **Seam check** | Every pair of tiles that can touch, so you can look for breaks. |

**−** and **+** change the zoom (whole-number steps, so pixels stay square), **Fit** fits the window, **Grid** shows
the 32 px grid and **Water** plays the water animation (Space). Drag the preview to pan.

Below the preview, **Tile sets** lists every set of the biome with its tile count and its check result
(`seams 0`, `band errors 0`). Click a set to select it.

## Right: settings

### Palette

24 colour slots in groups: **Grass**, **Path**, **Wood**, **Stone**, **Water**, **Accent** and **Ink · glint**
(indoor biomes call the first groups **Floor**, **Corridor** and **Accent · flame**). Every tile, prop and cliff in the biome uses only these
24 colours, so changing one slot recolours everything that uses it.

- Click a swatch to edit it: type a hex value, use the colour picker or the eyedropper. **Reset** returns that slot
  to the biome's own colour.
- **Biome default** returns all 24 slots to the biome's own colours: the preset's colours for a preset and for
  anything saved from it, or the Meadow / Dungeon colours for a biome started with **New**.

### Edges and water

| Group | Values |
|---|---|
| **Path edge** | Edge roughness, Edge depth, Corner round, Inner corner |
| **Water shore** | Shore roughness, Shore depth, Shore corner, Shore inner |
| **Water** | Water frames (4 to 12), Glints (0 to 8) |

Each value is kept inside the range where every tile still joins cleanly. **Reset values** returns them to the
defaults.

### Seed

The seed moves the random details: stones, marks, tufts and water dashes. Outlines, the palette and the cliff
stay the same. Type any whole number. The same seed
and palette always give the same tiles.

### Props

Each prop is a card; click it to include it or leave it out of the biome. Left-out props are not saved, and a save
removes their prefabs from the biome's folder.

## Footer

The status line shows the generation time and the check results: seam errors, outline breaks and the palette count
(`palette 24/24`). A biome saves only when it has no seam errors and no outline breaks; otherwise the window says
why and asks you to undo the last change.
