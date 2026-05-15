# Intro

<img width="836" height="549" alt="AlphaBlendingMaps" src="https://github.com/user-attachments/assets/08d94538-3477-495e-98e6-ed27eca951e1" />

Lots of modern games use transparent layers over maps for graphical effects. On GBA this was far less common, and even the games that used these effect tend to use them sparingly. 
I've made a small changeset to make it easier to alpha blend the top background layer of a map in pokeemerald here:

https://github.com/pret/pokeemerald/compare/master...KittyPBoxx:pokeemerald:alpha-blended-top-layer-maps

However, this isn't a magic drop-in solution and in any maps where you want graphical effects you will have to plan carefully to work around the restrictions. 
I STRONGLY recommend reading this <strike>shitpost</strike> guide before attempting to use the code to avoid any confusion, heatbreak and unnecessary casualties.   

<img width="659" height="451" alt="ItsNotMagic" src="https://github.com/user-attachments/assets/648d2396-6277-4cc1-8067-ef9e82db1a99" />

---

# Transparency 

To start lets clarify what alpha blending a bakcground layer is, and how it differs from other method used to achieve a transparent look


| Method          | How it Works                               | Pros                                         | Cons                                                           |
|-----------------|-------------------------------------------|---------------------------------------------|----------------------------------------------------------------|
| Palette Coloring | Sprite palette is tinted with background color | Very fast, simple                          | Only works if background is mostly a single color; multi-color backgrounds break the effect |
| Frame Blending  | Alternates the image every frame and rely on the GBA screens terrible response times | Can simulate simple transparency            | Limited to 50/50 blend; can flicker on modern screens; objects must stay roughly in the same position each frame |
| Alpha Blending  | Blends two layers at a time using coefficients EVA/EVB | Supports multiple transparency levels | Can only blend two layers per pixel; OBJ cannot blend with other OBJ; entire layer becomes semi-transparent unless scanline tricks are used |


* Alpha blending is used for field and weather effects in pokeemerald
* It's possible to have some OBJs marked for alpha blended while others are not. An Example is the alpha blended fog sprites drawn under the player in Rusturf Tunnel

<img width="720" height="881" alt="transparency" src="https://github.com/user-attachments/assets/aa362992-da26-4be7-b810-604252d02720" />

# GBA Layering

The GBA screen has background layers (BG0–BG3) and a separate object (OBJ) layer. Each layer has a priority that determines stacking order.

<img width="400" height="225" alt="layers" src="https://github.com/user-attachments/assets/c3fe643d-514c-4f9d-8572-3ebca4f37ad8" />

                YOUR FACE

                   ||
                   ||
                  \||/
                   \/

          +-------------------+
          |   OBJ Priority 0  |  <- Above BG0
          +-------------------+
          |        BG0        |  <- Windows / UI elements
          +-------------------+
          |   OBJ Priority 1  |  <- Above BG1
          +-------------------+
          |        BG1        |  <- Foreground tiles e.g Roofs
          +-------------------+
          |   OBJ Priority 2  |  <- Above BG2
          +-------------------+
          |        BG2        |  <- Midground tiles e.g Signs that have grass behind
          +-------------------+
          |   OBJ Priority 3  |  <- Above BG3
          +-------------------+
          |        BG3        |  <- Bottom tiles 
          +-------------------+
          |     Backdrop      |  <- Base color
          +-------------------+

* BG3, BG2, and BG1 are dedicated to map tiles.
* BG0 is exclusively used for UI elements like windows.
* The Default priority for the player is OBJ Priority 2, however depending on map elevation this can be Priority 1 or 0. 

<img width="507" height="367" alt="mgba_debug" src="https://github.com/user-attachments/assets/b3e0fdad-3c96-4673-9ab2-a249eea19b4b" />

---

# Subsprite Priority

Additionally pokeemerald's engine has the concept of subsprite priorities. Take the player sprite, it's one 16x32 sprite. But what happens when you want the head above a tile, but the body hidden? Like when you walk through tall grass. To achieve this the sprite can be dynamically broken down into multiple object entries, that can each be given their own priority. As an example where's the tables that can be assigned to the player sprite: 

