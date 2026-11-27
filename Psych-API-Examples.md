Small scripts that use the Psych-style functions.

## Script examples

### Text and a solid-color sprite

```lua
function onCreate()
    makeLuaSprite('panel', nil, 24, 24)
    makeGraphic('panel', 380, 80, '14243A')
    setObjectCamera('panel', 'hud')
    addLuaSprite('panel', true)

    makeLuaText('message', 'Hello from Lua!', 350, 40, 45)
    setTextSize('message', 24)
    setTextColor('message', 'A7E8FF')
    addLuaText('message')
end
```

### Tween, timer, and callbacks

Add this to the text-and-sprite example above.

```lua
function onCreatePost()
    doTweenAlpha('fadePanel', 'panel', 0.5, 0.4, 'quadOut')
    runTimer('changeMessage', 2)
end

function onTimerCompleted(tag, loops, loopsLeft)
    if tag == 'changeMessage' then
        setTextString('message', 'Timer finished')
    end
end

function onTweenCompleted(tag, target)
    debugPrint('Completed', tag, target)
end
```

### Custom note type

Save this as `custom_notetypes/Bonus.luap`, then set a note's kind to `Bonus` in the chart editor.

```lua
function goodNoteHit(id, direction, noteType, isSustainNote)
    if noteType == 'Bonus' and not isSustainNote then
        addHealth(0.04)
        addScore(50)
    end
end
```

### Moving the camera on a beat

```lua
function onBeatHit()
    if curBeat == 16 then
        triggerVSliceEvent('FocusCamera', {
            char = 0,
            x = 0,
            y = -40,
            duration = 4,
            ease = 'quad',
            easeDir = 'Out'
        })
    end
end
```

### Saving mod settings

```lua
function onCreate()
    initSaveData('settings')
    local visits = getDataFromSave('settings', 'visits', 0)
    setDataFromSave('settings', 'visits', visits + 1)
    flushSaveData('settings')
end
```

### Reloading

Press **F5** to use the game's normal reload, including Psych scripts. There is no separate Psych reload shortcut.

Scripts can still call `reloadLuaScripts()` to reload just the Psych scripts, or `setLuaAutoReload(true)` to check for file changes once per second. The following describes that script-only reload, not F5's full game-state reload.

If an edited file has a syntax error, the current scripts keep running. Other errors show the script and callback name. Changes a script already made aren't automatically undone.

Reload clears the scripts' sprites, text, timers, tweens, sounds, save handles, and Haxe interpreters. It then calls `onCreate`, `onCreatePost`, and `onReload`. The music keeps playing. Values saved with `setVar` survive reload; ordinary Lua globals reset.

In LuaSlice, `onCreate` runs after the stage, characters, and receptors are ready, before the countdown. This is later than in Psych.

## Advanced script examples

### Calling Haxe from Lua

```lua
function onCreate()
    local result = runHaxeCode('return 6 * 7;')
    debugPrint(result)
    runHaxeCode([[
        function doubleValue(value) {
            return value * 2;
        }
    ]])
    debugPrint(runHaxeFunction('doubleValue', {21}))
end
```

In Haxe code, `game` is the current PlayState. `FlxG`, `FlxSprite`, `FlxText`, `FlxCamera`, `FlxTween`, `FlxEase`, `FlxTimer`, `Paths`, `PlayState`, `Conductor`, `ShaderFilter`, and `FlxRuntimeShader` are already available. The bridge also includes `Assets`, `Preferences`, `Constants`, `FunkinSprite`, `FlxObject`, `FlxMath`, `FlxPoint`, `StringMap`, `IntMap`, `Json` and `Lambda`. `Reflect` and `Type` use the engine's safe reflection helpers.

Use `addHaxeLibrary('TypeName', 'package.name')` for another permitted class compiled into the game. It returns false for a missing or blocked class; it doesn't install libraries. Optional missing imports produce a diagnostic and let the rest of the snippet run. Parse and runtime failures report the script path and snippet line, returning nil so another call can recover. Existing `.hx` and `.hxc` scripts still use Polymod; no extra interpreter is required.

Use `setVar`, `getVar` and `removeVar` to share values with Lua. `createCallback` exposes an HScript function to its owning Lua script:

```lua
function onCreatePost()
    runHaxeCode([[
        setVar('extraPoints', 25);
        createCallback('addExtraPoints', function(points) {
            return points + getVar('extraPoints', 0);
        });
    ]])
    debugPrint(addExtraPoints(100))
end
```

If you add an object directly with `game.add()`, remove it yourself when reloading. Objects made through the Lua helpers are cleaned up automatically.

### Custom pause overlay

```lua
function onUpdate()
    if keyboardJustPressed('F7') then
        openCustomSubstate('info', true)
    end
end

function onCustomSubstateCreate(name)
    if name == 'info' then
        makeLuaText('infoText', 'Press Escape to return', 600, 80, 80)
        setObjectCamera('infoText', 'other')
        addToCustomSubstate('infoText')
    end
end

function onCustomSubstateUpdate(name, elapsed)
    if name == 'info' and keyboardJustPressed('ESCAPE') then
        closeCustomSubstate()
    end
end
```

Objects you move into a custom substate are destroyed when it closes. Don't move the game's stage or characters into it.

Closing isn't immediate. Use `onCustomSubstateDestroy` to run code when it closes, rather than checking for deleted objects straight after `closeCustomSubstate()`.
