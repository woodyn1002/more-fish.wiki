You can add your own fish with only your creativity.

```
rarity_name:
  CustomFish:
    display-name: "Custom Fish"
    lore:
    - "&7first line"
    - "&8second line"
    length-max: 1000
    length-min: 1
    icon: "RAW_FISH:1"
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
The format is "MINECRAFT_ID|DURABILITY" (ex: 'minecraft:stone|1').

`skip-item-format` makes your fish do not have the fish-item-format. (No display name, no lore.) Default value is `false`.

`commands` is the list of commands which will be sent by server when the fish was caught. This value isn't always required.