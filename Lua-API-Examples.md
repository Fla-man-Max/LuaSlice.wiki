Copy these into a `.lua` or `.luag` file. Asset keys omit the file extension unless the example says otherwise.

## Script Examples

### Small Lua Song Script

To run a script only during Tutorial, place it at `mods/<mod name>/data/songs/tutorial/script.lua` in an enabled mod. Use the song's chart ID for the folder name.

```lua
function onCreate()
    debug.info('Loaded ' .. songName)
    window.setTitle('LuaSlice - ' .. songName)
end

function onBeatHit(beat)
    if beat % 4 == 0 then camera.setZoom('game', 1.03) end
end
```

### Lua Sprite

```lua
function onCreate()
    sprite.create('backdrop', 'my-mod/images/backdrop', -100, -50)
    sprite.set('backdrop', { alpha = 0.8, scale = 1.2 })
    sprite.setLayer('backdrop', 'background')
end
```

### Lua Timer And Tween

```lua
function onSongStart()
    timer.after(1, function()
        tween.to('camHUD', { alpha = 0.5 }, 0.4, {
            tag = 'hudFade',
            ease = 'quadOut'
        })
    end)
end
```

### Lua Save Value

```lua
function onCreate()
    local visits = save.get('visits', 0)
    save.set('visits', visits + 1)
    save.flush()
end
```

### Lua Note Kind

```lua
function onNoteHit(event)
    if event.note == nil then return end
    if event.note.kind == 'Heal Note' then addHealth(0.08) end
end

function onNoteMiss(event)
    if event.note == nil then return end
    if event.note.kind == 'Heal Note' then addHealth(-0.12) end
end
```

### SScript State Script

```haxe
function onCreate():Void
{
  trace('LuaSlice state script loaded');
}

function onBeatHit(beat:Int):Void
{
  if (beat % 4 == 0 && playState != null) playState.camGame.zoom = 1.03;
}
```

### NxScript State Script

```nx
func onCreate() {
    trace("NxScript state loaded")
}

func onBeatHit(beat) {
    if (beat % 4 == 0 && playState) playState.camGame.zoom = 1.03
}
```

## Advanced Script Examples

### Lua Custom Options Page

```lua
function onCreate()
    options.page('visualOptions', {
        name = 'Visual Options',
        position = 2,
        items = {
            { type = 'checkbox', key = 'particles', name = 'Particles', default = true },
            { type = 'number', key = 'particleCount', name = 'Particle Count', min = 0, max = 100, step = 5, default = 40 },
            { type = 'enum', key = 'color', name = 'Color', values = { 'Pink', 'Blue', 'Green' }, default = 'Pink' }
        }
    })
end
```

### Lua Menu

```lua
function onCreate()
    makeLuaMenuSimple('creditsMenu', { 'About', 'Back' }, 80, 120, 44)
end

function onLuaMenuAccept(menuId, index, label)
    if menuId ~= 'creditsMenu' then return end
    if label == 'About' then debug.info('This menu was created from Lua.') end
    if label == 'Back' then removeLuaMenu('creditsMenu') end
end
```

### Lua Animated Stage Object

```lua
function onCreate()
    loadSparrow('dancer', 'my-mod/images/dancer', 500, 250)
    addAnimByPrefix('dancer', 'idle', 'Dancer Idle', 24, true)
    addAnimByPrefix('dancer', 'hey', 'Dancer Hey', 24, false)
    setObjectZIndex('dancer', LuaSlice.layers.characters)
    playAnim('dancer', 'idle', true)
end

function onBeatHit(beat)
    if beat % 8 == 0 then playAnim('dancer', 'hey', true) end
end
```

### Lua Camera Shader With Cleanup

```lua
function onCreate()
    if not shader.make('gray', 'my-mod/shaders/grayscale.frag') then return end
    setShaderFloat('gray', 'amount', 0)
    setLuaCameraShader('gray', 'game')
end

function onSongStart()
    shader.tween('gray', 'amount', 0, 1, 1, 'quadInOut', 'grayAmount')
end

function onDestroy()
    removeLuaCameraShader('game')
    destroyShader('gray')
end
```