| Table               | Subsprites                         | Priority Explanation                                                                                                                                     |
| ------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sOamTable_16x32_0` | 1 subsprite (16x32)                | Entire sprite has **priority 2** → renders **above BG2 but below BG1**                                                                                   |
| `sOamTable_16x32_1` | 1 subsprite (16x32)                | Entire sprite has **priority 1** → renders **above BG1 but below BG0**                                                                                   |
| `sOamTable_16x32_2` | 3 subsprites (16x16 + 16x8 + 16x8) | First two parts priority 2, last part priority 3 → lets part of the sprite **appear below certain layers** while the head or top part stays above others |
| `sOamTable_16x32_3` | 2 subsprites (16x16 + 16x16)       | Bottom half is priority 3 → can appear below some backgrounds while top half is priority 2 → remains above BG2                                           |
| `sOamTable_16x32_4` | 2 subsprites (16x16 + 16x16)       | Top half priority 1, bottom half priority 3 → creates layered effect for blending or occlusion                                                           |

The table definitions can be found in object_event_subsprites.h and in event_object_movement.c you can find the tables that map the sprites current elevation in a map to priority and subsprite table.

### Subsprite Table 1, vs Subsprite Table 4

<img width="720" height="881" alt="two_of_them" src="https://github.com/user-attachments/assets/df0ba708-b0a4-495e-8d7d-f7940af68f95" />

---

# Enabling Alpha Blending

To enable alpha blending of a tile layer there are 3 registers we need to modify. 

### 1. REG_OFFSET_WININ

REG_OFFSET_WININ needs the bit WININ_WIN0_CLR set to allow blending. e.g

`SetGpuReg(REG_OFFSET_WININ, WININ_WIN0_BG_ALL | WININ_WIN0_OBJ | WININ_WIN1_BG_ALL | WININ_WIN1_OBJ | WININ_WIN0_CLR);`

### 2. REG_OFFSET_BLDCNT

REG_OFFSET_BLDCNT needs the blend mode set, as well as the targets so it knows what to try blending with what.

| Bits   | Purpose |
|--------|---------|
| 0      | Target 1: BG0 |
| 1      | Target 1: BG1 |
| 2      | Target 1: BG2 |
| 3      | Target 1: BG3 |
| 4      | Target 1: OBJ |
| 5      | Target 1: Backdrop |
| 6–7    | Blend mode (00=Normal, 01=Alpha, 10=Brighten, 11=Darken) |
| 8      | Target 2: BG0 |
| 9      | Target 2: BG1 |
| 10     | Target 2: BG2 |
| 11     | Target 2: BG3 |
| 12     | Target 2: OBJ |
| 13     | Target 2: Backdrop |

e.g 

`SetGpuReg(REG_OFFSET_BLDCNT, gOverworldBackgroundLayerFlags[1] | gOverworldBackgroundLayerFlags[2] | gOverworldBackgroundLayerFlags[3]
                            | BLDCNT_TGT2_OBJ | BLDCNT_EFFECT_BLEND | BLDCNT_TGT1_BG1);`
### 3. REG_OFFSET_BLDALPHA

 Finally we need to set REG_OFFSET_BLDALPHA to control how much of each targets color is blended.

| Bits   | Field | Purpose / Description |
|--------|-------|----------------------|
| 0–4    | EVA   | Weight of Layer A in the blend (0–16). Determines how much Layer A contributes to the final color. |
| 8–12   | EVB   | Weight of Layer B in the blend (0–16). Determines how much Layer B contributes to the final color. |

e.g 

`SetGpuReg(REG_OFFSET_BLDALPHA, BLDALPHA_BLEND(13, 7));`

Key Restrictions:
* Because there's only one alpha blend register, all thing being alpha blended will share a transparency.
* It effects the whole layer (other than with OBJs). So if we want to make a BG layer transparent, everything on that layer will be transparent.
* Alpha blending will only ever be a product of two pixels (from target1 and target2). You cannot have an alpha blended light spotlight, over alpha blended fog sprites over grass tiles and have colors from all 3 mix. 

<img width="720" height="482" alt="registers" src="https://github.com/user-attachments/assets/80d2cfe9-827b-48f4-84d1-6761943be0db" />

--- 

# Meta Tile Layers

Tiles are 8x8 blocks, these are arranged in a square to form a metatile layer. Upto 3 layers can be stacked to form the Metatile.
Layers are drawn using BG1, BG2 and BG3. However in vanilla each tile only uses 2 layers (8 tiles) and has an attribute flag to specify which layer is left empty.

Vanilla: 

| Index         | BG0 (Windows/UI) | BG1 (top) | BG2 (middle) | BG3 (bottom) | Attribute |
|---------------|------------------|-----|-----|-----| --------- |
| 0             | Windows          | Map | Map | -   | Normal    |
| 1             | Windows          | —   | Map | Map | Covered   |
| 2             | Windows          | Map | —   | Map | Split     |

### Vanilla metatiles

```
BG3 or BG2:         BG2 or BG1
+--+--+              +--+--+
|A0|B0|              |A1|B1|
+--+--+              +--+--+
|C0|D0|              |C1|D1|
+--+--+              +--+--+

