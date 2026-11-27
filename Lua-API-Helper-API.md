The namespaced helpers (`sprite`, `tween`, `camera`, `shader` and friends).

## New Helper API

### Docs
- `LuaSlice.version`
- `LuaSlice.versionAtLeast(version)`
- `requiresLuaSlice(version)`
- `LuaSlice.api.list(category?)`
- `LuaSlice.api.find(name)`
- `LuaSlice.api.docs()`
- `LuaSlice.api.writeDocs(path?)`

### Debug
- `debug.print(message)`
- `debug.info(message)`
- `debug.warn(message)`
- `debug.error(message)`

### Properties
- `property.get(path)`
- `property.set(path, value)`
- `property.setMany(target, values)`
- `property.ref(path)`

### Window
- `window.setTitle(title)`

### Sprites
- `sprite.create(tag, data, x?, y?)`
- `sprite.add(tag, options?)`
- `sprite.remove(tag)`
- `sprite.exists(tag)`
- `sprite.set(tag, values)`
- `sprite.setAlpha(tag, value)`
- `sprite.setCamera(tag, camera)`
- `sprite.setLayer(tag, layer)`

Named layers:
- `background`
- `stage`
- `characters`
- `foreground`
- `hud`
- `top`

### Groups
- `group.create(name)`
- `group.add(name, tag)`
- `group.each(name, callback)`
- `group.set(name, values)`
- `group.setAlpha(name, alpha)`
- `group.setLayer(name, layer)`
- `group.tween(name, values, duration, options?)`
- `group.remove(name, tag?)`

### Camera
- `camera.setZoom(cameraName, zoom)`
- `camera.flash(cameraName, color, duration)`
- `camera.shake(cameraName, intensity, duration)`
- `camera.tween(cameraName, values, duration, ease?)`

### Characters And Stages
- `character.exists(target)`
- `character.playAnim(target, animation, force?, reversed?, frame?)`
- `stage.exists(id)`
- `stage.change(id)`
- `option.exists(key)`

### Shaders
- `shader.init(name, tag?)`
- `shader.make(tag, path, vertex?)`
- `shader.apply(target, tag)`
- `shader.remove(target)`
- `shader.exists(tag)`
- `shader.setColor(tag, property, color)`
- `shader.tween(tag, property, from, to, duration, ease?, tweenTag?)`
- `initLuaShader(name, tag?)`
- `makeLuaShader(tag, pathOrSource?, vertexPathOrSource?)`
- `setLuaShader(tag, target)`
- `setShaderOnSprite(sprite, tag)`
- `removeLuaShader(target)`
- `setLuaCameraShader(tag, camera?)`
- `removeLuaCameraShader(camera?)`
- `setLuaShaderFloatSimple(tag, name, value)`
- `setShaderColor(tag, property, color)`

Named stage objects can be targeted with `object:<name>`, for example `setShaderOnSprite("object:streetLamp", "rim")`. `DropShadowShader` supports `color`, `angle`, `distance`, `strength`, `threshold`, `antialiasAmt`, `baseHue`, `baseSaturation`, `baseBrightness`, `baseContrast`, and `maskThreshold`.

### Save
- `save.get(key, fallback?)`
- `save.set(key, value)`
- `save.flush()`
- `getLuaSave(key, fallback?)`
- `setLuaSave(key, value)`
- `flushSave()`

### Sound
- `sound.play(tag, key, volume?, looped?)`
- `sound.stop(tag)`
- `sound.exists(tag)`

### Scripts
- `script.disableHook(name)`
- `script.enableHook(name)`
- `script.getName()`
- `script.getPath()`
- `script.reload()`
- `script.stop()`
- `script.setPriority(priority)`
- `disableLuaHook(name)`
- `enableLuaHook(name)`

### Tweens And Timers
- `tween.to(target, values, duration, options?)`
- `tween.cancel(tag)`
- `tween.pause(tag)`
- `tween.resume(tag)`
- `timer.after(delay, callback)`
- `timer.every(delay, callback)`

### Song Events
- `song.getPosition()`
- `song.atBeat(beat, callback)`
- `song.atStep(step, callback)`
- `song.betweenBeats(firstBeat, lastBeat, callback)`
- `event.on(name, callback)`
- `event.once(name, callback)`
- `event.once(name, value, callback)`

### Options Schema
- `options.page(id, config)`

The config accepts `name`, `position`, and an `items` array containing `checkbox`, `number`, or `enum` entries. The older simple option helpers remain supported.

### Menus
- `addLuaMainMenu(id, position, target, assetPath?, animName?)`
- `makeLuaMenuSimple(id, items, x?, y?, spacing?)`
- `makeLuaImageMenuSimple(id, items, x?, y?, spacing?)`
