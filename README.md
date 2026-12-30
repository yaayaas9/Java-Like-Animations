# Java-Like Animations

A Bedrock resource pack that makes held items look and swing like Minecraft: Java Edition, for Bedrock players on [Geyser](https://geysermc.org) servers.

**This is NOT a fork of Blurry's Crossplay Animations.** It's a separate pack and has none of Blurry's files in it. See [Credits](#credits).

## What it changes

- How swords, axes and the mace are held
- The swing, and the way the item drops and rises back with each weapon's attack cooldown
- The shield, held and blocking, in both hands
- The empty hand
- How the spyglass is held
- Geyser's attack cooldown bar, which is closer to Java's timing (new in 0.2.0)

Bows, crossbows and tridents aren't changed. Bedrock has its own poses for those.

The swing and cooldown follow the numbers in Java's own code. The spyglass is the one thing that still looks different: it's tilted, and Java holds it upright.

## Install

1. Download the `.mcpack` from [Releases](../../releases).
2. Put it into Geyser's `packs` folder. On Fabric that is `config/Geyser-Fabric/packs`.
3. Restart the server.

Updating from 0.1.0: replace the old file. The cooldown bar used to be a separate pack, Cooldown Bar Timing. If you have that one, take it out of the `packs` folder.

The bar needs Geyser's own integrated pack to be on, which it is unless you turned it off.

Don't use it together with Blurry's Crossplay Animations or another pack that changes the player or held items. They change the same things.

Tested on a Minecraft 26.4.1 server with Bedrock 26.71 on Windows.

To make the `.mcpack` yourself, zip what is inside the `pack` folder.

## Credits

- **Blurry**, for Crossplay Animations, the pack that gave me the idea. I used an edited copy of it on my own server before making this one. A few swing formulas I had written for that copy are used here too. Blurry didn't make this pack and isn't responsible for it.
- **Mojang**, for Minecraft and the game files that some of this pack is based on. [NOTICE](NOTICE) lists them.
- **GeyserMC**, for Geyser and for [GeyserIntegratedPack](https://github.com/GeyserMC/GeyserIntegratedPack), which the cooldown bar is based on.
- Made with Claude Code.

## License

[GPL 3.0](LICENSE) for my own work. It doesn't cover Mojang's files, see [NOTICE](NOTICE). GeyserIntegratedPack is under the MIT license, whose notice is kept in [LICENSE-GEYSER](LICENSE-GEYSER).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
