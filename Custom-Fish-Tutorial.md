You can add your own fish with only your creativity.

```
rarity_name:
  CustomFish:
    display-name: "Custom Fish"
    length-max: 1000
    length-min: 1
    icon:
      id: "minecraft:fish"
      amount: 1
      durability: 0
      display-name: "Custom Fish"
      lore:
      - "&7first line"
      - "&8second line"
      enchantments:
      - "minecraft:silk_touch|1"
    skip-item-format: false
    commands:
    - "whisper @p hello world!"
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
* display-name - display name
* lore - lore
* enchantments - item enchantments (format: "enchantment_id|level")
* unbreakable - unbreakable option
* skull-name - player name of skull items
* skull-texture - URL for custom skull texture

`skip-item-format` makes your fish do not have the fish-item-format. (No display name, no lore.) Default value is `false`.

`commands` is the list of commands which will be sent by server when the fish was caught. This value isn't always required.