As of **DragonEggDrop - Revival** version _1.4.1_, the ability to create custom dragons is possible! Previously a loot.yml was required and all configuration options were global to all dragons spawned in the end. Since then, the loot.yml was deprecated and replaced with dragon templates. Templates are easily configurable YAML files found in the `DragonEggDrop/dragons` folder that will be parsed and loaded as the plugin starts and randomly applied when a dragon respawns in The End. By default, there are 12 dragon templates created by the plugin on the first run. The dragon names and bar styles are pre-configured, but the loot is not ideal (unless players enjoy sticks). 

## Creating a New Template
There are 2 ways to start creating a template
1. Create a template from scratch. (i.e. New File -> "YourDragon.yml")
2. Copy an existing template and rename it **(recommended)**

For either option, a file must be created. When creating a file, you must be mindful that there are limitations on the file names. Failing to meet one of these requirements will result in your file not being loaded. 
* The file name MUST be unique
* The file name cannot contain spaces (' ' or \u0020)

The name of the file does not necessarily need to match the name of the dragon. The dragon's name is configured within the file itself, but the file name is used merely as a reference in-game for the [/dragontemplate](https://github.com/2008Choco/DragonEggDrop/wiki/DragonEggDrop-Commands#dragontemplate) command

![Copying a File](https://user-images.githubusercontent.com/10508906/29384186-33a5eea8-82a1-11e7-8fc3-e83d7a1e5d36.png)

## Customizing Your Dragon
Once a new file has been created, the dragon template is ready to be parsed and loaded into memory. However, having a copy of a dragon is most likely not what was intended. In order to customize the dragon, open the file and view its contents with your favorite text editor (Notepad++ is recommended, but other software such as Atom or Emacs will work as well).

![Default File Contents](http://i.imgur.com/XK0oIa0.png)

Many of these features should be self-explanatory, but for an in-depth guide on all supported configuration values, see [Supported Template Options](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#supported-template-options). Once your dragon has been configured the way you like, head in-game and execute the **/dragoneggdrop reload** command. After the plugin has reloaded, you should see your dragon when executing the **/dragontemplate list** command

![MyCustomDragon](http://i.imgur.com/XH8EaHS.png)

![Seen In-Game](http://i.imgur.com/ql2AoY0.png)

## Supported Template Options
Using the example of Tilenth.yml, one of the default dragon template files, the default dragon template file looks something similar to this:

    dragon-name: "&8Tilenth, Lord of Death"
    bar-style: SEGMENTED_20
    bar-color: PURPLE
    
    egg-spawn-chance: 25.0
    egg-name: "%dragon%&r's Egg"
    egg-lore:
      - "&7Tilenth has fallen, such a noble lord"
      - "&7Thy mighty power shalt never remain ignored"
      - "&7For thou shalt soon eternally roar"
    
    chest-spawn-chance: 100.0
    chest-name: "Loot Chest"
    min-loot: 5
    max-loot: 10
    
    announce-respawn: true
    spawn-weight: 0.05

    attributes:
      GENERIC_MAX_HEALTH: 600
      GENERIC_ARMOR: 15
      GENERIC_ATTACK_DAMAGE: 9
    
    loot:
      '1':
        weight: 1.0
        type: STICK
        data: 0
        damage: 1
        amount: 1
        display-name: '&bExample Item'
        lore:
        - '&6Configure me'
        - '&6to any item'
        enchantments:
          DURABILITY: 1

## dragon-name
The name of the dragon to be displayed above the boss bar. Colour codes are supported

## bar-style
The style of the boss bar to be displayed. A list of all supported bar style constants may be found on Spigot's [BarStyle Javadoc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarStyle.html) page. Defaults to "SOLID".

## bar-color
The colour of the boss bar to be displayed. A list of all supported bar colour constants may be found on Spigot's [BarColor Javadoc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html). Defaults to "PINK"

## egg-spawn-chance
The percent chance that a dragon egg may be spawned. This value may range from 0 (not possible) to 100 (always). If a chest is spawned in place of an egg and this value is greater than 0%, the egg will instead attempt to spawn within the chest.

## egg-name
The name to be displayed on the egg after it has been retrieved. `%dragon%` is a supported variable that will be replaced with the dragon's name to avoid having to re-type its name. Colour codes are supported

## egg-lore
The lore to be displayed on the egg after it has been retrieved. `%dragon%` is a supported variable that will be replaced with the dragon's name to avoid having to re-type its name. Colour codes are supported

## chest-spawn-chance
The percent change that a chest will spawn in place of an egg. This value may range from 0 (not possible) to 100 (always). If a chest is spawned in place of an egg and the [egg-spawn-chance](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#egg-spawn-chance) configuration value is set to a value greater than 0%, the egg will instead attempt to spawn within the chest.

## chest-name
The name to be displayed when opening the chest. This is merely aesthetic and brings no benefit to the loot. If a chest is not to be spawned, this option may be ignored.

## min-loot
The minimum amount of loot capable of being spawned within a chest. Can be any positive integer or 0

## max-loot
The maximum amount of loot capable of being spawned within a chest. Can be any positive integer or 0. This value must be greater than [min-loot](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#min-loot).

## announce-respawn
Whether the dragon's name will be announced in chat when it spawns or not. If set to true, a message will be broadcast to all players on the server announcing that the dragon has spawned.

## spawn-weight
The weight chance that the dragon will respawn. Weight is defined as weight over the sum of all weight. For example, if 2 dragons are created, one with a weight of 2 and the other 7, the first dragon will have a 2/9 chance to spawn whereas the second dragon will then have a 7/9 chance to spawn (2 + 7 = 9, the sum of all weight). This option supports decimal values.

## attributes
Attributes are a feature implemented by Mojang to determine the qualities or attributes so to speak, of an entity. There is a large list of attributes which may be found on [Spigot's Attribute List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html) (or, for more detail, on [Minecraft's Attribute Wiki](https://minecraft.gamepedia.com/Attribute)). Attributes may be applied similarly to [enchantments](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#enchantments) in the [loot](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#loot) section where a key (Spigot's attribute page lists all valid attributes) may be mapped to a decimal value from 0 to the maximum of the attribute. Any attribute listed in this section will be applied to the dragon when it is spawned. 

## loot
A list of all possible loot items that may be spawned in a chest. If the [chest-spawn-chance](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#chest-spawn-chance) is set to 0, this section may be left empty. All items must be categorized with an arbitrary tag (i.e. '1', '2', '3', 'potato') due to the limitations of YAML syntax.

### weight
The weight chance that the item will spawn in the chest. See [spawn-weight](https://github.com/2008Choco/DragonEggDrop/wiki/Creating-Custom-Dragons#spawn-weight) for a definition of weight.

### type
The type of item. This value accepts material constants listed on Spigot's [Material Javadoc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) page

### data
The data value of the item (i.e. type = DIRT and data = 1 results in coarse dirt). Note that this value is deprecated and will be removed in 1.13 when data values are removed from Minecraft's source code and replaced instead with states. 

### damage
The damage to apply to the item. For example, if a weapon type is provided (i.e. DIAMOND_SWORD), damage may be applied to it. The higher this value, the more damage is applied to the item

### amount
The amount of this item stack. This value is deprecated and soon to be replaced with two options, "min-amount" and "max-amount" in order to specify a range of quantity

### display-name
The name to display on the item. Colour codes are supported for this value

### lore
The lore to display on the item. Colour codes are supported for this value

### enchantments
A list of all enchantments to apply to an item. The value mapped to the enchantment is the level of the enchantment to apply. Be aware that most enchantment names ARE NOT identical to those displayed in-game. For a list of all possible enchantment values, see Spigot's [Enchantment Javadoc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) page.