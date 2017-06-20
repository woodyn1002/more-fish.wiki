You can add your own fish with only your creativity.

```
rarity_name:
  StarryFish:
    display-name: "Starry Fish"
    length-max: 1000
    length-min: 1
    icon:
      id: "minecraft:fish"
      amount: 1
      durability: 0
      lore:
      - "&7first line"
      - "&8second line"
      enchantments:
      - "minecraft:silk_touch|1"
    skip-item-format: false
    commands:
    - "whisper @p hello world!"
    conditions:
    - "time|night"
```

`rarity_name` means the rarity of your fish.

`CustomFish` means the internal name of your fish.

`display-name` means the display name of your fish.

`lore` means the lore of your fish item. This value isn't always required.

`length-max` and `length-min` are the variables that determine the length of fish. You can set this value with real number.

`icon` means the icon of your fish item.  
Only `icon.id` path is required, and the others are optional.

**Paths**
* id - minecraft id
* amount - item amount
* durability - data value (of dyes or tools)
* lore - lore
* enchantments - item enchantments (format: "enchantment_id|level")
* unbreakable - unbreakable option
* skull-name - player name of skull items
* skull-texture - Base64 code value for custom skull texture (e.g. _eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNmY5OWI1ODBkNDVhNzg0ZTdhOTY0ZTdkM2IxZjk3Y2VjZTc0OTExMTczYmQyMWMxZDdjNTZhY2RjMzg1ZWQ1In19fQ==_)

`skip-item-format` makes your fish do not have the fish-item-format. (No display name, no lore.) Default value is `false`.

`commands` is the list of commands which will be sent by server when the fish was caught. This value isn't always required.

`conditions` is the list of condition that affects emergence of the fish. The format is "condition_name|values...". You can put same type conditions multiply, like for two specific enchantments or three biomes requirement.

**Conditions**
* raining - **boolean** whether it's raining (ex. "raining|false")
* thundering - **boolean** whether it's thundering (ex. "thundering|true")
* time - **string [day, night]** whether it's day or night (ex. "time|night")
* biome - **string [[biome name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)]** conditional biome that the catcher's in (ex. "biome|ocean")
* enchantment - **string [ench id] and integer [level]** required enchantments that the catcher's fishing rod must have (ex. "enchantment|luck_of_the_sea|1")
* level - **integer** required player level of the catcher
* contest - **boolean** whether fishing contest is ongoing (ex. "contest|true")
* potioneffect - **string [effect id] and integer [amplifier]** required potion effect and amplifier (amplifier starts with 0) (ex. "potioneffect|minecraft:luck|0")
* height - **integer [min] and integer [max]** required specific y-axis (ex. "height|0|65")
* mcmmo_skill - **string [skill type] and integer [level]** required skill level of the catcher (ex. "mcmmo_skill|fishing|10")
* worldguard_region - **string** whether the catcher is in specific region (ex. "worldguard_region|fishery")