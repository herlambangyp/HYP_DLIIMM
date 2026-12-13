# DLIIMM — Project Memory

## Project identity
- Project: DLIIMM (Dying Light I In-game Mod Menu).
- Repository: https://github.com/herlambangyp/HYP_DLIIMM
- Main branch: `main`.
- Game target: Dying Light 1 (2015), initially targeting an in-game runtime zombie/NPC spawner.
- This is a separate project from DIMOD (Dead Island Definitive Edition), although reusable development components and experience may be evaluated.

## User workflow requirements
- The user does not perform manual reverse engineering, assembly, disassembly, Ghidra interpretation, or memory-structure analysis.
- ChatGPT is responsible for binary analysis and reverse engineering.
- If Ghidra inspection is required, provide complete ready-to-run Java scripts.
- When a script fails, provide a complete corrected version.
- Prefer concrete implementation and the next actionable step over conceptual plans.
- Clearly distinguish confirmed facts from hypotheses; do not invent progress percentages.
- Record important project progress in this file.

## Starting state (2026-12-13)
- Repository README identifies the project as DLIIMM.
- This memory file was empty (0 bytes) before this initial entry.
- No DLIIMM source implementation or completed reverse-engineering findings have yet been established in this repository.
- The prior DIMOD work provides potentially reusable experience/components: Visual Studio 2026 Community/MSVC, Ghidra, Dear ImGui, MinHook, DirectX 11 Present hook, and ASI-loader workflow. Compatibility with Dying Light must be verified rather than assumed.
- Official Dying Light Developer Tools are a useful reference for custom-map AI spawning. Their AI Spawner functionality is not yet evidence that the same interface can spawn entities in the normal campaign at runtime.
- A community Dying Light source/script reference was identified for investigation, but its coverage, provenance, and relevance to the installed game version must be verified before relying on it.

## Initial technical direction
- First milestone: establish the exact Dying Light installation/build and inspect available official/community modding resources and game files.
- Do not begin by building a complete menu, custom loader, or speculative spawn implementation.
- First technical proof should be a minimal, controlled runtime experiment that creates one known NPC/zombie using the game's own entity-spawn mechanism, if a safe and compatible callable path can be established.
- Only after the spawn path is understood should the project add a menu, NPC selection, spawn position controls, and broader entity support.

## Next action
- Confirm whether Dying Light 1 is installed and identify its distribution/build (for example Steam and game version). Then inventory the relevant game files and select the correct analysis path.

## Confirmed installation details (2026-12-13)
- User confirms the target game is the Steam version: **Dying Light: Definitive 10th Anniversary Edition**.
- Steam package is a bundle of the Dying Light base app and DLC, not a separate standalone game executable. SteamDB identifies the package's Windows content depot as app 239140's Windows 64-bit content; the normal Windows launch executable is `DyingLightGame.exe`. This should still be verified against the user's installed files.
- Steam lists the Developer Tools as a separate Windows tool (App ID 350570). PCGamingWiki notes modding tools/custom maps are available on Steam.
- Do not assume DLL offsets or mod compatibility from other editions/builds; record the actual installed executable and DLL versions/hashes before reverse engineering.
- Sources checked: Steam store package listing, SteamDB package/depot and launch configuration, PCGamingWiki Dying Light page, SteamDB Developer Tools listing.


## Game files uploaded for analysis (2026-12-13)
- User successfully pushed the initial game reference files to `reference/` on branch `main`.
- Confirmed repository entries:
  - `reference/DyingLightGame.exe` — 1,255,560 bytes.
  - `reference/engine_x64_rwdi.dll` — 11,396,160 bytes.
  - `reference/gamedll_x64_rwdi.dll` — 31,792,192 bytes.
  - `reference/DyingLight_structure.txt` — 39,113 bytes.
  - Existing `reference/memory.md`.
- The uploaded structure listing shows the main game root contains `DyingLightGame.exe`, `engine_x64_rwdi.dll`, `gamedll_x64_rwdi.dll`, `filesystem_x64_rwdi.dll`, and `rd3d11_x64_rwdi.dll`, among other runtime DLLs.
- It also shows a separate `DevTools` directory containing `DyingLightPlayer.exe`, engine/game DLLs, and unpacked `DW\Data` script/resource files; the game content is organized under `DW` and multiple `DW_DLC*` directories with `.pak` archives and extracted resource listings.
- Important limitation: `DyingLight_structure.txt` is a directory listing, not the promised metadata/hash report. No file version, product version, SHA-256, PE timestamp, or image architecture has yet been confirmed from this text.
- Next analysis step: inspect the uploaded executable and DLL binaries directly (starting with PE metadata and exports/imports), then identify candidate spawn-related symbols/strings in `gamedll_x64_rwdi.dll`. Do not treat directory names or script filenames as proof of a runtime spawn API.


