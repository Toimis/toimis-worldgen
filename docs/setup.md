# Setup and troubleshooting

## Optional Downloads

The following recommended mods are available separately. Unless noted, these must be on the server.

- [cupboard-fabric-1.21.1-4.2.jar](https://www.curseforge.com/minecraft/mc-mods/cupboard/files/8888955)
- [client only] [gpumemleakfix-fabric-1.21-1.8.jar](https://www.curseforge.com/minecraft/mc-mods/fix-gpu-memory-leak/files/5513550)
- [lootintegrations-fabric-1.21-4.7.jar](https://www.curseforge.com/minecraft/mc-mods/loot-integrations/files/6641045)
- [lootintegrations_ctov-1.6.jar](https://www.curseforge.com/minecraft/mc-mods/loot-integrations-choicetheorems-overhauled/files/8922088)
- [lootintegrations_vanilla-1.8.jar](https://www.curseforge.com/minecraft/mc-mods/vanilla-loot-addon-for-loot-integrations/files/8913166)
- [lootintegrations_yungs-1.6.jar](https://www.curseforge.com/minecraft/mc-mods/yung-structures-addon-for-loot-integrations/files/8323152)
- [lootintegrations_tlc-1.2.jar](https://www.curseforge.com/minecraft/mc-mods/loot-integrations-the-lost-castle/files/8922840)
- [lootintegrations_dnt-2.7.jar](https://www.curseforge.com/minecraft/mc-mods/loot-integrations-dungeons-and-taverns/files/8914350)

---

## Server Hosting

The server `.mrpack` must install mods before set-up. Use the included `config` and `world` folders and the `server.properties`.

Simple server hosting can be achieved with:

- [e4mc \[5.5.4\]](https://modrinth.com/mod/e4mc/version/5.5.4-fabric) (version 6.0.0 - 6.2.3 is incompatible)
- [Essential](https://modrinth.com/project/k2ZPuTBm) (untested)

---

## World Creation

To ensure proper world generation, follow these steps:

- go to `World` at the top
- go to `Customize`
- go to `Overworld` at the top
- use generator template `Default`
- click `Done` at the bottom right

Leave other settings at their defaults. The screen should now show `World Type: Custom`.

### Other

- enable flight in server properties so you don't get kicked when using `Immersive Aircraft`
- change sleeping percentage for an easier time

---

## Customization

disable the clientside/optional mods and optional resourcepacks per preference/hardware limitations

### Optional client mods

```
BetterGrassify
CameraOverhaul
Continuity
Explosive Enhancement
Grassier Grass
Immersive Thunder
LambDynamicLights
Particle Rain
Particular Reforged
Simple RPC
Sound Physics Remastered
Sounds
Wakes
```

### Optional resource packs

make sure these are in the specified order if enabled

```
Friendly Jumping Spider
Fresh Illager Mod Compats
Fresh Animations: Player Extension
Fresh Animations: Extensions
FreshAnimations_v1.11.1_1.20+
Motschen's Better Leaves
Default Connected Textures
```

---

## Performance

this modpack probably uses a lot of disk storage due to `Distant Horizons`

to increase performance:

- increase RAM allocation (2+ GB client; 8+ GB server)
- disable optional mods
- disable shaders or use `UltraFast` shaders
- disable optional resourcepacks
