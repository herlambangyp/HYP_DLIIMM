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
