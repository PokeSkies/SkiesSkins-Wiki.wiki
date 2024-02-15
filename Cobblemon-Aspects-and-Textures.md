This guide will explain the process of using Cobblemon's systems to create custom textured or formed Pokemon. At the center of creating skins is the Cobblemon Aspect system, which dictates which textures, models, and animations are displayed for a given Pokemon. Understanding this system is important to properly setting up your skin system for the future!

### First off, what is a "skin"?
Skin (aka custom texture, etc.) is the general term I use to refer to a Pokemon with a unique/changed texture. However, how the skins are configured also means that the Pokemon can have a changed model, animation, or even stats for custom forms. Those things are all dictated by the same system so a skin can be any combination of them. It's entirely up to you how you want your skin to look and act, all that matters is the "aspects" that make it so.

### What's an aspect then?
An aspect is a hard thing to explain, but it's essentially an identifier/flag that a Pokemon can have, which will allow it to dynamically change its look or stats. The way I understood it was by looking at how Cobblemon itself uses aspects. The most prominent aspect is the "shiny" aspect, which every Pokemon inherits. This aspect is a flag-type (boolean) aspect to define whether or not the shiny texture should be used. Then there are also the regional aspects, like "galarian", "alolan", etc. which switch the texture (and often models/animations) over to the regional ones as well as switching changing the stats.

There are several types of aspects (aka features, which are different, but close enough) that can be used for a variety of situations. The most useful being:
- Flag - A boolean true or false value
- Choice - A list of possible string values
- String - A string value

