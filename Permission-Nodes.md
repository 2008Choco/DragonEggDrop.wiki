Permission nodes grant access to various features in **DragonEggDrop - Revival**; more notably, commands. By default, most permissions will be accessible _only_ by players with op. The permission nodes may be granted to users through the use of one of the numerous permission management plugins found on SpigotMC and BukkitDev. 

## dragoneggdrop.*
**Description:** Grants access to all permission nodes in DragonEggDrop  
**Default:** Op  
**Children:**
* [dragoneggdrop.overridecrystals](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropoverridecrystals)
* [dragoneggdrop.command.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommand)

## dragoneggdrop.overridecrystals
**Description:** Override the allow-crystal-respawns configuration option and grant the ability to spawn dragons using crystals  
**Default:** false

## dragoneggdrop.command.*
**Description:** Grant access to all commands in DragonEggDrop  
**Default:** Op  
**Children:**
* [dragoneggdrop.command.reload](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandreload)
* [dragoneggdrop.command.respawn](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandrespawn)
* [dragoneggdrop.command.respawn.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandrespawn)
* [dragoneggdrop.command.template](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandtemplate)
* [dragoneggdrop.command.template.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandtemplate)

## dragoneggdrop.command.reload
**Description:** Grant access to the [/dragoneggdrop reload](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragoneggdrop) command  
**Default:** Op

## dragoneggdrop.command.respawn.*:
**Description:** Grant access to the [/dragonrespawn](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command and all its subcommands  
**Default:** Op  
**Children:**
* [dragoneggdrop.command.respawn.stop](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandrespawnstop)
* [dragoneggdrop.command.respawn.start](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandrespawnstart)
* [dragoneggdrop.command.respawn.template](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandrespawntemplate)

## dragoneggdrop.command.respawn.stop:
**Description:** Grant access to the [/dragonrespawn stop](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command  
**Default:** Op

## dragoneggdrop.command.respawn.start:
**Description:** Grant access to the [/dragonrespawn start](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command  
**Default:** Op

## dragoneggdrop.command.respawn.template:
**Description:** Grant access to the [/dragonrespawn template](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command  
**Default:** Op

## dragoneggdrop.command.template.*:
**Description:** Grant access to the [/dragontemplate](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command and all its subcommands  
**Default:** Op  
**Children:**
* [dragoneggdrop.command.template.list](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandtemplatelist)
* [dragoneggdrop.command.template.info](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropcommandtemplateinfo)

## dragoneggdrop.command.template.list:
**Description:** Grant access to the [/dragontemplate list](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op

## dragoneggdrop.command.template.info
**Description:** Grant access to the [/dragontemplate <template> info](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op

## dragoneggdrop.command.template.generateloot
**Description:** Grant access to the [/dragontemplate <template> generateloot](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op