## General

`check-update: true`

Toggle the new version notice.

`auto-start: false`

Toggle starting the fishing contest when the plugin was enabled.  
You can use the contest as contents of your server by using this function.

`only-for-contest: false`

If true, don't change the vanilla fishing unless the contest has started.

`no-fishing-unless-contest: false`

When it's true, people can't fish unless the contest is ongoing.

`contest-disabled-worlds: []`

The list of worlds where players can't participate the contest.

**Example for using this:**
```
contest-disabled-worlds:
- 'world_nether'
- 'world_the_end'
```

## Auto-running

`enable: false`

Toggle auto-running feature. Using it, fishing contest starts periodically with predetermined timer.

`required-players: 5`

The minimum amount of players required to start contest.

`timer: 300`

Seconds for the time limit of contest.

`delay: 3600`

Seconds for the delay until contest starting after the plugin enables.

`period: 3600`

Seconds for the period between each starts of contest.

## Messages

`catch-fish`

The message that would be sent when someone caught a fish.

**Variables:**
* %player% - The name of fisher
* %length% - The length of fish
* %rarity% - The rarity of fish (upper case)
* %raritycolor% - The color of rarity
* %fish% - The name of fish
* %fishwithrarity% - The text whose format is "[Rarity] [Fish Name]" (with color)

`get-1st`

The message that would be sent when someone got new 1st.

`announce: -1`

The way to send the messages.  
'-1' means server broadcast, '0' is only for the player, and the positive number means the radius of announcing messages.  
When this number is set to '100', the players in 100 blocks will receive the message.

`no-fishing-allowed`

The message that would be sent when someone try to fish but it wasn't allowed.

`contest-start`

The message that would be sent when the fishing contest started.

`contest-stop`

The message that would be sent when the fishing contest ended.

`show-ranking: true`

Set whether the final ranking would be displayed when the contest ended.

`contest-top`

The message that would be sent when '/morefish top' command was sent.

`ranking-limit: 3`

The number of top records that would be displayed in the ranking.  
When it's set to '5', '/morefish top' command will show the ranking by 5th record.

**Variables:**
* %ordinal% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
* %number% - The numeric rank of player
* %player% - The name of fisher
* %length% - The length of fish
* %fish% - The name of fish

`contest-reward`

The message that would be sent when player gets the reward of contest.

**Variables:**
* %item% - The display name of reward item
* %ordinal% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
* %number% - The numeric rank of player
* %player% - The name of fisher

`cash-prize`

The message that would be sent when player gets the cash prize of contest.

**Variables:**
* %amount% - The amount of given money
* %format% - The formatted string with money and currency (e.g. $10.00, 30 Dollars) (Warning: Error occurs with EssentialsEcon)
* %ordinal% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
* %number% - The numeric rank of player
* %player% - The name of fisher

## Item Format

`display-name: "%raritycolor%%fish%"`

The display name of fish item.

**Variables:**
* %player% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
* %rarity% - The rarity of fish (upper case)
* %raritycolor% - The color of rarity
* %fish% - The name of fish

```
lore:
- "&7%length%cm"
- "&7Caught by %player%"
```

The lore of fish item.

**Variables:**
* %player% - The ordinal of player's rank (e.g. 1st, 2nd, 3rd, 4th)
* %rarity% - The rarity of fish (upper case)
* %raritycolor% - The color of rarity
* %length% - The length of fish
* %fish% - The name of fish
* %date% - The date when the fish was caught

## Fish List

The list of custom fish. You can edit it to taste.  
For details, see [Custom Fish Tutorial](https://github.com/elsiff/MoreFish/wiki/Custom-Fish-Tutorial).