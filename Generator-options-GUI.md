The generator options GUI allows configuring how **new chunks** are generated in the downloaded world.

[[GeneratorOptionsGUI.png]]

# Seed

The world seed is used by Minecraft to generate new chunks.  See [the Minecraft Wiki page on the seed].  Note that this _only_ matters with new chunks - you can use the downloaded world for most things without the seed\*.

You can either manually type the seed in this box if you know it (or a server operator tells you), or if you have permission, you can use the [/seed] command to get the seed, in which case it will automatically be entered into this text box.

<sup>\*[Slime chunks], used for spawning slimes, depend on the seed to work, so slime farms will not work without the seed.</sup>

# World Generator and Generate Structures

To make use of the seed in the downloaded world, you'll need to change the world generator.  By default, World Downloader uses a custom superflat preset that only generates air, so that new chunks will not have irrelevant terrain from the wrong seed.  You can use the generator button to cycle between several generators:

<dl>
<dt>Leave empty</dt>
<dd>Empty chunks are generated using a custom superflat preset.</dd>
<dt>Default</dt>
<dd>The normal world generator is used, with biomes and such.</dd>
<dt>Superflat</dt>
<dd>The superflat world generator is used - an infinite flat area for building on.  You can configure the preset.</dd>
<dt>Large biomes</dt>
<dd>Like default, but with larger biomes</dd>
<dt>AMPLIFIED</dt>
<dd>Tall, chaotic world with large mountains.</dd>
<dt>Custom</dt>
<dd>The custom world type from Minecraft 1.8.  You can change a lot of generator properties here (the configuration GUI is accessible).</dd>
<dt>Legacy (1.1)</dt>
<dd>Minecraft 1.1's world generator.  To be honest, I'm not entirely sure what the difference is - perhaps it has something to do with 1.1's lower world height.</dd>
</dl>

You can also chose whether or not structures are generated.  This effects mineshafts, strongholds, and villages, among other things.

 [The minecraft wiki page on the seed]: http://minecraft.gamepedia.com/Seed_(Level_Generation)
 [Slime chunks]: http://minecraft.gamepedia.com/Slime#.22Slime_chunks.22
 [/seed]: http://minecraft.gamepedia.com/Commands#seed