Permission nodes grant access to various features in **DragonEggDrop - Revival**; more notably, commands. By default, most permissions will be accessible _only_ by players with op. The permission nodes may be granted to users through the use of one of the numerous permission management plugins found on SpigotMC and BukkitDev. 

## dragoneggdrop.*
**Description:** Grants access to all permission nodes in DragonEggDrop  
**Default:** Op  
**Children:**
* [dragoneggdrop.command.reload](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdropreload)
* [dragoneggdrop.command.respawn.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroprespawn)
* [dragoneggdrop.command.template.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroptemplate)

## dragoneggdrop.command.reload
**Description:** Grant access to the [/dragoneggdrop reload](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragoneggdrop) command  
**Default:** Op

## dragoneggdrop.respawn.*:
**Description:** Grant access to the [/dragonrespawn](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command and all its subcommands  
**Default:** Op  
**Children:**
* [dragoneggdrop.respawn.stop](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroprespawnstop)
* [dragoneggdrop.respawn.start](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroprespawnstart)
* [dragoneggdrop.respawn.template](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroprespawntemplate)

## dragoneggdrop.respawn.stop:
**Description:** Grant access to the [/dragonrespawn stop](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command  
**Default:** Op

## dragoneggdrop.respawn.start:
**Description:** Grant access to the [/dragonrespawn start](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command  
**Default:** Op

## dragoneggdrop.respawn.template:
**Description:** Grant access to the [/dragonrespawn template](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragonrespawn) command  
**Default:** Op

## dragoneggdrop.template.*:
**Description:** Grant access to the [/dragontemplate](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command and all its subcommands  
**Default:** Op  
**Children:**
* [dragoneggdrop.template.list](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroptemplatelist)
* [dragoneggdrop.template.info](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdroptemplateinfo)

## dragoneggdrop.template.list:
**Description:** Grant access to the [/dragontemplate list](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op

## dragoneggdrop.template.info
**Description:** Grant access to the [/dragontemplate <template> info](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op