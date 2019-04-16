What would be nice:

- We can compile all of the ModTool DLLs without starting Unity
- We can compile our Bepin plugin DLL against ModTool + R2API / BepInEx / Unity without starting Unity

To make a mod:

- Drop the precompiled ModTool DLLs into Unity project
- Run editor tool to export mod

Running a mod:

- Drop MultiMod.dll into $ROR2/BepInEx/plugins/MultiMod/
- Drop exported mod into $ROR2/BepInEx/plugins/MultiMod/mods/