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
    commands:
    - "whisper @p hello world!"
```

`rarity_name` means the rarity of your fish.

**Rarity Value**
* common - 70%
* rare - 22%
* epic - 7%
* legendary - 1%

`CustomName` means the internal name of your fish.

`display-name` means the display name of your fish.

`lore` means the lore of your fish item. This value isn't always required.

`length-max` and `length-min` are the variables that determine the length of fish. You can set this value with real number.

`icon` means the icon of your fish item.  
The format is "MATERIAL:DURABILITY", and you can search the material value
 at [Spigot Javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

`commands` is the list of commands which will be sent by server when the fish was caught. This value isn't always required.