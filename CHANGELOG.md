# Changelog

## Unreleased

- Designer 10.5 works: it ships its own `System.Runtime.Serialization.Formatters` 10.0, which .NET 10 only has as an 8.1 stub. The helper now declares Designer's copy the way Designer's own `deps.json` does.
- Files saved by a Designer version that isn't installed open in the closest newer install, not the newest. Files older than 9.0 now open in Designer 9.0 instead of failing in 10.x.
- Designer 9.0 is supported for reading (`read_design`, `check_design`); `build_design` refuses it with a clear message, and `check_setup` reports it as read only.
- Designer 9.0 opens designs with speaker blocks: the helper now gets Designer's Lua speaker library (`LPD`).
- Designs whose path is 240+ characters are read from a temporary copy, since Designer 9.x can't open them.
- QRC replies with non-UTF-8 bytes in a control string (e.g. a socket error from a French Windows emulator) are decoded with replacement instead of failing.
- Helper output with accented characters (French Windows) no longer crashes the reader thread.

## 0.1.1 (2026-12-04)

- New `guide` tool returns the spec format, a complete worked example (the boardroom spec, Lua inlined), the Lua cheat sheet and the design guide. These were only MCP resources before, which Claude Desktop doesn't let the model read, so Claude there never learned that a spec can include UCIs and Lua.
- New `check_setup` tool tests every installed Designer version end to end (helper, tiny build with a UCI, read back) and returns the exact error and failing step.
- Server instructions now say up front that one `build_design` call covers schematic, wiring, Lua and UCIs.

## 0.1.0 (2026-10-13)

First public release.

- Headless design building through Designer's own libraries: a JSON spec in, a `.qsys` file out, no Designer window. Handles components, properties, Core and inventory I/O (Flex, Mic/Line, USB audio and HID, Software Dante, AES67), wires, stored control values, Text Controllers with Lua, multi-page schematics and multi-page UCIs.
- `read_design` and `check_design` read any saved design back and check names, unconnected pins, stored values and signal paths over the real wiring.
- `emulate_design` runs a test copy in Designer's emulator. The `qrc_*` tools then test it live.
- `calibrate_values` measures stored values on the engine, fixes their stored positions and caches the measurements per Designer version.
- Works with Designer 9.x (.NET Framework, helper compiled on first use) and 10.x (.NET 8, prebuilt helper). Tested with 9.13.1 and 10.3.0.
- The Designer app is driven through UI Automation patterns only. No mouse or keyboard input is injected.
- Removed: the earlier GUI-editing tools (canvas wiring, property panes, UCI editing through the GUI).
