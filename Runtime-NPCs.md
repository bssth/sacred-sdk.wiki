# Runtime NPCs

Spawn living creatures into the world and shape their identity, appearance, AI,
quest role and dialog — all at runtime, with **no FunkCode edits**. The high-level
way is the `npcobj` wrapper, an OOP layer over the `sacred.npc_*` bindings.

> Verified on Sacred Gold Steam, build 2.0.2.28 (2006-10-13).

```lua
local N = require("npcobj")
```

## Spawning

```lua
local cap = N.spawn(297, 2793, 2284)   -- creature type 297 at world tile (2793,2284)
local foe = N.spawn_here(286)          -- spawn at the hero's current tile
local sword = N.spawn_item(0x1234, 2790, 2280)  -- drop an item on the ground
```

- World coordinates are **tiles** `(kx, ky)` — the same system the map viewer and
  `o:teleport(kx,ky)` use.
- Creature `type_id`s come from `require("npc")` (474 named creature constants).
- `N.spawn_template(arch, opts)` builds a ready-made archetype (guard, enemy,
  townsperson, quest NPC, companion…) with one surgical delta per option.
- Persist a reference so it survives re-fires of your setup code:
  `local cap = N.spawn(...):save("captain")` then later `N.get("captain")`.

## Identity & appearance

```lua
cap:set_name("Captain Miles")     -- name shown on the nameplate
cap:set_level(35)
cap:set_faction(0)                -- faction id (0 = neutral/hero side here)
cap:equip(...)                    -- give weapons/armor (see npcobj source)
print(cap:name(), cap:type(), cap:pos())   -- read-back helpers
```

## Behavior & AI

| Method | Effect |
|---|---|
| `cap:make_friendly()` | non-hostile, hero-aligned |
| `cap:make_aggressive()` / `:make_hostile()` | attacks |
| `cap:make_combatant()` / `:make_soldier()` / `:make_guard()` | combat-capable archetypes |
| `cap:make_immortal_passive(level)` | invulnerable + stationary + neutral — the quest-giver stance |
| `cap:set_invulnerable(on)` | toggle invulnerability |
| `cap:set_stationary(on)` | hold position |
| `cap:set_hp(n)` / `:set_level(n)` | stats |
| `cap:set_disposition(...)` | fine-grained friend/foe disposition |
| `cap:wake()` / `:activate()` | kick the AI awake (runtime-spawned creatures start dormant) |
| `cap:teleport(kx,ky)` / `:walk_to(kx,ky)` | move |

## Quest-givers & the "?!" icon

```lua
cap:make_quest_giver("Captain Miles", 35)  -- immortal + passive + bind + marker
cap:quest_icon(true)                       -- the overhead "?!" quest-giver glyph
```

`make_quest_giver` is the one-call path: it makes the NPC immortal & stationary,
binds it as a dialog NPC (so the talk window opens), and gives it the marker.
Under the hood it calls `:make_immortal_passive()` + `:bind_quest()`.

## Talk detection

The proven "is the player talking to this NPC right now?" signal is exposed as
rising/falling-edge callbacks:

```lua
cap:on_talk(function(o)        -- fires once each time the window opens
  -- e.g. advance the quest, recruit, spawn the next NPC
end)

cap:on_talk_end(function(o)    -- fires once when the player presses OK / closes
  o:dialog_off()               -- clear the line + "?!" so it doesn't re-open
end)

if cap:in_dialog() then ... end   -- instantaneous check
```

These work for any spawned NPC — no hooks or quest tables required. They're backed
by `cCreature+0x200 bit 0x400` (validated live).

## Dialog text

To make the NPC speak **your** line in the native talk window, bake the text and
point `say()` at the vanilla node it plays:

```lua
require("text").named("CAPMILES_GREET", "Halt, stranger. ...")
cap:say("CAPMILES_GREET", "DQ_15024_OFFEN")
```

Full mechanism, node discovery and the catalogue: **[Dialog Text](Dialog-Text)**.

## Companions

```lua
cap:make_companion(QUEST_ID)   -- follows the hero, fights for him
cap:dismiss()                  -- stop following, restore neutral AI
```

`make_companion` makes the NPC leash to the hero and treat him as friend (the
follow/fight behavior is independent of the roster UI).

Companions also show up in the game's own escort panel: the SDK registers them
in the hero's party vector through the engine's own command, the same one the
script keyword `follow` uses (`sacred.npc_roster_add` / `roster_remove`, and
`sacred.roster_dump()` as the diagnostic).

## Shop keepers and trainers

A merchant, a blacksmith or a master of combat arts is not a special creature
type — it is a flag opcode in the creature's own CreateNPC record, and the talk
path opens the shop window when it sees the matching bit. The SDK ships the three
templates:

```lua
local N = require "npcobj"

N.spawn_template("merchant", { type = NPC.MERCHANT, name = "res:MY_TRADER",
                               pos = "CPOS:HERO" })
N.spawn_template("smith",    { type = NPC.SMITH,    name = "res:MY_SMITH" })
N.spawn_template("trainer",  { type = NPC.MASTER_OF_COMBAT_ARTS, name = "res:MY_MASTER" })
```

Talking to them opens the trade, forge and trainer windows — the real ones, with
the engine's own stock and prices. Any creature type can carry the flag, so a
farmer can run a shop if that is what your quest needs.

## The glyph over the head, and dialog nodes

The "!" and "?" over a quest giver belong to the **dialog node** the NPC is bound
to, not to the creature. Once an NPC is bound (`bind_quest`), both of the vanilla
records work on it:

```lua
giver:icon("offer")            -- the "!"  (also "handin" = "?", "none")
giver:node("MY_SECOND_NODE")   -- move him to another node: window AND glyph
giver:node(nil)                -- unbind: no dialog, no glyph
```

That is how a shipped quest walks a giver from "I have work for you" to "come
back when it is done" to "hand it in".

## Lifecycle

```lua
cap:despawn()                  -- engine removal (the NPC is gone)
cap:alive()                    -- false after death/despawn
```

For the raw `sacred.npc_*` / `sacred.spawn_*` bindings behind these methods, see
the [Lua API Reference](Lua-API-Reference).
