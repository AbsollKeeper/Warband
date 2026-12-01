# Warband

A client-side BepInEx mod for Valheim: a persistent guild for you and your friends, with an ally HUD (health, stamina, eitr, effects, weapon), silhouettes of allies behind walls and allies on the Nav Compass bar.

Mod para Valheim (BepInEx, client-side): uma guilda persistente para você e seus amigos, com HUD dos aliados (vida, stamina, eitr, efeitos, arma), silhueta dos aliados atrás de paredes e aliados na barra do Nav Compass.

For players, see [package/README.md](package/README.md). That file is also the Thunderstore page.
Para jogadores, veja [package/README.md](package/README.md).

Download: [Thunderstore](https://thunderstore.io/c/valheim/p/DJAventuras/Warband/) · [Nexus Mods](https://www.nexusmods.com/valheim/mods/4900) (named **Shieldmates** there) · [GitHub Releases](https://github.com/AbsollKeeper/Warband/releases)

Sister mods / mods irmãos: [Auto Walk Around](https://github.com/AbsollKeeper/AutoWalkAround), [Gather Tweaks](https://github.com/AbsollKeeper/GatherTweaks), [Build Tweaks](https://github.com/AbsollKeeper/BuildTweaks), [DigForHoe](https://github.com/AbsollKeeper/DigForHoe), [Resource Scanner](https://github.com/AbsollKeeper/ResourceScanner), [Ore Weak Spots](https://github.com/AbsollKeeper/OreWeakSpots), [Tree Weak Spots](https://github.com/AbsollKeeper/TreeWeakSpots).

## Building

`sh build.sh` compiles `src/*.cs` against the game's assemblies and installs the dll into `BepInEx/plugins/Warband/` (`sh build.sh nocopy` only compiles). Then `powershell -File pack.ps1` builds `dist/Warband-<version>.zip` from `package/`.

## License

MIT
