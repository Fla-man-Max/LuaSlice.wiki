Changes to the Psych Lua API in LuaSlice.

## [0.2.0] - 2026-10-26

### Added

- `addHScript`, `removeHScript`, `callOnHScript`, and `setOnHScript`. Loaded HScript files receive gameplay hooks, and `callOnScripts` and `setOnScripts` reach them too.
- `addToGroup` and `removeFromGroup`.
- Adobe Animate atlas functions: `makeFlxAnimateSprite`, `loadAnimateAtlas`, `addAnimationBySymbol`, and `addAnimationBySymbolIndices`.
- `loadMultipleFrames`, `insertToCustomSubstate`, `exitSong`, `loadSong`, `getModSetting`, `startVideo`, `startDialogue`, and `updateScoreText`.
- Rating setters, `onRecalculateRating`, and the rating, miss, hit, combo, botplay, and practice globals from Psych 1.0.4.

### Compatibility

- V-Slice has no Psych time bar. `setTimeBarColors` reports an unsupported-feature error; `isLuaFunctionSupported('setTimeBarColors')` returns `false`.
- `startDialogue` uses V-Slice conversations, not Psych dialogue JSON. A path uses its file name as the conversation id.
- `getModSetting` reads saved values or defaults from the mod's `data/settings.json`.
- `loadSong` uses V-Slice song ids; spaces become dashes and names are lowercased.
- File-based HScript keeps LuaSlice's existing import restrictions and error reporting.
- Animate atlases use the standard `Animation.json` and spritemap filenames. Custom JSON filenames are not supported.
- Videos use the engine's skippable, non-looping cutscene playback. Unsupported video options report an error rather than being silently ignored.

## [0.1.5] - 2026-10-22

### Added

- LuaSlice custom script events call `onCustom(id, data)`. Return `Function_Stop` to cancel a cancelable event. This is a LuaSlice extension, separate from Psych chart events.
- Haxe string-keyed Maps, including nested custom-event data, convert to Lua tables.
- Sparrow hold bodies and end caps convert to continuous trails, preserving frame trim offsets, proportions and downscroll.

### Fixed

- Closing or unloading a script inside a callback waits until that callback returns before closing its Lua state.
- Failed initialization and reload validation release their Lua states instead of leaving them registered.
- Reloading clears old note overrides and owned splash sprites, and restores native note graphics.
- Custom note-type scripts load in a consistent order.
- Generated hold textures are reused by matching notes and released after their final user is gone during reload or song cleanup.
- `onSpawnNote` receives the note's strum time as its fifth argument, matching Psych 1.0.4.

### Changed

- Script errors include the runtime, mod path, callback and Lua traceback. Identical errors are reported once per script instance.

## [0.1.0] - 2026-09-28

### Added

- Added the Psych Engine 1.0.4 Lua API to LuaSlice.
- Added `.luap` and `.luapg` scripts for songs, stages, characters, custom events, and note types.
- Added script hot reload, including F5 and automatic file watching.

### Changed

- Switched from hxlua to hxluajit and hxluajit-wrapper.
- LuaSlice's existing `.lua` and `.luag` scripts still use their own API.
