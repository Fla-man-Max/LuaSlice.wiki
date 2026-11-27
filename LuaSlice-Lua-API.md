The original LuaSlice API for `.lua` and `.luag` scripts. Where scripts live, how they load, and how reload works.

## Current API Audit

- This page is built from `changelogs/LuaSlice Lua API.md` in the LuaSlice source.
- `LuaScriptManager.hx` has 247 `Lua.register` calls (244 unique names, aliases included), plus the helper layer in `LuaApiPrelude.hx`.
- Functions removed from the current bridge are not listed here.
- Compatibility aliases are listed only when the current helper or native bridge still defines them.
- Use `LuaSlice.api.list()` inside the game to inspect the API available in the running build.
- Use `LuaSlice.api.find('functionName')` to inspect one function before depending on it.
- Native file access and native video playback are unavailable on HTML5.

## Script Types

- `.lua`: isolated script environment.
- `.luag`: global shared script environment.
- `.luag` is best for shared modules, global toggles, and compatibility helpers.
- `.ss`: isolated SScript with Haxe-style syntax.
- `.ssg`: global SScript loaded for every matching state.
- `.nx`: isolated NxScript bytecode script.
- `.nxg`: global NxScript loaded for every matching state.

LuaSlice uses the real SScript and NxScript interpreters. AngelScript is not disguised as another language: `.as` and `.asg` are not loaded unless a genuine, cross-platform AngelScript backend is added.

## Main Script Folders

On Windows and Linux, `mods/` is next to the game executable. On Android, it's under `Android/data/me.luaslice/files/mods/`. These paths are for LuaSlice's own scripts; see [the Psych API guide](Psych-Lua-API) for `.luap` and `.luapg`.

- `mods/global.lua`
- `mods/global.luag`
- `mods/scripts/global.lua`
- `mods/scripts/global.luag`
- `mods/scripts/*.lua`
- `mods/scripts/*.luag`
- `mods/scripts/lua/*.lua`
- `mods/scripts/luag/*.luag`
- `mods/scripts/menu/*.lua`
- `mods/scripts/menu/*.luag`
- `mods/scripts/options/*.lua`
- `mods/scripts/options/*.luag`
- `mods/scripts/pause/*.lua`
- `mods/scripts/pause/*.luag`
- `mods/scripts/freeplay/*.lua`
- `mods/scripts/freeplay/*.luag`
- `mods/scripts/story/*.lua`
- `mods/scripts/story/*.luag`
- `mods/scripts/results/*.lua`
- `mods/scripts/results/*.luag`
- `mods/scripts/characters/CharacterId.lua`
- `mods/scripts/characters/CharacterId.luag`
- `mods/scripts/song-SongId.lua`
- `mods/scripts/song-SongId.luag`
- `mods/scripts/stage-StageId.lua`
- `mods/scripts/stages/StageId.lua`
- `mods/<mod name>/scripts/*.lua`
- `mods/<mod name>/scripts/*.luag`
- `mods/<mod name>/scripts/lua/*.lua`
- `mods/<mod name>/scripts/luag/*.luag`
- `mods/<mod name>/scripts/menu/*.lua`
- `mods/<mod name>/scripts/options/*.luag`
- `mods/<mod name>/scripts/pause/*.luag`
- `mods/<mod name>/songs/SongId/script.lua`
- `mods/<mod name>/songs/SongId/script.luag`
- `mods/<mod name>/data/songs/SongId/script.lua`
- `mods/<mod name>/data/songs/SongId/script.luag`
- `mods/<mod name>/gameplay/songs/SongId/script.lua`
- `mods/<mod name>/gameplay/songs/SongId/script.luag`
- `mods/<mod name>/scripts/songs/SongId/script.lua`
- `mods/<mod name>/scripts/states/StateClass.lua`
- `mods/<mod name>/scripts/states/StateClass.luag`
- `mods/<mod name>/stages/StageId.lua`

For gameplay, use `mods/<mod name>/gameplay/songs/<songId>/` and enable the mod. The older `songs/<songId>/`, `data/songs/<songId>/` and `scripts/songs/<songId>/` locations also work. Matching filenames load once: mod priority comes first, then the Preview 4 folder within the same mod. The folder limits when the script runs; the extension controls its Lua environment. A `.luag` inside a song folder still only loads for that song.

