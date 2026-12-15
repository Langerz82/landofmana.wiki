This page explains how to add a new quest to an NPC in Land of Mana.

There are two ways to do it:

* **In game, with the `/addquest` admin command.** This is the quickest way. The quest works at once, with no restart, and is saved to `shared/data/quests.json` for you.
* **By editing `shared/data/quests.json` by hand.** Use this when you want options the command doesn't offer, such as item rewards, a level range for the mobs, or your own dialogue.

Either way, a quest can also have its own dialogue in `shared/data/lang.json` (see [Quest text](#quest-text)). Without it, the game uses its standard text for that quest type.

## How quests belong to NPCs

A quest isn't listed on the NPC. Instead, its **id** says which NPC gives it. Every quest id is a 13-digit number:

| Digits | Meaning | Example |
|---|---|---|
| 1 | `1` = a hand-made (static) quest. (`2` is used for quests NPCs make up on the fly, so don't use it.) | `1` |
| 4 | The NPC's map **base index**: the map number × 100. Every part of map1 uses `0100`. | `0300` (map3) |
| 6 | The NPC's **entity id**: its fixed `id` in `gameserver/data/maps/<map>/entity.json`. | `000001` |
| 2 | The quest's number at that NPC, `01`–`99`. | `01` |

So `1 0300 000001 01` = `1030000000101` is the first quest of the Old Man (entity 1 on map3).

An NPC offers its quests **in quest-number order**, one at a time. It won't offer the next one until the player has finished the current one and collected any reward. When an NPC has no quests in `quests.json` at all, it makes up quests on the fly instead.

To find an NPC's map base index and entity id, stand next to it in game as an admin and type `/select` (or click the NPC). It shows the NPC and the quests it already has. `/spawnlist` lists every placed entity's id on the map.

## Option 1: the `/addquest` command

You need an account with admin rights (given from the userserver console with `setadmin <username>`), with admin mode switched on in game (`/setadmin on`).

1. Go to the NPC and select it with `/select` (or click it). If nothing is selected, `/addquest` uses the nearest NPC.
2. Run one of:

```
/addquest kill <mobKind> <count> [options]
/addquest get <mobKind> <lootKind> <count> [chance=N] [options]
/addquest use <nodeKind> <count> [options]
```

* **kill**: kill `<count>` (1–999) mobs of kind `<mobKind>`.
* **get**: collect `<count>` (1–99) loot items of kind `<lootKind>` that drop from mobs of kind `<mobKind>`. `chance` is the drop chance, 1–100 (default 20).
* **use**: use `<count>` (1–999) nodes of kind `<nodeKind>` (for example, breaking tombstones).

Options, all optional:

* `name="..."`: the quest's name (up to 40 characters). By default it's a description such as `kill 10 Rat`.
* `gold=N`: gold handed over when the player returns to the NPC.
* `exp=N`: XP multiplier, above 0 and at most 100 (default 1).

Examples:

```
/addquest kill 1 10 name="Rat trouble" gold=30
/addquest get 2 43 1 chance=5 name="Lucky charm"
/addquest use 3 5 gold=50 exp=2
```

The command picks the next free quest number for that NPC, builds the id, adds the quest at once and appends it to `shared/data/quests.json`. It replies with the new id. Write that id down if you want to give the quest its own text.

> **Note on `use` quests:** a node quest only counts nodes whose **level** matches the quest's `data1` field. `/addquest use` doesn't set `data1`, so it stays 0. If your nodes have a level of 1 or more, open `quests.json` afterwards and add `"data1": <node level>` to the new quest (see the Intro 7 quest for an example), then restart the gameserver.

## Option 2: editing `shared/data/quests.json`

1. Work out the quest id as described above. Use the NPC's next unused quest number.
2. Add an entry to `shared/data/quests.json`, keyed by the id. For example:

```json
"1030000000201": {
	"name": "Intro 2",
	"type": 2,
	"level": 0,
	"object": {"type": 2, "kind": 1, "level": [0, 5]},
	"object2": {"type": 4, "kind": 1, "count": 3, "chance": 20},
	"gold": 30,
	"expMultiplier": 2,
	"reward": [{"itemKind": 100}]
}
```

3. Restart the gameserver. On start it also rebuilds `shared/shared.zip` and `shared/manifest.json`, so the clients get the new data. To rebuild those without starting the server (for example before committing), run `node tools/sharedzip/make.mjs`.

### Fields

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | The quest's name. |
| `type` | yes | The quest type (see below). |
| `level` | no | Kept for older data; not used at present. Set it to `0`. |
| `object` | yes | What the player has to deal with (see below). |
| `object2` | for type 2 | The item the player has to collect. |
| `data1` | for type 5 | The level of the nodes that count. |
| `gold` | no | Gold given when the player returns to the NPC. |
| `reward` | no | Items given when the player returns to the NPC (see below). |
| `expMultiplier` | no | Multiplies the XP the quest gives (default 1). |

### Quest types (`type`)

| Value | Name | The player has to… | Uses |
|---|---|---|---|
| 1 | KILLMOBKIND | kill `object.count` mobs of kind `object.kind` | `object` |
| 2 | GETITEMKIND | collect `object2.count` loot items of kind `object2.kind`, dropped by mobs of kind `object.kind`, and hand them in | `object`, `object2` |
| 3 | KILLMOBS | kill `object.count` mobs of any kind | `object` |
| 5 | USENODE | use `object.count` nodes of kind `object.kind` whose level is `data1` | `object`, `data1` |

Type 4 (HIDEANDSEEK) exists in the list but isn't implemented, so don't use it.

### `object` and `object2`

| Field | Meaning |
|---|---|
| `type` | The kind of entity: `2` = mob, `4` = loot item, `10` = node. |
| `kind` | The kind id: for a mob, its `kind` in `shared/data/mobs.json`; for a loot item, its position in `shared/data/itemloot.json`, counting from 0 (Dice is `1`); for a node, its node kind. |
| `count` | How many are needed. |
| `chance` | For a loot item (`object2`): the drop chance per kill. It goes up by one after each kill that doesn't drop it, so the player always gets there in the end. |
| `level` | `[min, max]`: only mobs within this level range count or drop the item. Default `[0, 99]`. |

### Rewards

XP is given as soon as the quest is complete:

* kill quests: the XP of the mobs killed, divided by 1.5;
* item quests: `count × 20 × player level`, when the items are handed in;
* node quests: `count × 10 × player level`;

each multiplied by `expMultiplier`.

`gold` and `reward` items are handed over when the player goes back to the NPC. Each entry in `reward` is an item:

| Field | Meaning |
|---|---|
| `itemKind` | The item kind id (required). |
| `itemNumber` | How many (default 1). |
| `itemDurability`, `itemDurabilityMax` | Durability. Equipment defaults to 900. |
| `itemExperience` | The item's experience (default 0). |

If the player's inventory doesn't have room for all the reward items, the NPC says the inventory is full and keeps the reward until there is room.

## Quest text

Quest dialogue is in `shared/data/lang.json`, under `EN` → `QUESTS`, keyed by the quest id. If a quest has no entry, the game uses its standard text for the type (`QUESTS_MOB`, `QUESTS_ITEM`, `QUESTS_NODE`).

An entry is a list. Item 0 is what the NPC says when offering the quest. Each later item is the text for a quest status: item 1 for STARTED, item 2 for IN PROGRESS and item 3 for COMPLETE. Each item can be a single string, or a list of `[speaker, "text"]` lines, where speaker `0` is the NPC and `1` is the player.

```json
"1030000000201": [
	[[0, "Rats have stolen my 3 dice. I need you to kill some Rats to get them."]],
	[[0, "Please get the dice and return to me when complete."]],
	["Come back when you have my %count% %name%."],
	[[0, "Thank you for returning my dice, %player_name%."], [1, "You're welcome, I guess..."]]
]
```

The one-line summary shown in the quest list is in `EN` → `QUEST_SUMMARY`, keyed by the quest id. It falls back to the summary for the quest type, such as `KILLMOBKIND`:

```json
"1030000000201": "Retrieve %count% %name%'s from %name2%s"
```

You can use these placeholders in quest text:

| Placeholder | Becomes |
|---|---|
| `%player_name%` | The player's name. |
| `%name%`, `%count%` | The name and count of the quest's main target (the item, for item quests). |
| `%name2%`, `%count2%` | The second target (the mob that drops the item, for item quests). |
| `%npc%` | The quest NPC's name. |

When an NPC has no quests left for a player, it says its `NO_MORE_QUESTS` line: `EN` → `NO_MORE_QUESTS` → `<map base index>` → `<entity id>`, or `NO_MORE_QUESTS_DEFAULT`. That's a good place to point the player at the next NPC.

After editing `lang.json`, restart the gameserver (or run `node tools/sharedzip/make.mjs`) so the clients pick up the new text.

## Checklist

1. Find the NPC's map base index and entity id (`/select`).
2. Add the quest with `/addquest`, or add it to `shared/data/quests.json` using the next free quest number.
3. For a `use` quest, check that `data1` matches the node level.
4. Optionally, add `QUESTS` and `QUEST_SUMMARY` text in `shared/data/lang.json`.
5. Restart the gameserver, then talk to the NPC to test the quest.
6. Commit `shared/data/quests.json`, `shared/data/lang.json`, `shared/shared.zip` and `shared/manifest.json`.
