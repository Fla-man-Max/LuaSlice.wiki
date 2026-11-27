Events you can place in the Chart Editor without writing a script.

## LuaSlice Chart Events

- `PreloadResource`
- `ChangeCharacter` with optional `preload`
- `ChangeStage` with optional `preload`
- `FocusCamera` with fixed-position or character-follow targeting
- `ZoomCamera`, `SetCameraBop`, and `SetTargetBopSpeed`
- `PlayAnimation` for characters and named stage objects
- `PlayAudio` with `play`, `resume`, `volume`, `pause`, and `stop` actions
- `Overlay` and `Blackout`
- `HealthDrain` with Player/Opponent targeting and optional score changes
- `HUDFade` with Both, Player, and Opponent targeting for icons, notes, and strumlines
- `PlayDialogue`
- `PlayCountdown`
- `CameraFlash` and `CameraShake`
- `StageObjectControl`
- `ScrollSpeed` with optional `returnToOriginal`

These are normal Chart Editor events. File fields use explicit paths and start at `assets/` by default. Character targets use BF, Dad, or GF choices and named stage objects use the Object target. Play Dialogue lists available conversation JSON files, preloads their music, speakers, and dialogue boxes, then releases them when the conversation closes. F5 and song retries remove active event effects before the song is restored. Change Character reloads the character script when the same slot changes more than once. The removed Shader chart event is not part of this list; Lua shader APIs remain available to scripts.

### Following a moving character

In a Focus Camera event, enable **Camera Follow Character** and choose Player, Opponent, or Girlfriend. The camera keeps the character's camera offsets and follows position changes from scripts and tweens, including while the event's camera transition is running. Leaving the checkbox off keeps the fixed-focus behavior used by older charts.

Another Focus Camera event replaces the target. Explicit scripted camera positioning takes over from character tracking.

### Play Animation notes

Choose `play_animation` in Note Data. Set Character Target, the exact Animation Name (or its configured atlas prefix), and Force Animation. Auto targets the owner of the note; Player, Opponent, and Girlfriend select a particular character. Existing named-prop targets in charts are still supported.

Force Animation restarts the requested animation immediately. With it off, the character's normal interruption rules apply. The note keeps normal scoring and does not also trigger the usual directional singing animation. Missing characters or animations are logged without stopping the song. Holds trigger the animation on the initial hit, not on each hold segment.

Saved parameter names remain `target`, `animation`, and `force`. Older charts using numeric force values still load.
