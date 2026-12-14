# Minecraft Bedrock Add-on: Insane Craft

Insane Craft is a chaos-themed Minecraft Bedrock Edition add-on (behavior pack) that introduces a brand new hostile mob, the Chaos Creeper, to your worlds. This Minecraft Bedrock add-on/mod defines a custom entity with its own spawn rules, combat behavior, and loot table: the Chaos Creeper is a fast, aggressive night-spawning monster that hunts players on the surface of overworld biomes and drops useful resources when defeated. It is fully compatible with standard Bedrock behavior pack mechanics, works without experimental toggles, and can also be summoned manually with the `/summon` command.

## Install

1. Download the add-on files (the `InsaneCraft_BP` behavior pack folder or a packed `.mcaddon`/`.mcpack` file).
2. On a device running Minecraft Bedrock Edition, open the `.mcaddon` or `.mcpack` file. Minecraft will import the behavior pack automatically.
3. If you have the raw folder instead, copy `InsaneCraft_BP` into your `development_behavior_packs` folder.
4. Create or edit a world, open the Add-Ons / Behavior Packs section, and activate "Insane Craft" under "Active" behavior packs.
5. Restart the world to load the pack.

## Use

1. Play the world normally. The Chaos Creeper spawns naturally at night (light level 7 or lower, adjusted for weather) on the surface in overworld biomes, on Easy difficulty or higher, in groups of 1 to 2.
2. Fight it or avoid it: it has 30 HP, moves quickly (1.2x attack speed multiplier), has slight knockback resistance, and targets players within 16 blocks.
3. Collect the loot: defeating a Chaos Creeper drops 1-3 gunpowder and/or 1-5 redstone.
4. To summon one manually at any time, enable cheats on the world and run:
   `/summon insanecraft:chaos_creeper`
5. You can name the mob with a name tag, as it is nameable like vanilla mobs.

## Notes

- The entity currently uses default vanilla visuals because no custom texture or geometry model is included. If you want custom art, add a matching resource pack with a texture and geometry for `insanecraft:chaos_creeper`.
- No experimental game modes are required; the pack targets a minimum engine version of 1.26.40.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/9744e538-4f4a-41de-b70b-6c9cccc0b1ff?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=9744e538-4f4a-41de-b70b-6c9cccc0b1ff
