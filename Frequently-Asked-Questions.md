***

### Why aren't holograms showing above my block stacks or spawner stacks?
In order to see the holograms above block/spawner stacks, you need to install either the [Holographic Displays](https://dev.bukkit.org/projects/holographic-displays) (recommended) plugin *or* the [Holograms](https://www.spigotmc.org/resources/holograms.4924/) plugin.
***

### Will unstacked mobs or items stack together if I enable their stacking and then reload?
Yes!  If you have any entities that are unstacked, like when having the stacking feature disabled and then re-enabling it, loaded items and/or mobs will eventually merge into stacks.  RoseStacker has an internal task that runs to make sure everything is combined and that nothing was missed.  This task will run 30x slower than whatever you have your Stack Frequency setting (in the config.yml) set to.
***
