## About

A datapack about rediscovering the most powerful block in Minecraft. Learn to manipulate sound waves and convert them into any item you want!

## Items

### Synthesizer

The most powerful block in Minecraft. Crafted from the combination of sound energy, ancient alloys, spacetime flora, and the power of Nether Stars. Begin by placing down the Synthesizer in a (roughly permanent) location. The Synthesizer is extremely fragile, so it cannot be picked up again once it is placed. Next, use a Tuner to set the item to synthesize.

The Synthesizer will spawn one item every second. The items can spawn one block above or below the Synthesizer. To force the items to spawn in a single spot, simply place a block where you do not want items to spawn. To control the Synthesizer with Redstone, I recommend blocking one of the spots with a permanent block, and then use a Sticky Piston to control if a block is blocking the remaining spawning spot. The Synthesizer is configured to work if a player is within a 512 block radius, which should guarantee the Synthesizer is active when loaded as the highest render distance possible in Vanilla currently is 32 chunks.

> [!NOTE]
> The reason the Synthesizer cannot be harvested is due to limitations in Minecraft. The Synthesizer is actually just a normal Spawner with custom data to spawn an item every second. I would like to allow Synthesizers to be harvested with any Pickaxe without affecting other Spawners. However, this would require reading the custom data of the block when broken. While I thought this would be possible with the [`minecraft:location_check` predicate](https://minecraft.wiki/w/Predicate#JSON_format), it turns out that this is checked _after_ the block is broken. For now, I decided to simply not have the Synthesizer drop anything when broken. In the future, if there are ways I can selectively set the loot table, I will update the datapack to allow picking up a placed Synthesizer.

> [!TIP]
> The Synthesizer will copy all the NBT of the generated item. This allows synthesizing entire Shulker Boxes full of items, or Bundles with their contents. Because both Synthesizers and Tuners are expensive, I recommend getting all the materials to make more of each, then putting all those in a Shulker Box and synthesizing that early on.

### Tuner

An enhanced Glow Item Frame, powered by amplifying the vibrations of Echo Shards through Amethyst Shards. The Tuner can be used to set the synthesis item in a Synthesizer. First, place a Tuner on any side of a Synthesizer. Then, simply place the item to synthesize in the Tuner! The Tuner and original item will be dropped, and the Tuner will revert to a regular Glow Item Frame as its power has been spent. A Synthesizer can be tuned repeatedly to change the item it generates. The Tuner is very fragile, breaking it even if unused will cause it to revert to a regular Glow Item Frame.

> [!NOTE]
> The reason the Tuner reverts to a regular Glow Item Frame when broken is actually due to a limitation in Minecraft. Some entities (Glow Item Frame, Item Frame, etc.) have a bug where they lose custom data set on them when broken. I would prefer to have the Tuner keep the custom data when broken, so if a fix is made I will update this Wiki.
>
> Additionally, the reason the Tuner is broken automatically when setting an item is due to limitations in the current [Advancement Function reward](https://minecraft.wiki/w/Advancement_definition#File_format) capabilities. When an item is placed in a Tuner, a custom Advancement is triggered to try and set the item in an associated Synthesizer. To find the item frame, the function needs to just look for the closest Tuner. If I could pass the coordinates from the Advancement, I would not need to break the Tuner. But because I need to look for the closest non-empty Tuner, it helps to ensure that generally only one should exist in a small area around the player at a time.

## Commands

Some Functions are included to emulate the [`give` command](https://minecraft.wiki/w/Commands/give).

To get a Tuner:

```mcfunction
/function synthesizer:give_tuner
```

To get a Synthesizer:

```mcfunction
/function synthesizer:give_synthesizer
```
