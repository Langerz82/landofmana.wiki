<html>
<body>
<!--StartFragment--><html><head></head><body><p>This page explains how to make a new game map for Land of Mana. You draw the map in <a href="https://www.mapeditor.org/">Tiled</a>, run the map converter, register the map, and connect it to the rest of the world with doors.</p>
<h2>How maps fit together</h2>
<p>Each map lives in three places. You only ever edit the first one by hand:</p>

Where | What it is
-- | --
tools/maps/data/ | The Tiled source maps (map0.json, map3.json, …). Edit these.
shared/maps/ and gameserver/maps/ | The client and server versions of each map. The converter (tools/maps/converter/run.js) writes them, and also copies the client maps to godot-client/assets/maps/. Don't edit these by hand. Run the converter again instead.
gameserver/data/maps/<map>/ | Spawn data for each map. entity.json holds single NPCs and entities. entityarea.json holds mob areas and entity areas. The converter writes the areas, and admin commands such as /spawn and /addarea change both files in game.


<h2>5. Connect it to the world</h2>
<p>Your map can only be reached by doors, or by an admin warp. To link it in:</p>
<ol>
<li>Open an existing source map (say <code>tools/maps/data/map3.json</code>) and add a door on its <code>doors</code> layer with <code>tmap</code> = <code>"map4"</code>.</li>
<li>Add a door back on <code>map4.json</code> with <code>tmap</code> = <code>"map3"</code>, and <code>tx</code>/<code>ty</code> next to the first door.</li>
<li>Convert <strong>both</strong> maps again.</li>
</ol>
<p>To make new players start on your map, set <code>"start_map": "map4"</code> in <code>gameserver/config.json</code>.</p>
<h2>6. Test it</h2>
<ol>
<li>Restart the gameserver. On start it rebuilds <code>shared/shared.zip</code> and <code>shared/manifest.json</code>, so the clients get the new map. To rebuild them without starting the server, run <code>node tools/sharedzip/make.mjs</code>.</li>
<li>Check that both sides agree:</li>
</ol>
<pre><code>cd gameserver
node check-maps.mjs
</code></pre>
<p>It checks that both map lists are the same, that every listed map exists on both sides, and that doors lead to listed maps. It exits with code 1 if anything is wrong.</p>
<ol start="3">
<li>Log in with an admin account and go there with <code>/warp map4</code>. <code>/warp map4 20 15</code> lands on tile (20, 15). <code>/pos</code> shows your map and position.</li>
<li>Walk through each door both ways, and look for mobs and nodes in the right places.</li>
</ol>
<p>If the server log shows <code>findPath - Error while finding the path to …</code>, a mob or node is on ground it can't path out of. Give that ground a way in, or move the area.</p>
<h2>Large maps: splitting and generators</h2>
<p>Big maps are split into <strong>parts</strong> that the server loads separately. For example, map1 is four overworld sections plus one map for all the house and cave interiors. <code>tools/maps/generator/split.py</code> does the split:</p>
<pre><code>cd tools/maps/generator
python split.py map4 --convert                 # 256 × 256 tile sections by default
python split.py map4 --section 128 --convert   # any section size
</code></pre>
<p>It writes the parts to <code>tools/maps/data/map4/</code> (<code>map4_0_0.json</code>, <code>map4_1_0.json</code>, …, <code>map4_int.json</code>). It connects neighbouring parts with edge doors, points house and cave doors at the interiors map, updates both <code>maplist.json</code> files, and with <code>--convert</code> runs the converter on every part. See the comment at the top of <code>split.py</code> for all options.</p>
<p>For a split map:</p>
<ul>
<li>The parts share <strong>one</strong> <code>entity.json</code> and <strong>one</strong> <code>entityarea.json</code> in <code>gameserver/data/maps/map4/</code>, in whole-map coordinates. Each part takes what lies inside it.</li>
<li>Converting a part does <strong>not</strong> write the areas. Write them from the whole map with <code>node run.js ../data/map4.json areas</code>.</li>
<li>Doors into the map should name it (<code>"map4"</code>, or <code>"map4"</code> with <code>wx</code>/<code>wy</code>) rather than a part's index.</li>
</ul>
<p><code>tools/maps/generator/</code> also has the Python generators that built map1 and map2 procedurally (<code>map1gen</code>, <code>map2gen</code>, with shared code in <code>common</code>). Each folder has its own README.</p>
<h2>Checklist</h2>
<ol>
<li>Copy a source map in <code>tools/maps/data/</code>, or make a new one: orthogonal, 16 px tiles, CSV layers, <code>tilesheet.tsx</code>, saved as JSON.</li>
<li>Keep the empty bottom layer.</li>
<li>Paint the tile layers, plus <code>blocking</code> for invisible walls.</li>
<li>Add at least one <code>checkpoints</code> rectangle with <code>s</code> = 1.</li>
<li>Add <code>doors</code>, <code>camera</code>, <code>mobareas</code> and <code>entityareas</code> as needed.</li>
<li>Add the map to <code>gameserver/maps/maplist.json</code> and <code>shared/maps/maplist.json</code>.</li>
<li>Run <code>node run.js ../data/&lt;map&gt;.json</code> in <code>tools/maps/converter</code>, and fix any errors it reports.</li>
<li>Add doors to and from an existing map, and convert that map again.</li>
<li>Add NPCs with <code>/spawn</code> or in <code>gameserver/data/maps/&lt;map&gt;/entity.json</code>.</li>
<li>Restart the gameserver, run <code>node check-maps.mjs</code>, and test with <code>/warp</code>.</li>
<li>Commit the source map, the converted maps (<code>shared/maps/</code>, <code>gameserver/maps/</code>, <code>godot-client/assets/maps/</code>), both <code>maplist.json</code> files, <code>gameserver/data/maps/&lt;map&gt;/</code>, <code>shared/shared.zip</code> and <code>shared/manifest.json</code>.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>This page explains how to make a new game map for Land of Mana. You draw the map in [[Tiled](https://www.mapeditor.org/)](https://www.mapeditor.org/), run the map converter, register the map, and connect it to the rest of the world with doors.

## How maps fit together

Each map lives in three places. You only ever edit the first one by hand:

| Where | What it is |
|---|---|
| `tools/maps/data/` | The **Tiled source maps** (`map0.json`, `map3.json`, …). Edit these. |
| `shared/maps/` and `gameserver/maps/` | The **client** and **server** versions of each map. The converter (`tools/maps/converter/run.js`) writes them, and also copies the client maps to `godot-client/assets/maps/`. Don't edit these by hand. Run the converter again instead. |
| `gameserver/data/maps/<map>/` | Spawn data for each map. `entity.json` holds single NPCs and entities. `entityarea.json` holds mob areas and entity areas. The converter writes the areas, and admin commands such as `/spawn` and `/addarea` change both files in game. |

Every map file has a **map index**: the map's number × 100, plus its position in the map's list (see [[Register the map](https://claude.ai/chat/c6ca181f-d512-470d-b8d1-c039cc16c531#3-register-the-map)](#3-register-the-map)). `map0` is 0 and `map3` is 300. The parts of a split map get consecutive numbers: map1's files are 100, 101, 102 and so on. Doors use this index to say where they lead.

## What you need

* **Tiled** 1.10 or later.
* **Node.js**, plus two packages the converter needs that aren't installed by default:

```
cd tools/maps/converter
npm install --no-save log@1.4.0 underscore
```

(`fast-xml-parser` comes from the repository's root `package.json`; run `npm install` in the root if it's missing.) Use `log` version **1.4.0**. Newer versions have a different API, and the converter won't run with them.

## 1. Create the Tiled map

The easiest start is to copy an existing source map and clear it out. `tools/maps/data/map0.json` is small (23 × 20 tiles) and already has every kind of layer. `tools/maps/data/blank.json` is a 1024 × 1024 starting point. This page uses `map4` as the example:

```
copy tools\maps\data\map0.json tools\maps\data\map4.json
```

If you'd rather start from **File → New Map**, use these settings:

* Orientation **Orthogonal**, tile size **16 × 16**.
* Tile layer format **CSV** (the converter can't read Base64 or compressed layers).
* Save the map as **JSON** (`.json`, not `.tmx`) in `tools/maps/data/`.
* Add `tools/maps/data/tilesheet.tsx` as the map's **only** tileset (first gid 1). The converter always reads collision and high tiles from that file.

> **Keep a dummy bottom layer.** The converter never reads the first (bottom-most) layer. This is why every map's bottom layer is an empty layer named `don't remove this layer`. Keep it, or the tiles of your real bottom layer will disappear.

## 2. Draw the map

### Tile layers

Paint terrain on as many tile layers as you like. The names don't matter, except for the special names below. Layers are drawn bottom to top.

How the converter treats tiles:

* **Collision.** A cell is blocked if any layer has a tile there that the tilesheet marks as colliding (a `c` property, or a collision shape drawn on the tile in Tiled's tileset editor).
* **High tiles.** Tiles with a `v` property (treetops, roofs, and so on) are drawn **above** the characters.
* **Empty cells.** A cell with no tile on any layer is blocked.
* **Unreachable ground.** Walkable ground that no door or checkpoint connects to is blocked too, so mobs can't spawn there and get stuck. The converter logs where it blocked ground (`Unreachable sections made collision: …`). If ground you meant to be walkable shows up there, give it a way in. A map with no doors or checkpoints is left alone.
* **Hidden tiles.** In the client map, tiles completely hidden under an opaque tile are left out, which keeps the files small. A layer with an opacity below 1 hides nothing. Set `MAP_CULL=0` when converting to keep every tile.

Layers with special names:

| Layer name | Effect |
|---|---|
| `blocking` | Any tile painted here blocks the cell. The tiles aren't drawn. Use it for invisible walls. |
| `plateau` | Not drawn, and doesn't affect collision. |
| `collision`, `_entities` | Ignored completely. |

### Object layers

Gameplay is set by object layers. Draw rectangles (or ellipses, for areas) and give them **custom properties** in Tiled. Only properties of type `string`, `int`, `float` and `bool` are read. Positions and sizes are in **pixels**: one tile is 16 px.

The converter doesn't care about upper or lower case in the names `doors`, `checkpoints`, `camera` and `entities`. The names `mobareas` and `entityareas` must be written exactly like that, in lower case.

#### `checkpoints`: where players arrive

Every map needs at least one checkpoint with **`s` = 1** (int). That makes it a **start area**. Players who arrive without exact coordinates (a door with no `tx`/`ty`, a warp, a respawn) land at a random spot in one of the start areas. Checkpoints without `s` are still checkpoints, and also count as a way in for the unreachable-ground check.

#### `doors`: teleports to other maps or places

A door is a rectangle, usually one tile (16 × 16), that teleports a player who steps on it.

| Property | Type | Meaning |
|---|---|---|
| `tmap` | int or string | **Required.** Where the door leads. Either a map index (`300`), or a map's name: `"map3"` (the map's start area, or a split map's warp point), `"map1/map1_3_0"` (one part of a split map). |
| `tx`, `ty` | int | Where to land, in **pixels** on the target map. Leave both out to land in the target's start area. |
| `wx`, `wy` | int | With a map **name** in `tmap`: where to land, in **tiles** of the whole map. For a split map, the converter picks the part that holds that tile. |
| `o` | string | The way the player faces on arrival: `u`, `d`, `l` or `r` (default `d`). |
| `tMinLevel`, `tMaxLevel` | int | The player levels allowed through. Other players get a "wrong level" message. |
| `rel` | bool | An *edge door*: the player keeps their position along the door, so a door the full width of an edge leads onto the matching edge of the next map. `split.py` makes these between the parts of split maps. |

Prefer map **names** in `tmap`. The converter turns them into indexes using `gameserver/maps/maplist.json`, so a door stays correct if the target map is split differently later. You only need to convert the map again.

A door only works in one direction. To let players come back, put a door on the target map too, and land players **next to** the door rather than on it.

> Older maps use a `doors_old` layer, where the landing point is given as `x`/`y` in **tiles** instead of `tx`/`ty` in pixels. Use `doors` for new maps.

#### `camera`: keep the view inside a room

A rectangle on the `camera` layer stops the view scrolling past its edges while the player is inside it. Put one round each indoor room or cave so the empty space beyond the walls stays off screen. The layer can be hidden in Tiled; it's still read.

#### `mobareas`: where mobs spawn

| Property | Type | Meaning |
|---|---|---|
| `level` | string | **Required.** The mobs' level: `"10"`, or a range such as `"10-12"`. Areas without a usable level are left out (the converter logs an error). |
| `count` | int | How many mobs the area keeps alive. |
| `include` | string | The mob kinds to spawn, by `kind` in `shared/data/mobs.json`: `"4,6,5"`. |
| `kindWeight` | string | How often each `include` kind spawns, one number per kind: `"3,1,1"`. Default: all equal. |
| `levelWeight` | string | How often each level in the range is picked, one number per level: `"2,1"` for `10-11`. Default: all equal. |
| `boss` | int | Above 1: every mob is a boss, with more HP, longer respawns and better drops (×`boss`). |
| `spawnDelay` | int | Seconds a dead mob waits to respawn, in place of its kind's own time. |
| `bonusDrop` | float | Multiplies the drop chances of the area's mobs. |

Draw the area as an **ellipse** in Tiled for a round area.

#### `entityareas`: groups of nodes and other entities

Used mainly for resource nodes (ore, trees, and so on):

| Property | Type | Meaning |
|---|---|---|
| `type` | string | `node` (usual), `mob`, `npc`, `npcmove`, `npcstatic`, `block`, … |
| `kind` | int | The entity kind (for a node, its node kind). |
| `count` | int | How many to place. |
| `level` | int | The entities' level. A node's level is what `use` quests check. |
| `animName` | string | The sprite animation, e.g. `node1`, `node2`. |
| `weaponType` | string | The weapon needed to use a node, e.g. `any`. |
| `distanceApart` | string | Tiles kept free between the entities. |
| `name`, `spriteName`, `durability`, `durabilityMax` | | Optional. |

#### NPCs and single entities

Put NPCs and other one-off entities in `gameserver/data/maps/<map>/entity.json`, not in Tiled. Each record there has a fixed `id`, and quest ids are built from that id (see [[Adding a Quest]]). The simplest way is to stand on the spot in game and use `/spawn`, which saves to `entity.json` for you:

```
/spawn npcstatic 5 name="Bob"
/spawn mob 8 level=20 boss=3 name="Ogre Chief"
```

Or add records by hand:

```json
[
  { "id": 1, "caption": "quest_npc", "type": "npcmove", "kind": 0, "x": 8168, "y": 8168, "name": "Old Man" }
]
```

An `entities` object layer in Tiled is still read for older maps (properties `type`, `kind`, `name`, `level`, …), but those entities don't get fixed ids, so don't use it for NPCs that give quests.

### Background music

The `music` object layer in some maps isn't used at present. Area-based music isn't implemented in the client, so leave it out.

## 3. Register the map

The game server only loads maps listed in `maplist.json`, and the clients read the same list. Add your map to **both** copies, `gameserver/maps/maplist.json` and `shared/maps/maplist.json`, under `"maps"`:

```json
"maps": {
  "map0": ["map0"],
  "map1": [ ... ],
  "map2": [ ... ],
  "map3": ["map3"],
  "map4": ["map4"]
}
```

The group name must be `map<number>`, and that number gives the index: `map4` is 400. Don't reuse a number that's already taken.

Do this **before** converting. The converter looks map names up in `gameserver/maps/maplist.json` to resolve doors.

## 4. Convert the map

Run the converter from its own folder, because it uses relative paths:

```
cd tools/maps/converter
node run.js ../data/map4.json
```

This writes:

* `shared/maps/map4/map4.json`: the client map (and a copy in `godot-client/assets/maps/map4/`);
* `gameserver/maps/map4.json`: the server map;
* `gameserver/data/maps/map4/entityarea.json`: the mob areas and entity areas, if the map has any.

Areas you added in game with `/addarea` are kept when the map is converted again, and so are captions and `spawnDelay` values written into `entityarea.json`. Other changes made directly in `entityarea.json` are overwritten by the Tiled map. Removing an area in game with `/delarea` doesn't last either: it comes back the next time the map is converted, unless you also remove it in Tiled.

Read the converter's output for errors, such as a mob area without a `level`, a `levelWeight` with the wrong number of values, or a door that leads to a map not in the list.

Other modes:

| Command | Does |
|---|---|
| `node run.js <map> server` | Only the server map. |
| `node run.js <map> client` | Only the client map. |
| `node run.js <whole map> areas` | Only `entityarea.json`. Needed for split maps (see below). |
| `MAP_CULL=0 node run.js <map>` | Keep hidden tiles in the client map. |

## 5. Connect it to the world

Your map can only be reached by doors, or by an admin warp. To link it in:

1. Open an existing source map (say `tools/maps/data/map3.json`) and add a door on its `doors` layer with `tmap` = `"map4"`.
2. Add a door back on `map4.json` with `tmap` = `"map3"`, and `tx`/`ty` next to the first door.
3. Convert **both** maps again.

To make new players start on your map, set `"start_map": "map4"` in `gameserver/config.json`.

## 6. Test it

1. Restart the gameserver. On start it rebuilds `shared/shared.zip` and `shared/manifest.json`, so the clients get the new map. To rebuild them without starting the server, run `node tools/sharedzip/make.mjs`.
2. Check that both sides agree:

```
cd gameserver
node check-maps.mjs
```

It checks that both map lists are the same, that every listed map exists on both sides, and that doors lead to listed maps. It exits with code 1 if anything is wrong.

3. Log in with an admin account and go there with `/warp map4`. `/warp map4 20 15` lands on tile (20, 15). `/pos` shows your map and position.
4. Walk through each door both ways, and look for mobs and nodes in the right places.

If the server log shows `findPath - Error while finding the path to …`, a mob or node is on ground it can't path out of. Give that ground a way in, or move the area.

## Large maps: splitting and generators

Big maps are split into **parts** that the server loads separately. For example, map1 is four overworld sections plus one map for all the house and cave interiors. `tools/maps/generator/split.py` does the split:

```
cd tools/maps/generator
python split.py map4 --convert                 # 256 × 256 tile sections by default
python split.py map4 --section 128 --convert   # any section size
```

It writes the parts to `tools/maps/data/map4/` (`map4_0_0.json`, `map4_1_0.json`, …, `map4_int.json`). It connects neighbouring parts with edge doors, points house and cave doors at the interiors map, updates both `maplist.json` files, and with `--convert` runs the converter on every part. See the comment at the top of `split.py` for all options.

For a split map:

* The parts share **one** `entity.json` and **one** `entityarea.json` in `gameserver/data/maps/map4/`, in whole-map coordinates. Each part takes what lies inside it.
* Converting a part does **not** write the areas. Write them from the whole map with `node run.js ../data/map4.json areas`.
* Doors into the map should name it (`"map4"`, or `"map4"` with `wx`/`wy`) rather than a part's index.

`tools/maps/generator/` also has the Python generators that built map1 and map2 procedurally (`map1gen`, `map2gen`, with shared code in `common`). Each folder has its own README.

## Checklist

1. Copy a source map in `tools/maps/data/`, or make a new one: orthogonal, 16 px tiles, CSV layers, `tilesheet.tsx`, saved as JSON.
2. Keep the empty bottom layer.
3. Paint the tile layers, plus `blocking` for invisible walls.
4. Add at least one `checkpoints` rectangle with `s` = 1.
5. Add `doors`, `camera`, `mobareas` and `entityareas` as needed.
6. Add the map to `gameserver/maps/maplist.json` and `shared/maps/maplist.json`.
7. Run `node run.js ../data/<map>.json` in `tools/maps/converter`, and fix any errors it reports.
8. Add doors to and from an existing map, and convert that map again.
9. Add NPCs with `/spawn` or in `gameserver/data/maps/<map>/entity.json`.
10. Restart the gameserver, run `node check-maps.mjs`, and test with `/warp`.
11. Commit the source map, the converted maps (`shared/maps/`, `gameserver/maps/`, `godot-client/assets/maps/`), both `maplist.json` files, `gameserver/data/maps/<map>/`, `shared/shared.zip` and `shared/manifest.json`.