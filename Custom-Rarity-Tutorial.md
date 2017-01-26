It's possible to change the odds of rarity and to create your own rarity, if you want it.

```
rarity-list:
  rarity_name:
    display-name: "Display name of the rarity"
    default: false
    chance: 70
    color: "reset"
    additional-price: 0.0
    no-broadcast: true
    no-display: true
    firework: false
```

`rarity_name` is the internal name of rarity.

`display-name` is the name shown when the fishing message was sent.

`default` marks the rarity as the default chance. (100% - [sum of other rarity chances])

`chance` means the odds of appearing. Type of this value is double. Make sure that the sum of all chances is 100.

`color` is the color of display text. See https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html

`additional-price` is bonus price to be used for Fish Shop.  
(Price = (Length × Multiplier) + Additional Price From Rarity)

`no-broadcast` toggles announcing the fishing messages.  
When this value is true, the fishing messages will be sent to only the player who caught the fish of this rarity.

`no-display` toggles showing the display name on fishing messages.  
When this value is true, %fishwithrarity% variable will return only the fish's name with color, without the rarity.  Refer to https://github.com/elsiff/MoreFish/wiki/Configuration#messages

`firework` launches blue firework on catcher.