Total tiles: 8
```

One common change to apply is triple layer metatiles https://github.com/pret/pokeemerald/wiki/Triple-layer-metatiles#vanilla-behavior this allows for creation of tiles that use all three layers (12 tiles) in each meta tile. After running its python script `triple_layer_converter.py` all the attributes are removed and all tiles get 3 layers.

The command to run will look something like this:
```
python3 triple_layer_converter.py --tsroot ../../data/tilesets/
```

After Triple layer meta tiles: 

| Index         | BG0 (Windows/UI) | BG1 (top) | BG2 (middle) | BG3 (bottom) | Attribute |
|---------------|------------------|-----|-----|-----| --------- |
| 0             | Windows          | Map | Map | Map | None      |

### Triple layer metatiles

```
BG3                  BG2                  BG1
+--+--+              +--+--+              +--+--+
|A0|B0|              |A1|B1|              |A2|B2|
+--+--+              +--+--+              +--+--+
|C0|D0|              |C1|D1|              |C2|D2|
+--+--+              +--+--+              +--+--+

Total tiles: 12
```

<img width="241" height="298" alt="metatile_layers" src="https://github.com/user-attachments/assets/1482d6bc-23e9-43a0-8642-8d047bcdcc9b" />


# Meta Tile Layers - Freeing BG1

If we want to have a transparent overlay everything on BG1 will be made transparent. This means we can't draw any tiles on the top layer (unless we want them to be transparent). The safest approach to handle this is to design your tileset only using the bottom and middle layers. But in theory we could still use top layer tiles as long as a layer can be sacrificed so they are shifted down to only draw on BG2 and BG3 (and as long as we're mindful of palette constraints). i.e 

Layer Type | Bottom | Middle | Top | Mapping         | BG1  | BG2  | BG3   | 
-----------|--------|--------|-----|-----------------|------|------|-------|
NORMAL     | yes    | yes    | yes | None            | Used | Used | Used  |
COVERED    | yes    | yes    | no  | None            | Free | Used | Used  |
SPLIT      | yes    | no     | yes | BG1 → BG2       | Free | Used | Used  |
TOP        | no     | yes    | yes | Middle → bottom, Top → middle | Free | Used | Used |

As shown this frees up the BG1 layer for all tiles other than NORMAL. **The mapping itself can be done dynamically in game, so on a map with no transparent overlays all the tiles will be drawn on their original backgrounds.**

If we want to use this, then we need to restore the meta tile attributes that were removed by the triple layer script (or never generated if you're using porytiles). I've provided a few scripts to help with this that can be found here:
https://github.com/KittyPBoxx/pokeemerald/tree/alpha-blended-top-layer-maps/tools/configureTileAttributes

| Script Name                | Function                                                                                          |
|----------------------------|--------------------------------------------------------------------------------------------------------------|
| `restore_tile_attributes.py` | Scans metatiles and determines which layers are empty; applies a **best-guess attribute** based on rules (see mapping table). |
| `export_metatile_layers.py`  | Exports all current metatile layer attributes to a **CSV file**.                                           |
| `apply_metatile_layers.py`   | Reads the CSV file and **updates metatile attributes** to match the values specified (after manual editing). |

Here are example usages of the scripts:

`python restore_tile_attributes.py --tsroot ../../data/tilesets/`

`python export_metatile_layers.py --tsroot ../../data/tilesets/`

`python apply_metatile_layers.py --tsroot ../../data/tilesets --csv metatile_layers.csv`


Mapping from `restore_tile_attributes.py`

| Bottom | Middle | Top | Result `layer_type` |
|--------|--------|-----|---------------------|
| no     | no     | yes | TOP                 |
| no     | yes    | no  | TOP                 |
| yes    | no     | no  | COVERED             |
| no     | yes    | yes | TOP                 |
| yes    | no     | yes | SPLIT               |
| yes    | yes    | no  | COVERED             |
| yes    | yes    | yes | NORMAL              |
| no     | no     | no  | COVERED             |


<img width="241" height="240" alt="metatile_remapping" src="https://github.com/user-attachments/assets/692894b7-16da-46bf-afb0-be43ac2a2e13" />

# Meta Tile Layers - Overlaying

So BG1 is free and transparent but we want to have lighting tiles on it. There are two approaches available for this:

### 1 - Use triple layer tiles. 

For this no setup is needed, just use tiles with the NORMAL attribute so no layer is sacraficed. These tiles will have their top layer alpha blended. 

Pros: Very simple.
Cons: Requires creating a unique tile for every tile you want want an overlay on. 

### 2 - Top layer overrides

For this we can provide a list coordinates where we want the top layer to use another metatiles top layer. For example:

```
"overlay": {
  "initial_eva": 4,
  "initial_evb": 15,
  "tiles": [
    {
      "top_tile_id": 575,
      "x": 4,
      "y": 4
    },
    {
      "top_tile_id": 575,
      "x": 21,
      "y": 22
    }
  ]
} 
```

<img width="615" height="431" alt="little_light" src="https://github.com/user-attachments/assets/c368fef2-4813-4274-9648-154664e23994" />


This will draw the top layer of metatile 575 to over the tiles on 4,4 and 21,22. It they are triple layer tiles this will replace the top layer. 

Pros: Allows a few lighting metatiles to be reused for overlays all over the map
Cons: Works on a per-map basis, so won't load over map connection boundaries (i.e like object events, will only be drawn when you enter the map). May look weird if used over doors (because of the animation) or in Pokemarts (because the mart dialog is weird)

A single map can use both of these approaches. 

# Meta Tile Layers - Sprite Ordering

Without BG1 there are more restrictions on how we can draw the player sprite. If you still want the ability to have tiles show in front of the player then you'll need to manage elevation carefully on the map. 

Here is the elevation to priority mapping in from event_object_movement.c
```
static const u8 sElevationToPriority[] = {
    2, 2, 2, 2, 1, 2, 1, 2, 1, 2, 1, 2, 1, 0, 0, 2
};
```

Which is translates elevation to priority like this:

| Elevation     | 0 | 1 | 2 | 3 | 4 | … |
|---------------|---|---|---|---|---|---|
| OBJ Priority  | 2 | 2 | 2 | 2 | 1 | … |


You can see from the priority table that our sprite will, by default be drawn over all our tiles.

``` 
BG0 - Windows
BG1 - Our new overlay
Player drawn here <--------
BG2 - Middle Tiles
BG3 - Bottom Tiles
BACKDROP COLOR
```

This includes tiles like roofs that we had to move down a layer to make room for the overlay.
If we want the player to be hidden completely behind the middle layer then we need to pick an elevation and set it's priority to 3.
Then when the player is at that elevation it will be drawn below the middle layer... 

<img width="720" height="646" alt="elevation" src="https://github.com/user-attachments/assets/400a3386-aa21-4fcb-adde-49e84abb363a" />


...except that, by itself isn't enough, because elevation also maps the subsprite tables. 

```
static const u8 sElevationToSubspriteTableNum[] = {
    1, 1, 1, 1, 2, 1, 2, 1, 2, 1, 2, 1, 2, 0, 0, 1,
};
```

Unless we also make a change here the players subsprites will sill be drawn at the old priority. There's also the issue of the players height. 
Normally the player is a 16x32 sprite which means it's drawn over two metatiles at the same time. We might want the player completely obscured by the middle layer, 
or we might want the players head above the middle layer, while their feet are below the middle layer. 

To allow both, when the player is in a map with overlays, I'm using altered tables where 

elevation 1 = Draw all of the player under the middle layer

elevation 1 = Draw the bottom of the player under the middle layer

| Elevation       | 0 | 1   | 2   | 3 | 4 | … |
|-----------------|---|-----|-----|---|---|---|
| OBJ Priority    | 2 | **3** | **3** | 2 | 1 | … |
| Subsprite Table | 2 | **0** | **4** | 2 | 1 | … |

Designing maps around this constraint will be tricky and you will probably need extra code to handle this, such as different tables for different maps, 
allowing players to walk directly between certain elevations in `IsElevationMismatchAt`, or code to change the players priority based on metatile. 

<img width="720" height="800" alt="mixed_priority" src="https://github.com/user-attachments/assets/34704d6b-5433-46b0-bc9c-14b03438f3ba" />


# Installation

As mentioned the changeset can be found here: 
https://github.com/pret/pokeemerald/compare/master...KittyPBoxx:pokeemerald:alpha-blended-top-layer-maps

However after merging there are still some steps you will need to take: 

1. If you have not installed triple layer tiles before you need to run the script `tools/triplelayerconverter/triple_layer_converter.py`. If you do not all your meta tiles will look corrupt because they are still assuming each metatile is made of 8 tiles (when it's now 12). The will also remove every tiles tile, layer attribute.
2. (Optional) If you want to use the sacraficial tile layers you then need to run this script to restore the tile attributes removed by the first script `tools/configureTileAttributes/restore_tile_attributes.py`. You do not need to run this if you a) want to manually manage your tile attributes or b) have planned your tilesets to only use the bottom and middle layers
3. Add an overlay section to you maps json file. You can use the `tools/porymapScripts/overlay_tile_painter.py` to help generate this. I'll go into more details in the porymap section. 
4. Manually adjust the elevations in the map as you need.

Here's a quick breakdown of the importaint files in the changset and why they were changed. Followed by a more in-depth explanation where it's required

| File      | Details |
| --------- | --------|
|fieldmap.h | Change for triple layer metatiles, increases tile count from 8 to 12 |
|global.fieldmap.h | Adds a reference to the overlay in the map header and defines the strucs for map overlays |
|event_object_movement.c | Add tables entries so maps with overlays can use a different elevation->priority mapping |
|field_camera.c | Adds the code to allow copying triple layer tiles to the tilemap buffer, draw overlays, and copy tiles to a lower buffer based on attribute |
|overworld.c | Changes to control the alpha blend registers on maps that use an overlay |
|shop.c | Changes to make shops work with triple layer tiles, as the buy menu is copied over the map |
| export_metatile_layers.py | Utility to generate a CSV file from your tilesets listing their layer attribute |       
| apply_metatile_layers.py | Utility to apply metatile layer attributes from a CSV to your tilesets (i.e export, edit csv, reapply) |
| restore_tile_attributes.py | Utility to guess and apply the best attributes for all your tiles based on empty layers (see 'Meta Tile Layers - Freeing BG1') |
| triple_layer_converter.py | Utility to expand 8 tile metatiles to 12 tile metatiles. It strips the layer attributes too | 
| mapjson.cpp | Add rules to parse and optimumly order overlay data from your map.json files (this generates the overlay.inc, like the events.inc with overlay data) |
| overlay_tile_painter.py | A small GUI utility to make it easier to generate the overlay json config for maps |
| showOverlays.js | An extension script for porymap that lets you input the json config, then toggle the overlay layer |

### overworld.c 

- When initialising the graphics, if the map has an overlay we need to setup the blend registers correctly
- A struct hs been provided to control the blend register, allow fading between different transparencies, and disable the maps control of the blend register (i.e turn the overlay off). 
- When doing a fade I recommend making sure you set the register to specific value first (e.g eva = 0, evb = 16) to avoid unexpected effects. If you want to animate transparency with a sin wave it's better to avoid the fade and set the values directly each frame. 
- The main sets the blend registers to the values in the struct each frame. This is a) to enable fading and b) because some field effects and weather will try and 'steal' the blend registers, even if they don't used them. To give up control, set disabled true in the struct. 
- When we enter an overlay map (or leave one) we need to redraw the whole map view. This is because a) overlay tiles on the connection won't have been drawn and b) if we're using the tile sacrafice method then tiles on the connection will be on the wrong layers. 
- TIP: When testing transparency levels comment out `SetGpuReg(REG_OFFSET_BLDALPHA, BLDALPHA_BLEND(sOverlayState.eva , sOverlayState.evb));` then use mgba's register editor to manually try different values
- TIP: For effect like sunbeams, rather than animating the whole transparency you can give each beam a different palette slot. Then animate the individual color rather than the whole blend register.  

### field_camera.c

- This checks if the map has an overlay, if not to standard triple layer metatile code is run.
- If an overlay is present `DrawMetatileForOverlay` is called. This changes the layers that tiles are copied to based on the metatiles attribute
- At the end of `DrawMetatileForOverlay` A check is done to see if there are any overlay tiles to substitute into the tile buffer. This is optimised to assume overlay tile coords are sorted by X, then Y (which will be automaticall handled by the mapjson.cpp). 
- Door metatiles and Triple Layer metatiles are not shifted between layers but they are effected by tile overrides (Not that it's a good idea to override a door).

### global.fieldmap.h

These structs will be auto populated from the json in your map.json files e.g

```
"overlay": {
  "initial_eva": 4,
  "initial_evb": 15,
  "tiles": [
    {
      "top_tile_id": 575,
      "x": 4,
      "y": 4
    },
    {
      "top_tile_id": 575,
      "x": 21,
      "y": 22
    }
  ]
} 
```

- EVA and EVB are values between 0 and 16. EVA=16,EVB=0 means only show the top layer. EVA=0,EVB=16 means only show the bottom layer. EVA=8,EVB=8 means mix them 50%
- If you specify an overlay section you MUST include an initial eva and evb
- Tile coords are signed 16 bit values. The coords are the same as object events so a negative value would stick it in the border.

### event_object_movement.c

- An extra entry to the elevation->priority and elevation->subspriteTable arrays has been added. This will be used on maps with overlays.
- Elevation 1 now maps (priority 3, subsprite table 0), player rendered under all middle tiles. 
- Elevation 2 now maps (priority 3, subsprite table 4), players body will be rendered under middle tiles, players head will be rendered above

# Route Connections

When a map is loaded across a route connector it will not load in overlay tiles from that map (in the same way object events across a route connection are not loaded until you enter the map). If you need an overlay that spans across a route connection then you either need to use triple layer tiles with a transparent top layer (rather than overlay tiles). Or have overlay tiles outside the map boundary. In this example the Little Route overlay tiles extend into Route 101. Route 101 would also need its tiles extending into Little Route 

<img width="1145" height="695" alt="offset_overlayy" src="https://github.com/user-attachments/assets/a98458b8-646f-4d3f-8dfe-3af9f101e07a" />

NB: the restrictions in porymap extensions mean that you can't draw overlay tiles over a map boundary. However you can draw within the map then use the shortcuts to shift the overlays outside a boundary.

# Porymap 6.4.0+

As of porymap 6.4.0 extensions now have access to edit files. This means the custom data can be added to the map data automatically and all managed through a single extension

### 1 - Installing the porymap extension

<img width="1197" height="827" alt="NewPorymap" src="https://github.com/user-attachments/assets/a2e30e1c-fea8-4cfd-8a58-e97030e1a1d5" />


`tools/porymapScripts/showOverlays_6_4_0.js` is a porymap extension that you can load from `Options > Custom Scripts > Load Script...`. Once loaded you will find two extra options in the 'Tools' dropdown. 

| Option             | Usage   |
| -------------------| --------|
| Toggle Lighting Paint Mode| This controls whether drawing a tile will draw a regular map tile, or an overlay map tile |
| Toggle Lighting    | This toggles whether the overlay is displayed |

This tool does not simulate in-game transparency, just loads a semi transparent overlay over the map. 

To use this simply:

- Make sure the option is on in the menu
- Select the pencil tool in the top bar
- Select a tile that has a top layer
- Draw that tile on the map (the same way you would edit tiles regularly) 

Instead of changing the tile, a transparent overlay tile will be drawn and the map.json will automatically be update.

To erase an overlay tile, just select any tile that doesn't have a top layer and draw over the overlay tile. 


# Porymap < 6.4.0 (Legacy)

The older versions of porymap did not have access to edit files directly. The process is still fairly simple but you will have to go through several extra steps.
To simplify the process I've made a couple of things to help:

### 1 - Seeing overlay tiles in porymap

<img width="881" height="600" alt="porymap" src="https://github.com/user-attachments/assets/1befe5ae-4447-4aaa-bd12-a8220a8d5c27" />

`tools/porymapScripts/showOverlays_6_1_0.js` is a porymap extension that you can load from `Options > Custom Scripts > Load Script...`. Once loaded you will find two extra options in the 'Tools' dropdown. 

| Option             | Usage   |
| -------------------| --------|
| Set Lighting Tiles | This is a text prompt where you can input a snippet like `"overlay": {}` |
| Toggle Lighting    | This toggles whether the overlay is displayed |

This tool does not simulate in-game transparency, just loads a semi transparent overlay over the map. 

### 2 - Generating the json

<img width="692" height="660" alt="overlay_painter" src="https://github.com/user-attachments/assets/6d23de03-98f6-43b2-813a-eba93c5678fd" />


`tools/porymapScripts/overlay_tile_painter.py` is a small, very basic GUI python utility that lets you 'paint' overlay tiles. It has the following features:

 - Right/Left click to paint or unpaint tiles
 - Arrows to move shift all the tiles in a map
 - Set which tile you are painting with
 - Change grid dimentions
 - Open a map.json to auto set dimetions + and the map image / tilesets
 - Copy generate json to clipboard

You will have to manually add map images and metatile images to the correct folders yourself. Here's how to do that:

| Image              | Generation                                                                                | Location                | Expected Filename                                    |
| -------------------| ------------------------------------------------------------------------------------------| ----------------------- | ---------------------------------------------------- |
| Map                | Porymap, `File > Export Map Image`, Include Border                                        | /tools/porymapScripts/map_images       | {name from map.json} + '.png' e.g LittlerootTown.png |
| Primary Tileset    | Porymap, `Tools > Tileset Editor > File > Export Metatiles Image...`, Only tick Primary and top Layer | /tools/porymapScripts/meta_tile_images | {primary_tileset from layouts.json + 'Metatiles.png' e.g gTileset_General_Metatiles.png |
| Secondary Tileset  | Porymap, `Tools > Tileset Editor > File > Export Metatiles Image...`, Only tick Secondary top Layer | /tools/porymapScripts/meta_tile_images | {secondary_tileset from layouts.json + 'Metatiles.png' e.g gTileset_Petalburg_Metatiles.png |

- When loading metatilesets you need to include primary AND secondary images, otherwise neither will load. 
- You need porymap >6.2 to export just the top layer of metatile iamges
- The program expects the left/right map border to be 7 tiles and the top/bottom map boarder to be 5 tiles    




