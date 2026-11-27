Functions the game calls in your script, and the variables it sets for you.

## Globals

- `luaSupportVersion`
- `luaScriptCount`
- `luaGlobalScriptCount`
- `luaIsolatedScriptCount`
- `songName`
- `songId`
- `difficultyName`
- `variationName`
- `stageId`
- `curBeat`
- `curStep`
- `songPosition`
- `health`
- `score`
- `combo`
- `botPlay`
- `practice`

## Hooks

- Lifecycle: `onCreate`, `onReload`, `onUpdate`, `onDestroy`, `onAdded`
- Timing: `onStepHit`, `onBeatHit`, `onSectionHit`
- Song: `onSongLoaded`, `onCountdownStart`, `onCountdownStep`, `onCountdownEnd`, `onSongStart`, `onSongEnd`, `onSongRetry`
- Notes: `onNoteIncoming`, `onNoteHit`, `onNoteMiss`, `onNoteHoldDrop`, `onGhostMiss`, `onNoteGhostMiss`
- Events: `onEvent`, `onCreateEvent`, `onUpdateEvent`, `onDestroyEvent`, `onSongEvent`
- State: `onStateCreate`, `onStateChangeBegin`, `onStateChangeEnd`, `onSubStateOpenBegin`, `onSubStateOpenEnd`, `onSubStateCloseBegin`, `onSubStateCloseEnd`
- Gameplay: `onPause`, `onResume`, `onGameOver`
- Input: `onKeyDown`, `onKeyUp`, `onFocusGained`, `onFocusLost`
- Dialogue: `onDialogueStart`, `onDialogueLine`, `onDialogueCompleteLine`, `onDialogueSkip`, `onDialogueEnd`
- Completion: `onTweenCompleted`, `onTimerCompleted`
- Menus: `onLuaMenuChange`, `onLuaMenuAccept`, `onLuaMenuCancel`, `onLuaMainMenuAccept`, `onPauseMenuCreate`, `onLuaPauseMenuAccept`, `onLuaOptionChanged`
- Screens: `onFreeplayCreate`, `onFreeplayUpdate`, `onFreeplayClose`, `onStoryCreate`, `onStoryUpdate`, `onStoryClose`, `onResultsCreate`, `onResultsUpdate`, `onResultsClose`
