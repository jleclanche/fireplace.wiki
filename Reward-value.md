https://hearthstone.gamepedia.com/Arena

We first convert all card packs to gold, and all cards to their dust value. The final result is a tuple of (gold, dust).

For reward pools, we take all possible rewards, normalize their ranges to the mean average, divide each possible reward by the total amount of possible rewards (assuming even distribution of all rewards and ranges).

### 0-3

* 1 pack = 100 gold
* 1 of 25-40 gold, 25-40 dust, 1 common card
 * = 1 of 32.5 gold, 32.5 dust, 10 dust
  * = 10.83 gold + 10.83 dust + 3.3 dust

Total value: **110.83 gold, 11.13 dust**