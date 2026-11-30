# The preset biomes

Ten biomes ship with the package. Each one is a preset in Biome Maker and is already saved in
`Assets/PixelTilesetStudio/Biomes/<name>/`, so its tiles, palette and prefabs are ready to paint with.

![The ten sample scenes, one per biome](assets/images/biomes.png)

| Biome | Kind | Ground | Path | Trees | Its own props |
|---|---|---|---|---|---|
| **Meadow** | Outdoor | Grass | Dirt | Round and pine | well, campfire |
| **Snowfield** | Outdoor | Snow | Dirt | Snow-capped pines | snowman, ice rock, snowy log, campfire |
| **Autumn Forest** | Outdoor | Leaf litter | Dirt | Orange and gold | pumpkin, pumpkin lantern, hay bale, leaf heap, campfire |
| **Desert** | Outdoor | Sand | Dirt | Palms | two cacti, tumbleweed, bleached skull |
| **Swamp** | Outdoor | Grass | Planks | Willows | mossy log, toadstool, glow mushrooms |
| **Graveyard** | Outdoor | Grass | Gravel | Bare | two gravestones, grave mound, iron fence, lamp post |
| **Ancient Ruins** | Outdoor | Grass | Cobble | Round | column, broken column, fallen block, statue |
| **Coast** | Outdoor | Sand | Planks | Palms | seashell, starfish, driftwood, rowboat, campfire |
| **Dungeon** | Indoor | Stone floor | Corridor | none | brazier, candles, chest, pillars and more |
| **Lava Cave** | Indoor | Basalt floor, cave-rock walls | Corridor | none | lava pool, crystals |

Each outdoor biome also leaves out the shared props that would look out of place (no flowers in the snow, no lily
pads in the desert). In biomes without flowers, the grass variants show tufts, pebbles or leaves instead.

## Tile sets in every biome

**Outdoor** biomes: Ground (a base tile and 8 variants), Path, Water (animated), Paving, Mud, Gravel, Tall grass,
Grass Patch, the cliff set, and the building kit: Wall Timber, Wall Plank, Wall Stone, Roof Shingle and Roof Thatch.

The **Grass Patch** set is a patch of short grass tufts: green on grass, dry grass on sand and snow, ochre-tipped on
leaf litter. Flowers themselves are props (see the scatter brush).

Path and water edges follow the ground style: grass reaches over a path and wet earth lines the shore; sand drifts
over a path and wet sand with surf lines the water; snow lumps edge a path and ice rims the water; leaves scatter over
a path on leaf litter. The Swamp shore is a band of mud. Plateau sides are a grassy bank, a sand slope or a snow
cornice.

**Indoor** biomes: Floor, Room Floor, Room Wall, Room Void, Room Pool (animated), Corridor, Paving, Mud, Gravel,
Water (animated) and the cliff set.

Every set except the ground and the building kit covers all **47 ways** a tile can meet its neighbours, so edges and
inside corners join wherever you paint. Wall and roof tiles cover the 16 ways they meet their neighbours. Mud, Gravel,
Tall grass and Grass Patch also have a second variant that is mixed in evenly.

## Shared props

Outdoor: trees (round, wide and pine), bushes, flower bush, flowers, mushroom, stump, rock, boulder, reeds, lily
pad, fence, signpost, crate and barrel. Cliff wall decorations: burrow, moss, roots, wall flowers and two vines.
Buildings: door, two windows, chimney, market stall and sign board. See [Buildings](buildings.md).

Indoor: barrel, crate, crate stack, chest, pillar, broken pillar, brazier, candles, urn, pot, gold, crystal,
skull, bones, shield, lever, ladder, rock and boulder. Wall decorations: torch (lit and unlit), banner, chain,
cobweb, crack and wall skull. Flames: brazier, candle and wall torch, animated.

## Styles you can mix

Biome Maker's **Style** section sets the materials of any biome:

| Setting | Choices |
|---|---|
| Ground (outdoor) | Grass, Sand, Snow, Leaf litter |
| Path (outdoor) | Dirt, Gravel, Cobble, Planks |
| Trees (outdoor) | Leafy, Pine, Bare, Palm, Willow |
| Walls (indoor) | Brick, Cave rock, Ruin stone |

The extra props of every biome can be added to any other outdoor biome in the prop list; they take that biome's
colours.

## Make your own

Open a preset, change it and use **Save as** to keep it under a new name. The preset itself is not changed. See
[Biome Maker](biome-maker.md).