## Initial static binary inspection (2026-12-13)
- Retrieved and parsed the uploaded PE binaries from GitHub (without modifying them).
- Confirmed all three inspected files are PE32+ x64 (machine 0x8664):
  - `gamedll_x64_rwdi.dll`: 32,322,064 bytes; image base 0x180000000; 7 sections; PE timestamp 2026-07-05 17:01:11 UTC.
  - `engine_x64_rwdi.dll`: 11,586,096 bytes; image base 0x180000000; PE timestamp 2026-07-05 16:55:25 UTC.
  - `DyingLightGame.exe`: 1,276,486 bytes; image base 0x140000000; PE timestamp 2026-07-05 17:02:47 UTC.
- `gamedll_x64_rwdi.dll` imports substantial C++ API surface from `engine_x64_rwdi.dll`; it imports (among others) `IGSObject::CreateObject`, `IGSObject::CreateObjectWithID`, `IGSObject::ReplCreateObject`, `IGSObject::ReplCreateObjectGrouped`, `IGSObject::FindObjectByID`, and `IGSObject::FindObjectByNetPointer`.
- Confirmed engine export addresses (preferred image base 0x180000000):
  - `IGSObject::CreateObject(CRTTI const&, bool, string const*)`: RVA 0x253A30; VA 0x180253A30.
  - `IGSObject::CreateObjectWithID(CRTTI const&, int, bool, string const*)`: RVA 0x253AF0; VA 0x180253AF0.
  - `IGSObject::ReplCreateObject(CRTTI const&, unsigned int, unsigned int, bool, string const*)`: RVA 0x253B50; VA 0x180253B50.
  - `IGSObject::FindObjectByID(int)`: RVA 0x251DF0; VA 0x180251DF0.
  - `IGSObject::GetLevel()`: RVA 0x2521D0; VA 0x1802521D0.
  - `IGSObject::GetNativeClass()`: RVA 0x24DE80; VA 0x18024DE80.
- Strong spawn-related evidence in `gamedll_x64_rwdi.dll`:
  - Script/action RTTI names: `ActionPlayerSpawnAI`, `ActionPlayerSpawn`, `ScriptLogicSpawnAI`.
  - Encounter types: `Encounter::SpawnManager`, `Encounter::ConstSpawnManager`, `Encounter::SpawnPoint`.
  - AI spawn system RTTI names: `AISpawnSystem::Manager`, `DynamicSpawner`, `SimpleAI`, `VirtualAI`, `SpawnerBase`, `AIBaseSpawnBox`, `AISpawnBox`, `AISpawnPoint`, `AISpawnBoxWaves`, and multiple specialized spawn box types.
  - Relevant field/debug strings include `m_SpawnedEnemies`, `m_SpawnedNPCs`, `m_SpawnPoints`, `m_NpcSpawnPoint`, `SPAWN_PENDING`, `PREPARED_SPAWN`, `SPAWN_CHILD`, `FORCE_SPAWN`, and `FORCE_SPAWN_VIS_TEST`.
  - Source-path strings embedded in the DLL include `...\\games\\deadisland\\game\\...`; this indicates shared/legacy Dead Island lineage in source naming, but is not proof the two games have identical layouts, APIs, offsets, or binary compatibility.
- Confirmed fact: the engine exposes general runtime object creation APIs, and the game DLL imports them. This is a concrete lead for investigating NPC creation.
- Not yet confirmed: whether calling `IGSObject::CreateObject` directly with a particular AI RTTI class creates a functional zombie/NPC; the correct class/preset, initialization sequence, transform/level registration, spawn manager requirements, and multiplayer safety remain unknown.
- No Ghidra function-body analysis or cross-reference tracing has yet been completed. Do not use the above engine VAs as hardcoded addresses across builds; they are only valid for the exact uploaded engine binary.
- Next step: import `gamedll_x64_rwdi.dll` and `engine_x64_rwdi.dll` into Ghidra and trace references/callers around the spawn-related RTTI/script symbols and `IGSObject::CreateObject`. Generate a report before designing any C++ hook/call.


## Repository housekeeping (2026-12-13)
- Renamed the misspelled reference-data directory from `refrence/` to `reference/` without changing the binary or structure-listing file contents.
- Updated all directory-path references in this memory file to use `reference/`.
