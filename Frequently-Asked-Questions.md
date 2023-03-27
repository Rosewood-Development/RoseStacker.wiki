### Will unstacked mobs or items stack together if I enable their stacking and then reload?
Yes!  If you have any entities that are unstacked, like when having the stacking feature disabled and then re-enabling it, loaded items and/or mobs will eventually merge into stacks.  RoseStacker has an internal task that runs to make sure everything is combined and that nothing was missed.  This task will run 30x slower than whatever you have your Stack Frequency setting (in the config.yml) set to.
***

### Why are my settings files being reset?
If your file is getting reset, it may be because you have an empty `spawn-requirements` list in your `spawner_settings.yml` file.  If you don't have any requirements, follow the setting with brackets.

Specifically, type it like this: `spawn-requirements: []`
***