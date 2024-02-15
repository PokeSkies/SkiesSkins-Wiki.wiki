This guide will explain the process of using Cobblemon's systems to create custom textured or formed Pokemon. At the center of creating skins is the Cobblemon Aspect system, which dictates which textures, models, and animations are displayed for a given Pokemon. Understanding this system is important to properly setting up your skin system for the future! There are several guides out there explaining parts of this system, but some of them don't cover details that pertain exactly to this use case. Either way, I would recommend reading the "[Custom Pokemon](https://cobblemon.com/en/guides)" guide from the Cobblemon Team either before or after this guide.

# Fundamentals
The following sections are important precursor information in order to be proficient in creating skins!

### What's a "skin"?
Skin (aka custom texture, etc.) is the general term I use to refer to a Pokemon with a unique/changed texture. However, how the skins are configured also means that the Pokemon can have a changed model, animation, or even stats for custom forms. Those things are all dictated by the same system so a skin can be any combination of them. It's entirely up to you how you want your skin to look and act, all that matters is the "aspects" that make it so.

### What's an aspect?
An aspect is a hard thing to explain, but it's essentially an identifier/flag that a Pokemon can have, which will allow it to dynamically change its look or stats. The way I understood it was by looking at how Cobblemon itself uses aspects. The most prominent aspect is the "shiny" aspect, which every Pokemon inherits. This aspect is a flag-type (boolean) aspect to define whether or not the shiny texture should be used. Then there are also the regional aspects, like "galarian", "alolan", etc. which switch the texture (and often models/animations) over to the regional ones as well as switching changing the stats.

There are several types of aspects (aka features, which are different, but close enough) that can be used for a variety of situations. The most useful being:
- Flag - A boolean true or false value
- Choice - A list of possible string values
- String - A string value

This probably doesn't make sense still, and honestly, it doesn't make 100% sense to me yet either, but the rest of this guide will show you enough to make use of aspects.

### Resource Packs and Data Packs
If you don't already know the difference, it is fundamental to understand the difference between Resource and Data packs. Resource Packs are for the client and provide necessary files to the client to display your custom assets. These work with the `assets` folder. Data Packs are for the server and provide the server with additional information on what you want the game or mods to change or do. These work with the `data` folder. Typically from a Cobblemon player perspective, resource packs and data packs are kept separate, but they can be combined into one pack. Now for when and why, the Cobblemon guide gives a good summary of this:
* Data packs as a stand-alone are useful for servers, as servers have no need for assets
* Resource packs are useful for players playing on servers (which have a data pack with the data)
* A single "pack" with the data and resource pack files together are useful for players who are playing in singleplayer, and need both the data and the assets

If you've never created either of these packs before, fundamental to the both resource and data packs is the `pack.mcmeta` file, which tell Minecraft to load this pack as well as provides additional details. 
**// TODO: Add more pack creation information**

# Creating Your Skin
So how do I start creating my skin? Well assuming your skin only modifies the texture, not a model, you're going to need: an idea, textures, aspect/feature assignment files, and a resolver file. For skins that go a step further and modify models, animations, posers, or stats, read the next section on [Advanced Skins]().

### The idea


### The textures
