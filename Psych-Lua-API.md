Run Psych Engine 1.0.4 Lua scripts as `.luap` and `.luapg` files.

## API guide

### LuaSlice custom script events

HScript can dispatch a custom event through the current state:

```haxe
import funkin.modding.events.ScriptEvent.CustomScriptEvent;
import funkin.play.PlayState;

var event = new CustomScriptEvent("my-mod:phase", true);
event.data.set("phase", 2);
PlayState.instance.dispatchEvent(event);
trace(event.eventCanceled);
```

Receive it from a `.luap` or `.luapg` script:

```lua
function onCustom(id, data)
    if id == 'my-mod:phase' and data.phase == 2 then
        return Function_Stop
    end
end
```

Lua receives a snapshot of the data, not a live Haxe Map. HScript, SScript and NxScript receive the event itself and can edit its Map, call `cancel()` or `stopPropagation()`. Cancellation prevents the sender's associated behavior only when the sender checks `eventCanceled`; it does not stop propagation. Ordinary chart events still use `onEvent`.

Requires LuaSlice v0.1.0 or newer. This port follows Psych Engine 1.0.4 while using V-Slice's gameplay and asset formats. The current migration targets FNF Preview 4; `vSliceVersion` reads the version from the running game's metadata.

Scripts run on LuaJIT 2.1, using hxluajit 1.0.5 and hxluajit-wrapper 1.0.0. Haxe calls use Iris 1.1.3.

LuaJIT uses Lua 5.1 syntax. If you're moving a Lua 5.4 script over, use `math.floor(a / b)` for floor division and the `bit` library for bitwise operations. Lua 5.4 variable attributes and compiled bytecode won't work. `table.pack` and `table.unpack` are included. Share the script source with your mod; native FFI code may not work on another platform.

## Installation and script folders

Put your mod in `mods`, include `_polymod_meta.json`, and enable it. Disabled mods won't load scripts. Set the metadata's `api_version` to the FNF version, such as `0.8.6`, not the LuaSlice or Psych version.

Each Lua file has its own globals. The following folders are relative to the mod:

| Folder | When it loads |
| --- | --- |
| `*.luapg` at the mod root, or `scripts/*.luapg` | Every song |
| `scripts/*.luap` | Every song, following Psych's folder convention |
| `data/<song-id>/*.luap`, `data/songs/<song-id>/*.luap`, or `songs/<song-id>/*.luap` | That song |
| `gameplay/songs/<song-id>/*.luap` | That song, using Preview 4 paths |
| `stages/<stage-id>.luap` | The current stage |
| `gameplay/stages/<stage-id>/<stage-id>.luap` | The current stage, using Preview 4 paths |
| `characters/<character-id>.luap` | Each character used by that stage |
| `gameplay/characters/<character-id>/<character-id>.luap` | Each active character, using Preview 4 paths |
| `custom_notetypes/<kind>.luap` | A note kind present in the chart |
| `custom_events/<event-name>.luap` | An event present in the chart |

Rename your Psych scripts from `.lua` to `.luap`. For a script that runs in every song, put a `.luapg` file in the mod root or `scripts/`.

The song, stage, character, custom-event and custom-note locations also accept `.luapg`. When both layouts contain the same logical script, the Preview 4 path wins within that mod. A higher-priority mod still overrides a lower-priority mod regardless of its folder layout. Disabled mods are not scanned.

`.luapg` means global discovery, not a shared Lua interpreter: each Psych file keeps its own globals, as in Psych Engine. Use `getVar` / `setVar` or explicit script calls to share data during the song. LuaSlice's original `.luag` scripts are a separate runtime.

Lua note callbacks receive the Psych scalar arguments. File-based HScript note callbacks receive the live V-Slice `NoteSprite` or `SustainTrail`, not a Psych `Note`: use `note.noteData` for its chart data and `note.direction` (heads) or `note.noteDirection` (holds) for the lane. Do not retain recycled note sprites across songs. Pre-hit hooks run before the hit; normal hit hooks run after the native hit.

Global means it loads in every song, not that all scripts share variables. Each Psych script has its own Lua state. Use `setVar`/`getVar` or the cross-script helpers to share values.

Match your folder and file names to the chart IDs, including capitalization. This matters on Android. `addLuaScript('path/name')` looks for `.luap`; include the extension when loading a `.luapg` file.

Assets go in `images/`, `sounds/`, `music/`, `fonts/`, and `shaders/` inside your mod. Leave off the extension when using image and sound helpers. `require` can load Lua modules from your mod too.

Only run mods you trust. Lua's standard libraries are still available, so this is not a security sandbox for an entire mod. Haxe imports and reflection through the Psych bridge now respect LuaSlice's existing class and field restrictions; filesystem, process-launching and interpreter internals are not exposed through that bridge.

On Windows and Linux, `mods/` is next to the game executable. On Android, it's in the app's data folder under `Android/data/me.luaslice/files/mods/`. Use the Mods menu to enable the mod.

To try a script on Tutorial only, save the example below as `data/songs/tutorial/message.luap` inside an enabled mod.
