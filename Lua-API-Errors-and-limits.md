Where errors go, and what the runtime does not support.

## Error Reports And Logger

- Lua errors are written to `logs/lua`.
- Error windows include the script path, hook or API, Lua line number when available, report path, suggestions, and a performance warning only when repeated errors could affect FPS or memory.
- `-DFEATURE_LOGGER` enables the live Lua logger and writes logger builds to `export/logger/<target>/bin`.
- `-DNO_LUA` disables Lua support. Lua is enabled by default on native C++ builds.

## Current Limits

- Native builds use LuaJIT 2.1 through hxluajit and hxluajit-wrapper. HTML5 does not use this native Lua runtime.
- Script folders, `.lua`/`.luag` extensions, callbacks and isolated/global behavior are unchanged. Use Lua 5.1-compatible source syntax: Lua 5.4 bytecode, variable attributes, floor-division syntax and native bitwise operators are not supported. `table.pack` and `table.unpack` are supplied for compatibility; use `bit` functions for bitwise operations.
