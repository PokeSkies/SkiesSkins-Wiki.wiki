**WORK IN PROGRESS NOTICE** - This guide is still a work in progress and will be improved/completed over time.

This guide will explain the process of using Cobblemon's systems to create custom textured or formed Pokemon. At the center of creating skins is the Cobblemon Aspect system, which dictates which textures, models, and animations are displayed for a given Pokemon. Understanding this system is important to properly setting up your skin system for the future! There are several guides out there explaining parts of this system, but some of them don't cover details that pertain exactly to this use case. Either way, I would recommend reading the "[Custom Pokemon](https://cobblemon.com/en/guides)" guide from the Cobblemon Team either before or after this guide.

# Fundamentals
The following sections are important precursor information to be proficient in creating skins.

### What's a "skin"?
A skin is a general term I use to refer to a Pokemon with a unique/changed texture, often also called a Custom Texture or similar. However, how the skins are configured also means that the Pokemon can have a changed model, animation, or even stats for custom forms. Those things are all dictated by the same system so a skin can be any combination of them. It's entirely up to you how you want your skin to look and act, all that matters is the "aspects" that make it so.

### What's an aspect?
Aspects are hard to explain well, but essentially they are identifiers/flags that a Pokemon can have, which will allow it to dynamically change its look or stats. The way I learned was by looking at how Cobblemon itself uses aspects. The most prominent aspect is the "shiny" aspect, which every Pokemon inherits. This aspect is a flag-type (boolean) aspect to define whether or not the shiny texture should be used. Then there are also the regional aspects, like "galarian", "alolan", etc. which switch the texture (and often models/animations) over to the regional ones as well as switching changing the stats.

There are several types of aspects (aka features, which are different, but close enough) that can be used for a variety of situations. The most useful being:
- Flag - A boolean true or false value
- Choice - A list of possible string values
- String - A string value

This probably doesn't make sense still, and honestly, it doesn't make 100% sense to me yet either, but the rest of this guide will show you enough to make use of aspects.

### Resource Packs and Data Packs
If you don't already know the difference, it is fundamental to understand the difference between Resource and Data packs. Resource Packs are for the client and provide necessary files to the client to display your custom assets. These work with the `assets` folder. Data Packs are for the server and provide the server with additional information on what you want the game or mods to change or do. These work with the `data` folder. Typically resource packs and data packs are kept separate, but they can be combined into one pack. Now for when and why, the Cobblemon guide gives a good summary of this:
* Data packs as a stand-alone are useful for servers, as servers do not need assets
* Resource packs are useful for players playing on servers (which have a data pack with the data)
* A single "pack" with the data and resource pack files together is useful for players who are playing in singleplayer and need both the data and the assets

If you've never created either of these packs before, fundamental to the both resource and data packs is the `pack.mcmeta` file, which tells Minecraft to load this as a pack as well as provides additional details. 
**// TODO: Add more pack creation information**

# Creating Your Skin
To get started, assuming your skin only wants to modify a Pokemon's texture, you're going to need: an idea, textures, aspect/feature assignment files, and a resolver file. For skins that go a step further and modify models, animations, posers, or stats, please read the next section on [Advanced Skins]() after this one.

### The Idea
Hopefully, you've got this part covered already, but in case you haven't, you will need an idea of what you want to make. Keeping things simple to start with helps to simplify the implementation. For this example, I am going to be using the community-made idea of taking Voltorb and turning it into the different types of Poke Balls. These are relatively simple color changes instead of massive re-textures.

### The Textures
Assuming you're making the textures yourself, you'll need to first download the Pokemon's base texture files and then modify them. The easiest way to download the textures is directly from the [Cobblemon Repo's assets](https://gitlab.com/cable-mc/cobblemon/-/tree/main/common/src/main/resources/assets/cobblemon/textures/pokemon?ref_type=heads). Now, an important warning here about git repositories. They are an ever-evolving place, which means assets often get updated or uploaded before the next update has been released. You will want to ensure the assets you are downloading are in the already released version and have not been changed for a future release. The best way to do so is by comparing the last changed date of the files to the date of the last release. If your files have been updated since the last release, it's recommended to either wait for the next release before making your skin (because you're going to have to update them anyway) or to check the history of the file and move the repository back to before the last release. Also, another note about downloading textures! Depending on the Pokemon, they may simply have two texture files (a base and a shiny), or they may have many more. This guide assumes there are only two textures, like with Voltorb. If there are more, please refer to the advanced section after this.

Now with your downloaded base files, open them up in your image editor of choice (I recommend Aseperite, Photoshop, or BlockBench) and begin your edits. Though it may be difficult to imagine what your changes will look like. For this, you will first need to download and install BlockBench, then obtain a copy of the Pokemon model you're creating your texture for. To get the model, download the `.geo.json` file from the [Cobblemon Repo's assets](https://gitlab.com/cable-mc/cobblemon/-/tree/main/common/src/main/resources/assets/cobblemon/bedrock/pokemon/models?ref_type=heads). Then once downloaded, drag and drop your `.geo.json` model file into your BlockBench, followed by your modified texture as an import. You should now be able to directly see what your changes have done to your model. You can even draw directly on the model or have your changes live update using BlockBench.

Once your texture files are created, you need to place them inside your Resource Pack for distribution to players. Specifically, textures *should* go in the `/assets/cobblemon/textures/pokemon/<####_pokemon>/` folder. An example for a Voltorb skin would be to place it in the `/assets/cobblemon/textures/pokemon/0100_voltorb/` folder. You do not have to place them here if you know what you're doing, but I would not recommend it if you don't. Whenever you end up placing them, please keep in mind the file path for later use.

### Aspects/Features Files
Feature files are how you define a Pokemon as being "capable" of holding a certain aspect. If an aspect can be applied to the Pokemon (either via give or edit), then a Resolver File will determine how the Pokemon visibly changes and a species file will change how it changes stats-wise.

# Advanced Pokemon
### Multiple Textures
### Models
### Animations
### Posers
### Species