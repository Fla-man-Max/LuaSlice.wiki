What behaves differently because LuaSlice runs on V-Slice.

## Differences from Psych Engine

Song scripts can go in `data/songs/<song-id>/`, such as `data/songs/black-knife/knightscript.luap`. The loader can match `Black-Knife` to `black-knife` if there is only one matching folder. Images and audio have the same fallback, but it's better to fix the capitalization in your files.

`addCharacterToList(id, role)` preloads a V-Slice character. `triggerEvent('Change Character', role, id)` changes the character and health icon. Use `bf`/`boyfriend`/`0`, `dad`/`1`, or `gf`/`2` for the role. The character needs V-Slice JSON and its assets; Psych character JSON isn't converted by these calls.

You can use `curCharacter`, `imageFile`, and `healthColorArray`. Set `isCameraOnForcedPos` to keep FocusCamera events from overriding your scripted camera position.

Sprites made from a current Sparrow character's `imageFile` reuse its frames and animation names, which is useful for ghost trails. Animate and MultiAtlas characters aren't converted to Sparrow sprites.

Adding the Lua API doesn't make a whole Psych mod work unchanged. Songs, characters, stages, events, note styles, and assets still need to work with V-Slice. Scripts that access Psych-only class fields will need changes too.

- `boyfriend`, `dad`, `gf`, `camGame`, `camHUD`, `camOther`, `camFollow`, `notes`, `unspawnNotes`, `playerStrums`, `opponentStrums`, and `strumLineNotes` refer to V-Slice objects. Receptor indexes are 0–3 for the opponent and 4–7 for the player. Active-note indexes can change between frames.
- Holds use continuous trails, not separate sustain sprites. While a hold is being hit, note callbacks run at step intervals with `isSustainNote = true`.
- `texture`, `noteSplashTexture`, `antialiasing`, `ignoreNote`, `hitCausesMiss`, `missHealth`, `hitHealth`, and `noteSplashDisabled` work with the group/property helpers. Settings made before a note spawns are applied to its sprite, without carrying over to other notes when that sprite is reused.
- `ignoreNote` removes miss and dropped-hold penalties. Players can still hit the note, but botplay skips it. `hitCausesMiss` takes away the amount in `missHealth` when hit; zero is allowed.
- Custom note heads use Sparrow atlases. Hold frames use `<color> hold piece` and `<color> hold end` prefixes; purple also accepts Psych's legacy `pruple end hold` name. The first numerically sorted frame is used for each body and cap; animated hold textures are not supported. Trimmed frames keep their offsets, and missing hold frames leave the native trail in place. For the `pixel` note style, Psych pixel sheets go in `images/pixelUI`: four columns and five rows for the notes, four columns and two rows for `nameENDS.png`. Both formats convert to continuous holds without changing V-Slice's hold timing or scoring.
- `noteSplashTexture` supports legacy Psych Sparrow splash atlases, with names such as `note splash purple1`. If the atlas is missing, the game keeps the normal splash and logs a warning. Advanced Psych 1.0 splash settings aren't converted.
- `triggerVSliceEvent` takes a V-Slice event's values as an object. `triggerEvent` passes Psych's `value1` and `value2` to Lua callbacks. Not every built-in Psych event has an implementation.
- `.hxc` modules still use FNF's HScript system. `runHaxeCode` uses Iris separately for each Lua script. Lua cross-script calls don't call `.hxc` modules.
- `camOther` is the cutscene camera. Character animation names and the game's default cameras keep their V-Slice names.
- `saveFile`, `deleteFile`, and directory helpers stay inside your mod folder, even with an old absolute-path flag.
- Psych achievements, dialogue JSON, FlxAnimate-specific Lua helpers, rating overrides, and Psych-only class fields aren't supported here. Use V-Slice's systems or adjust the script.

Use `isLuaFunctionSupported('callbackName')` to check whether an API function is available. The registered names and signatures are in `source/funkin/modding/psychlua/PsychLuaAPI.hx`.

## Credits

Based on the Lua API from Psych Engine 1.0.4 by Shadow Mario, RiverOaken, and contributors, adapted for LuaSlice and V-Slice. Psych Engine's Apache-2.0 license is in `licenses`.

FNF, LuaJIT, hxluajit, hxluajit-wrapper, and Iris keep their original credits and licenses.