### Lua Group Of Objects

```lua
function onCreate()
    group.create('lights')
    for i = 1, 4 do
        local tag = 'light' .. i
        sprite.create(tag, 'my-mod/images/light', 160 * i, 100)
        group.add('lights', tag)
    end
    group.setAlpha('lights', 0.6)
end

function onSongStart()
    group.tween('lights', { alpha = 1 }, 0.5, { ease = 'quadOut', tag = 'lightsIn' })
end
```

## Additional Lua Examples

These examples can be copied into a `.lua` or `.luag` file. Asset keys omit the file extension unless the example says otherwise.

### Basic Song Script

```lua
function onCreate()
    debug.info('Loaded ' .. songName .. ' on ' .. difficultyName)
    window.setTitle('LuaSlice - ' .. songName)
end

function onBeatHit(beat)
    if beat % 4 == 0 then
        camera.setZoom('game', 1.03)
    end
end
```

### Create And Configure A Sprite

```lua
function onCreate()
    sprite.create('myBackdrop', {
        image = 'my-mod/images/backdrop',
        x = -100,
        y = -50,
        alpha = 0.8,
        scale = 1.2,
        camera = 'game',
        layer = 'background'
    })

    setObjectScrollFactor('myBackdrop', 0.4, 0.4)
end
```

### Animated Sparrow Sprite

```lua
function onCreate()
    loadSparrow('dancer', 'my-mod/images/dancer', 500, 250)
    addAnimByPrefix('dancer', 'idle', 'Dancer Idle', 24, true)
    addAnimByPrefix('dancer', 'hey', 'Dancer Hey', 24, false)
    setObjectZIndex('dancer', LuaSlice.layers.characters)
    playAnim('dancer', 'idle', true)
end

function onBeatHit(beat)
    if beat % 8 == 0 then playAnim('dancer', 'hey', true) end
end
```

### Groups

```lua
function onCreate()
    group.create('lights')
    for i = 1, 4 do
        local tag = 'light' .. i
        sprite.create(tag, 'my-mod/images/light', 160 * i, 100)
        group.add('lights', tag)
    end
    group.each('lights', function(tag)
        sprite.setCamera(tag, 'hud')
    end)
    group.setAlpha('lights', 0.6)
end

function onSongStart()
    group.tween('lights', { alpha = 1 }, 0.5, {
        ease = 'quadOut',
        tag = 'lightsIn'
    })
end
```

### Tweens With Completion Callbacks

```lua
function onCreate()
    sprite.create('logo', 'my-mod/images/logo', 100, 100)
    tween.to('logo', { x = 900, angle = 360 }, 2, {
        tag = 'logoMove',
        ease = 'cubeInOut',
        onComplete = function(tag)
            debug.info(tag .. ' finished')
            tween.to('logo', { alpha = 0 }, 0.4, { tag = 'logoFade' })
        end
    })
end
```

### Timers

```lua
function onSongStart()
    timer.after(1, function()
        camera.flash('hud', '#FFFFFF', 0.25)
    end)

    local flashes = 0
    timer.every(0.5, function(loopsLeft)
        flashes = flashes + 1
        debug.print('Timer tick ' .. flashes)
    end)
end
```

### Beat And Step Scheduling

```lua
function onCreate()
    song.atBeat(16, function()
        camera.shake('game', 0.01, 0.3)
    end)

    song.atStep(128, function()
        setHealth(1.5)
    end)

    song.betweenBeats(32, 48, function(beat)
        if beat % 2 == 0 then addScore(100) end
    end)
end
```

### Named Events

```lua
function onCreate()
    event.on('songStart', function()
        debug.info('The song started')
    end)

    event.once('beat', 64, function(beat)
        camera.flash('game', '#FF66CC', 0.5)
    end)

    event.on('update', function(elapsed)
        -- Keep update callbacks short because they run every frame.
    end)
end
```

### Save Data

```lua
local wins = 0

function onCreate()
    wins = save.get('exampleWins', 0)
end

function onSongEnd()
    wins = wins + 1
    save.set('exampleWins', wins)
    save.flush()
end
```

### Custom Options Page

