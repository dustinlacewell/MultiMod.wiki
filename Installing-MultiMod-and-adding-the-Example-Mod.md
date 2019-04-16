# Installing MultiMod

1. Create a folder Called MultiMod in your BepInEx plugin folder "\Risk of Rain 2\BepInEx\plugins"

1. Open MultiMod.sln and build the the solution by clicking "Build" then "Build Solution" on the top bar 

2. Go to the output folder the default is "\MultiMod\MultiModPlugin\bin\Debug\netstandard2.0"

3. Copy ModTool.dll, ModTool.Interface.dll, ModTool.Shared.dll and MultiModPlugin.dll to the MultiMod folder

4. Make a folder called "mods" in the MultiMod folder

You have set up MutiMod!
# Installing the Example Mod

1. Open Unity (version 2018.3)

2. On the Projects screen click open and go to "\MultiMod\ModTool" and select the "Example Mod" folder

3. When unity opens look at the top bar and click "Tools" then "ModTool" then "Export Mod"

4. When the Mod Exporter opens change the Output Directory to where you want (you can set it to mods folder in MultiMod)

5. If you did not set it to mods folder then copy the output folder to the mods folder in MultiMod

If you have done everything correctly then when you start the game you should see a red rectangle that says "Hello from MultiMod :)"