Independent mods each keep their generic global scripts. Inside one mod, `scripts/global.lua` takes precedence over the legacy root `global.lua` alias; the same applies to `.luag`. Character-prefixed scripts only run for that character, not as generic globals.

Menu and class-scoped state scripts also run for each enabled mod, in mod order. Within one mod, the canonical class path wins over its legacy aliases. A disabled mod named `scripts` is not treated as the loose `mods/scripts` directory.

Shared `.luag` helpers are also discovered outside songs. Files in `scripts/menu`, `scripts/options`, `scripts/freeplay`, `scripts/story` and `scripts/results` belong to those screens. Class scripts use `scripts/states/<ClassName>.lua` or `.luag`; `PlayState` scripts use the gameplay manager, not a second menu manager.

`onCreatePost` runs after the screen is created. Use it when accessing built-in menu items. Lua-created sprites, text and menus belong to the screen that loaded the script and are removed with it. Shared variables belong to that manager's lifetime; changing screens creates a new environment rather than preserving arbitrary Lua globals forever.

### SScript And NxScript Folders

- `mods/global.ssg` and `mods/global.nxg`
- `mods/scripts/global.ssg` and `mods/scripts/global.nxg`
- Global `.ssg` and `.nxg` files anywhere below `mods/scripts`
- `mods/StateClass.ss` and `mods/StateClass.nx`
- `mods/scripts/StateClass.ss` and `mods/scripts/StateClass.nx`
- `mods/scripts/states/StateClass.ss` and `mods/scripts/states/StateClass.nx`
- `mods/SongId.ss` and `mods/SongId.nx`
- `mods/scripts/songs/SongId.ss` and `mods/scripts/songs/SongId.nx`
- Local `.ss` and `.nx` files below `mods/scripts/gameplay` in PlayState
- The same paths inside every enabled mod folder

SScript and NxScript receive `state`, `game`, and `playState`, plus `FlxG`, `Paths`, `Preferences`, `Conductor`, `Save`, and `Json`. Supported hooks include `onCreate`, `onUpdate`, `onFocusGained`, `onFocusLost`, `onStepHit`, `onBeatHit`, and `onDestroy`.

## Script Folder Rules

- `scripts/lua` loads `.lua` only.
- `scripts/luag` loads `.luag` only.
- `scripts/menu` loads in the Main Menu.
- `scripts/options` loads in Options.
- `scripts/pause` loads in PlayState and can configure the pause menu.
- `scripts/freeplay`, `scripts/story`, and `scripts/results` load for their matching screens.
- `scripts/characters/CharacterId` loads when that Player, Opponent, or Girlfriend becomes active.
- Chart Editor Playtest's `Enable Song Scripts` controls song-scoped `.hxc` and `.luag` scripts, not `.lua` scripts.
- PlayState also scans `modules`, `module`, `ui`, `UI`, `gameplay`, `opponent`, `player`, `songs`, `stages`, `characters`, `events`, `notekinds`, `players`, `shaders`, `dialogue`, and `levels` under each scripts folder.

## Require Paths

- `mods/?.lua`
- `mods/?.luag`
- `mods/?/init.lua`
- `mods/?/init.luag`
- `mods/scripts/?.lua`
- `mods/scripts/?.luag`
- `mods/scripts/?/init.lua`
- `mods/scripts/?/init.luag`
- `mods/<mod name>/?.lua`
- `mods/<mod name>/?.luag`
- `mods/<mod name>/?/init.lua`
- `mods/<mod name>/?/init.luag`
- `mods/<mod name>/script/?.lua`
- `mods/<mod name>/script/?.luag`
- `mods/<mod name>/scripts/?.lua`
- `mods/<mod name>/scripts/?.luag`

## Hot Reload

- `F5` reloads Lua in PlayState.
- `reloadLuaScripts()` requests the same reload from Lua.
- `onReload()` runs after reload.
- Lua-created sprites, text, sounds, tweens, timers, menus, shaders, and registered objects are cleaned before reload.