```lua
function onCreate()
    options.page('exampleOptions', {
        name = 'Example Mod',
        position = 2,
        items = {
            {
                type = 'checkbox',
                key = 'showParticles',
                name = 'Particles',
                description = 'Show the example particles.',
                default = true
            },
            {
                type = 'number',
                key = 'particleAmount',
                name = 'Particle Amount',
                min = 0,
                max = 100,
                step = 5,
                default = 50
            },
            {
                type = 'enum',
                key = 'particleColor',
                name = 'Particle Color',
                values = { 'Pink', 'Blue', 'Green' },
                default = 'Pink'
            }
        }
    })
end
```

### Character And Stage Control

```lua
function onBeatHit(beat)
    if beat == 32 and character.exists('dad') then
        character.playAnim('dad', 'hey', true)
    end

    if beat == 64 and stage.exists('spookyMansion') then
        stage.change('spookyMansion')
    end
end
```

### Fragment Shader On A Camera

```lua
function onCreate()
    if shader.make('gray', 'assets/preload/shaders/grayscale.frag') then
        setShaderFloat('gray', 'amount', 0)
        setLuaCameraShader('gray', 'game')
    end
end

function onSongStart()
    shader.tween('gray', 'amount', 0, 1, 1, 'quadInOut', 'grayAmount')
end

function onDestroy()
    removeLuaCameraShader('game')
    destroyShader('gray')
end
```

### Shader On A Stage Object

```lua
function onCreate()
    if shader.init('rim-light', 'rim') then
        shader.apply('object:streetLamp', 'rim')
        setShaderColor('rim', 'color', '#77CCFF')
    end
end
```

### Sound Control

```lua
function onCreate()
    sound.play('rainLoop', 'my-mod/sounds/rain', 0.4, true)
end

function onPause()
    pauseSound('rainLoop')
end

function onResume()
    resumeSound('rainLoop')
end

function onDestroy()
    sound.stop('rainLoop')
end
```

### Safe Property Access

```lua
function onCreate()
    local hudAlpha = property.get('camHUD.alpha')
    debug.print('HUD alpha: ' .. tostring(hudAlpha))

    property.set('camHUD.alpha', 0.75)
    property.setMany('camGame', {
        zoom = 1.05,
        alpha = 1
    })
end
```

### Global `.luag` Helper

```lua
-- Put this in mods/scripts/luag/helpers.luag.
function pulseCamera(cameraName, amount, duration)
    cameraName = cameraName or 'game'
    amount = amount or 1.05
    duration = duration or 0.25
    camera.tween(cameraName, { zoom = amount }, duration, 'quadOut')
end
```

```lua
-- Any later Lua script can call the global helper.
function onBeatHit(beat)
    if beat % 4 == 0 then pulseCamera('game', 1.04, 0.2) end
end
```

### Version Guard And Error Handling

```lua
function onCreate()
    if not LuaSlice.versionAtLeast('0.1.0') then
        debug.error('This mod needs LuaSlice v0.1.0 or newer.')
        script.stop()
        return
    end

    local ok, message = pcall(function()
        sprite.create('safeSprite', 'my-mod/images/safe-sprite', 0, 0)
    end)
    if not ok then debug.error(message) end
end
```

### Solid Color Sprite Without A Flash

`makeSolidSprite` creates the graphic immediately. It does not run a camera flash.

```lua
function onCreate()
    makeSolidSprite('redPanel', 40, 40, 320, 120, '#D92B3A', 'hud', 100)
    setObjectAlpha('redPanel', 0.8)
end

function onDestroy()
    removeSprite('redPanel')
end
```

### Lua Note Type Behavior

Place the script in a loaded Lua script folder and filter the note payload by `kind`. This example makes a `Heal Note` restore health without adding any screen flash.

```lua
local healAmount = 0.08

function onNoteHit(event)
    if event.note == nil then return end
    if event.note.kind ~= 'Heal Note' then return end
    addHealth(healAmount)
end

function onNoteMiss(event)
    if event.note == nil then return end
    if event.note.kind ~= 'Heal Note' then return end
    addHealth(-0.12)
end
```

