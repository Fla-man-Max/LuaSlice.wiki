The flat functions registered by the native bridge, plus compatibility aliases.

## Raw Bridge API

### Core
- `debugPrint(message)`
- `luaTrace(message)`
- `debugInfo(message)`
- `debugWarn(message)`
- `debugError(message)`
- `reloadLuaScripts()`
- `setLuaWindowTitle(title)`
- `getCurrentLuaScriptPath()`
- `stopCurrentLuaScript()`
- `setCurrentLuaScriptPriority(priority)`
- `jsonParse(text)`
- `jsonStringify(value, indentation?)`
- `fileExists(path)`
- `directoryExists(path)`
- `readTextFile(path)`
- `writeTextFile(path, text)`
- `randomFloat(min?, max?)`
- `randomInt(min?, max?)`
- `openLuaState(target, args?)`
- `openLuaSubState(target, args?)`

### Event Control
- `getCurrentEvent()`
- `getEventField(path)`
- `setEventField(path, value)`
- `cancelEvent()`
- `stopEventPropagation()`

### Reflection And Objects
- `getProperty`
- `setProperty`
- `setProperties`
- `getPropertyRef`
- `setPropertyRef`
- `objectExists`
- `getObjectProperty`
- `setObjectProperty`
- `callMethod`
- `classExists`
- `getStaticProperty`
- `setStaticProperty`
- `callStatic`
- `createInstance`
- `storeObject`
- `forgetObject`
- `addObjectToState`
- `removeObjectFromState`
- `destroyObject`
- `getArrayLength`
- `getArrayItem`
- `setArrayItem`

### Input
- `keyPressed(key)`
- `keyJustPressed(key)`
- `keyJustReleased(key)`
- `mouseX()`
- `mouseY()`
- `mousePressed()`
- `mouseJustPressed()`
- `mouseJustReleased()`

### Song And PlayState
- `getSongPosition`
- `getBeat`
- `getStep`
- `getSongName`
- `getDifficulty`
- `getVariation`
- `getStageId`
- `changeStage`
- `changeCharacter`
- `getPlaybackRate`
- `setPlaybackRate`
- `getScrollSpeed`
- `setScrollSpeed`
- `getChartNotes`
- `getChartEvents`
- `setBotplay`
- `setPracticeMode`
- `getPreference`
- `setPreference`
- `getHealth`
- `setHealth`
- `addHealth`
- `getScore`
- `setScore`
- `addScore`
- `getCombo`
- `setCombo`
- `getAccuracy`
- `getTallies`
- `setVocalsVolume`
- `startCountdown`
- `startConversation`
- `endSong`
- `restartSong`

### Strumlines
- `setStrumlinePosition(target, x, y)`
- `setStrumlineAlpha(target, alpha)`
- `setStrumlineVisible(target, visible)`
- `setStrumlineNotePosition(target, direction, x, y)`
- `playStrumlineAnimation(target, direction, animation)`

Strumline targets are `player`, `opponent`, or `dad`. Directions use `0` through `3`. Animation names are `static`, `press`, `confirm`, `holdConfirm`, or `splash`.

### Screen
- `getScreenWidth`
- `getScreenHeight`
- `setFullscreen`
- `getMemoryUsageMB`
- `getDebugDisplayVisible`
- `setDebugDisplayVisible`

### Sprites And Text
- `addSprite(tag, asset, x?, y?, camera?, zIndex?, animated?)`
- `loadGraphic`
- `loadSparrow`
- `makeSolidSprite(tag, x?, y?, width?, height?, color?, camera?, zIndex?)`
- `removeSprite`
- `setSpriteCamera`
- `addText`
- `setText`
- `setTextFormat`
- `removeText`
- `setObjectCamera`
- `setObjectPosition`
- `getObjectX`
- `getObjectY`
- `getObjectWidth`
- `getObjectHeight`
- `getObjectAlpha`
- `getObjectVisible`
- `getObjectAngle`
- `setObjectScale`
- `setObjectSize`
- `setObjectAlpha`
- `setObjectVisible`
- `setObjectAngle`
- `setObjectColor`
- `setObjectVelocity`
- `setObjectAcceleration`
- `setObjectScrollFactor`
- `setObjectZIndex`
- `screenCenter`
- `killObject`
- `reviveObject`
- `addAnimByPrefix`
- `playAnim`
- `hasAnim`

### Lua Options
- `defineLuaOption`
- `getLuaOption`
- `setLuaOption`
- `hasLuaOption`
- `luaStageExists`
- `removeLuaOption`
- `getLuaOptions`
- `createLuaOptionPage`
- `addLuaCheckbox`
- `addLuaNumber`
- `addLuaEnum`

### Lua Menus And Pause
- `createLuaMenu`
- `createLuaImageMenu`
- `addLuaMainMenuItem`
- `configureLuaPauseMenu`
- `setLuaPauseOptions`
- `setLuaPauseOptionsBehavior`
- `setLuaPauseMenuItem`
- `setLuaMenuItems`
- `setLuaMenuPosition`
- `showLuaMenu`
- `hideLuaMenu`
- `removeLuaMenu`
- `getLuaMenuSelected`

Pause item targets include `resume`, `restartSong`, `changeDifficulty`, `practiceMode`, `exitToMenu`, `options`, `callback`, and custom `.hx` or `.hxc` state classes. Pause-opened Options behavior can be configured with `hideExit` and `howExit`.

### Shader Bridge
- `initLuaShaderRaw`
- `initLuaShader`
- `makeLuaShader`
- `setLuaShader`
- `setShaderOnSprite`
- `createShader`
- `destroyShader`
- `luaShaderExists`
- `setShaderFloat`
- `setShaderFloatArray`
- `setShaderInt`
- `setShaderBool`
- `setShaderColor`
- `tweenShaderFloat`
- `applyShader`
- `clearShader`
- `applyCameraShader`
- `clearCameraShader`

### Audio And Video
- `playSound`
- `stopSound`
- `pauseSound`
- `resumeSound`
- `setSoundVolume`
- `soundExists`
- `playMusic`
- `stopMusic`
- `pauseMusic`
- `resumeMusic`
- `setMusicVolume`
- `playVideo`
- `pauseVideo`
- `resumeVideo`
- `finishVideo`
- `isVideoPlaying`

### Raw Tweens And Timers
- `tween`
- `cancelTween`
- `pauseTween`
- `resumeTween`
- `runTimer`
- `cancelTimer`

### Cameras
- `setCamZoom`
- `cameraFlash`
- `cameraFade`
- `cameraShake`
- `setCameraZoom`
- `setCameraAlpha`
- `setCameraBgColor`
- `setCameraVisible`
- `setCameraPosition`
- `setCameraFollow`
- `setCameraBop`
- `setHealthBarColors`
- `resetCamera`
- `tweenCameraZoom`
- `tweenCameraToPosition`
- `cancelCameraTweens`
- `tweenScrollSpeed`
- `cancelScrollSpeedTweens`

### Paths
- `pathImage`
- `pathSound`
- `pathMusic`
- `pathFont`
- `pathFile`
- `pathJson`

### Compatibility Aliases
- `makeLuaSprite`
- `makeAnimatedLuaSprite`
- `makeGraphic`
- `addLuaSprite`
- `removeLuaSprite`
- `makeLuaText`
- `setTextString`
- `removeLuaText`
- `doTween`
- `doTweenX`
- `doTweenY`
- `doTweenAlpha`
- `doTweenAngle`
- `runTimer`
- `cancelTimer`

LuaSlice warns once when some old aliases are used, then keeps the script running.
