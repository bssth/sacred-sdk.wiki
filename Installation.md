# Installation

SacredSDK lets you mod *Sacred Gold* (Ascaron, 2004) in Lua without touching a
single original game file. Mods live in `custom/`, and the game reads them
through a thin DLL injected at startup.

Verified on Sacred Gold Steam, build 2.0.2.28 (2006-10-13).

## Contents
- [How it hangs together](#how-it-hangs-together)
- [Installing the proxy DLL](#installing-the-proxy-dll)
- [The mod tree](#the-mod-tree)
- [Verifying the install](#verifying-the-install)
- [Rolling back](#rolling-back)

## How it hangs together

The SDK ships as a proxy `ijl15.dll` that the game loads automatically at
launch (Sacred imports the Intel JPEG library `ijl15.dll`, so a DLL of that
name next to `Sacred.exe` is loaded before the game's entry point runs). The
proxy forwards every JPEG call to the renamed-original `ijl15_real.dll`, so the
game behaves identically — the only new code is our `DllMain`, which boots the
SDK.

Once running, the SDK does two things:

```
                                    +-- DLL load --+
Steam runs Sacred.exe -------------> |  ijl15.dll   |
                                    +------+-------+
                                           |
            +------------------------------+--------------------------+
            |                                                         |
            v                                                         v
   +------------------+                                +---------------------+
   |  Embedded Lua    | scans custom/lua/**/*.lua,     |  IAT hook on        |
   |  (5.4)           | executes each, writes the      |  CreateFileA        |
   |                  | result to custom/<rel>.bin     |                     |
   +------------------+                                |  Redirects any read |
                                                       |  of bin/<X> ->      |
                                                       |  custom/bin/<X>     |
                                                       |  (if it exists)     |
                                                       +---------------------+
                                                                  |
                                                                  v
                                                Sacred opens FunkCode.bin etc.
                                                and never knows it was modded.
```

Two halves:

1. A **bake** (Lua -> `.bin`) that runs once at game startup. Each `.lua` mod is
   executed and its result written to a matching file under `custom/bin/`.
2. A **read-time override** (`fs_override`) that swaps in your custom files
   when Sacred opens something. The vanilla `bin/` tree is never modified.

See [Reverse Engineering](Reverse-Engineering) for the mechanism in detail.

## Installing the proxy DLL

The proxy is `ijl15.dll`. From the game install root (`<Sacred Gold>/`):

```cmd
:: back up the original Intel JPEG library (do this ONCE)
copy ijl15.dll ijl15_real.dll

:: drop the SacredSDK proxy in
copy sdk\Release\ijl15.dll ijl15.dll
```

State afterwards:

| File | What it is |
|---|---|
| `ijl15.dll` | the SacredSDK proxy |
| `ijl15_real.dll` | the original Intel JPEG library (renamed) |

That is the whole install. The Steam-verified files are untouched, so
"Verify integrity of game files" stays green and `custom/` lives outside
Steam's view.

## The mod tree

```
<Sacred Gold>/
|-- ijl15.dll                 <- SacredSDK proxy (don't edit)
|-- ijl15_real.dll            <- original; we forward to it
|-- bin/, scripts/, ...       <- vanilla; never touched
+-- custom/                   <- all your mods live here
    |-- lua/
    |   |-- lib/              <- helper modules (don't edit unless you know)
    |   |   |-- raw.lua, funkcode.lua, quest.lua, dialog.lua, state.lua,
    |   |   |   text.lua, vanilla.lua, npcobj.lua, npc.lua, questfsm.lua, ...
    |   |-- _vanilla/         <- decompiled vanilla, used by vanilla.load
    |   |-- examples/         <- copy-paste starters (01_hello.lua ... 15_storyline.lua)
    |   +-- bin/              <- YOUR mods go here, mirroring bin/
    |       +-- TYPE_NPC_*/   <- per-class scripts
    |           |-- QuestCode.lua
    |           +-- FunkCode.lua
    +-- bin/                  <- auto-generated, served to Sacred via fs_override
        +-- scripts/          <- e.g. custom/scripts/us/global.res (inline text)
```

Anything outside `custom/lua/lib/` is yours to edit. `custom/bin/` is generated
by the bake — you don't edit it directly.

A mod's location decides which game file it overrides. A file at
`custom/lua/bin/TYPE_NPC_GLADIATOR/QuestCode.lua` bakes to
`custom/bin/TYPE_NPC_GLADIATOR/QuestCode.bin`, which the fs_override hook then
serves whenever Sacred opens `bin/TYPE_NPC_GLADIATOR/QuestCode.bin`.

## Verifying the install

1. Launch Sacred (via Steam or directly).
2. Look at `sdk/logs/sdk_loaded.log`. On a working install you will see a
   `DllMain DLL_PROCESS_ATTACH` banner with the exe path, then bake lines like
   `[lua_bake] baked '...' -> '...'`.
3. The SacredSDK overlay (toggle **F11** to interact) shows live bake stats:
   `baked files`, `baked records`, and the last `status`.

A quick override smoke test, from the game root:

```cmd
copy scripts\us\global.res custom\scripts\us\global.res
:: launch Sacred, reach the main menu
```

The overlay's `Custom/ overrides` panel should then show `redirected` >= 1 with
`last` pointing at `scripts\us\global.res -> custom\scripts\us\global.res`.

## Rolling back

Delete the proxy and restore the original:

```cmd
del ijl15.dll
ren ijl15_real.dll ijl15.dll       :: or: copy /y ijl15_real.dll ijl15.dll
```

Deleting an individual override file under `custom/` restores that one vanilla
file on the next launch; the SDK is fully reversible.

## Next steps

- [Writing Your First Mod](Writing-Your-First-Mod) — the three authoring layers
  and your first quest.
- [Quests and Dialog Authoring](Quests-and-Dialog-Authoring) — the bake-time
  quest / dialog / text / state system.
- [Lua API Reference](Lua-API-Reference) — the full `sacred.*` runtime API.