The note payload can contain `strumTime`, `direction`, `noteData`, and `kind`. Check for `nil` because ghost misses do not always contain a normal note.

### Read The Current Note Event

```lua
function onNoteIncoming(event)
    local current = getCurrentEvent()
    if current == nil or current.note == nil then return end

    debug.info('Incoming direction: ' .. tostring(current.note.direction))
    debug.info('Incoming kind: ' .. tostring(current.note.kind))
end
```

### Keyboard And Mouse Input

```lua
function onUpdate(elapsed)
    if keyJustPressed('F6') then
        setDebugDisplayVisible(not getDebugDisplayVisible())
    end

    if mouseJustPressed() then
        debug.print('Mouse: ' .. mouseX() .. ', ' .. mouseY())
    end
end
```

### Health, Score, Combo, And Accuracy

```lua
function onBeatHit(beat)
    if beat % 8 ~= 0 then return end

    local tallies = getTallies()
    debug.print('Health: ' .. tostring(getHealth()))
    debug.print('Score: ' .. tostring(getScore()))
    debug.print('Combo: ' .. tostring(getCombo()))
    debug.print('Accuracy: ' .. tostring(getAccuracy()))
    debug.print('Sicks: ' .. tostring(tallies.sick))
end
```

### Position And Animate A Strumline

```lua
function onCreate()
    setStrumlinePosition('player', 420, 80)
    setStrumlineAlpha('opponent', 0.9)
    setStrumlineVisible('player', true)
end

function onStepHit(step)
    if step % 16 == 0 then
        playStrumlineAnimation('player', 0, 'confirm')
    end
end
```

### Read Chart Notes And Events

```lua
function onSongLoaded()
    local notes = getChartNotes()
    local events = getChartEvents()
    debug.info('Chart notes: ' .. tostring(#notes))
    debug.info('Chart events: ' .. tostring(#events))
end
```

### Camera Controls

```lua
function onSongStart()
    cameraFlash('hud', '#FFFFFF', 0.25)
    cameraShake('game', 0.006, 0.2)
    tweenCameraZoom(1.08, 0.35, false, 'quadOut')
end

function onDestroy()
    cancelCameraTweens()
    resetCamera(true, true, true)
end
```

### JSON And Text Files

```lua
function onCreate()
    local data = {
        enabled = true,
        amount = 3,
        label = 'LuaSlice'
    }

    local encoded = jsonStringify(data, '  ')
    local ok = writeTextFile('mods/my-mod/lua-example.json', encoded)
    if not ok then return end

    local text = readTextFile('mods/my-mod/lua-example.json')
    local decoded = jsonParse(text)
    debug.print(decoded.label)
end
```

File paths are native filesystem paths. Keep writes inside your mod folder and check the returned value.

### Script Priority And Hook Control

```lua
function onCreate()
    script.setPriority(50)
end

function onUpdate(elapsed)
    if getHealth() <= 0.25 then
        script.disableHook('onUpdate')
        debug.warn('Low-health update hook stopped.')
    end
end
```

### Character And Stage Checks

```lua
function onCreate()
    if stage.exists('mainStage') then
        stage.change('mainStage')
    end

    if character.exists('player') then
        character.playAnim('player', 'idle', true)
    end
end
```

### Playback And Vocals

```lua
function onSongStart()
    setPlaybackRate(1.0)
    setScrollSpeed(1.15, 'both')
    setVocalsVolume(1.0, 1.0)
end

function onPause()
    pauseSound('ambience')
end

function onResume()
    resumeSound('ambience')
end
```

### Safe Shader Cleanup

```lua
function onCreate()
    if not shader.make('heat', 'my-mod/shaders/heat.frag') then return end
    setLuaCameraShader('heat', 'game')
end

function onDestroy()
    removeLuaCameraShader('game')
end
```

### Save A Mod Setting

```lua
function onCreate()
    local launches = save.get('launches', 0)
    save.set('launches', launches + 1)
    save.flush()
end
```

### Schedule Work Without Per-Frame Polling

```lua
function onCreate()
    timer.after(1.0, function()
        debug.info('One second passed.')
    end)

    timer.every(0.5, function()
        addHealth(0.01)
    end)
end
```
