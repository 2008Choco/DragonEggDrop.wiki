Permission nodes grant access to various features in **DragonEggDrop - Revival**; more notably, commands. By default, most permissions will be accessible _only_ by players with op. The permission nodes may be granted to users through the use of one of the numerous permission management plugins found on SpigotMC and BukkitDev. 

## dragoneggdrop.*
**Description:** Grants access to all permission nodes in DragonEggDrop  
**Default:** Op  
**Children:**
* [dragoneggdrop.help](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.help)
* [dragoneggdrop.reload](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.reload)
* [dragoneggdrop.template.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.template.*)

## dragoneggdrop.help
**Description:** Grant access to the [/dragoneggdrop help](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragoneggdrop) command  
**Default:** Op

## dragoneggdrop.reload
**Description:** Grant access to the [/dragoneggdrop reload](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragoneggdrop) command  
**Default:** Op

## dragoneggdrop.template.*:
**Description:** Grant access to the [/dragontemplate](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command and all its subcommands  
**Default:** Op  
**Children:**
* [dragoneggdrop.template.list](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.template.list)
* [dragoneggdrop.template.info](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.template.info)
* [dragoneggdrop.template.edit.*](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.template.edit.*)

## dragoneggdrop.template.list:
**Description:** Grant access to the [/dragontemplate list](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op

## dragoneggdrop.template.info
**Description:** Grant access to the [/dragontemplate <template> info](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op

## dragoneggdrop.template.edit.*:
**Description:** Grant access to the [/dragontemplate <template> edit](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command and all its subcommands  
**Default:** Op  
**Children:**
* [dragoneggdrop.template.edit.addloot](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.template.edit.addloot)
* [dragoneggdrop.template.edit.set](https://github.com/2008Choco/DragonEggDrop/wiki/Permission-Nodes#dragoneggdrop.template.edit.set)

## dragoneggdrop.template.edit.addloot
**Description:** Grant access to the [/dragontemplate <template> edit addloot [weight]](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op

## dragoneggdrop.template.edit.set
**Description:** Grant access to the [/dragontemplate <template> edit set](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command  
**Default:** Op