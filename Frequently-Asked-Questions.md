***

### Why aren't holograms showing above my block stacks or spawner stacks?
In order to see the holograms above block/spawner stacks, you need to install either the [Holographic Displays](https://dev.bukkit.org/projects/holographic-displays) (recommended) plugin *or* the [Holograms](https://www.spigotmc.org/resources/holograms.4924/) plugin.
***

### How do I convert from another plugin?
Thanks for considering our plugin!  You can convert your data from another stacking plugin into RoseStacker in a few easy steps.
1. Make a backup of your world and server files.  This is just to be safe.
2. Install RoseStacker while your other stacking plugin is still installed.
3. Use `/rs convert <pluginName>`.  All of your data will be instantly converted.
4. The next time your server restarts, make sure you uninstall your old stacking plugin.  Otherwise, the stack data will get all tangled up.
***

### Will unstacked mobs or items stack together if I enable their stacking and then reload?
Yes!  If you have any entities that are unstacked, like when having the stacking feature disabled and then re-enabling it, loaded items and/or mobs will eventually merge into stacks.  RoseStacker has an internal task that runs to make sure everything is combined and that nothing was missed.  This task will run 30x slower than whatever you have your Stack Frequency setting (in the config.yml) set to.
***
