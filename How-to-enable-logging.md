(From reddit, modified by Patashu)

NOTE: As of version 3.0, there are a lot of extra lines added to Power.log that are just bloat. Feel free to remove all lines containing PowerProcessor and PowerTaskList to shorten it without losing any important information.

### How to enable Logging in Hearthstone

##### Windows
Create a `log.config` file in one of the two following folders:
* `C:\Users\YOURUSER\AppData\Local\Blizzard\Hearthstone`
* `%LOCALAPPDATA%/Blizzard/Hearthstone`

##### Wine
See Windows section or:
* Create a `log.config` in the folder `WINEPREFIX/drive_c/users/YOURUSER/Local Settings/Application Data/Blizzard/Hearthstone`

##### OS X
Create a `log.config` file in the folder `~/Library/Preferences/Blizzard/Hearthstone`

##### Android
[Instructions here](https://www.reddit.com/r/hearthstone/comments/3i2que/how_to_track_your_pack_openings_for_tomorrows_tgt/cucy4un)

#### log.config contents
* Put the following text in the file

```ini
[Achievements]
LogLevel=1
FilePrinting=true
ConsolePrinting=true
ScreenPrinting=false

[Power]
LogLevel=1
FilePrinting=true
ConsolePrinting=true
ScreenPrinting=false
```

You're DONE! Now you're all set forever. Relaunch Hearthstone if you had it open. The log file, called `Power.log`, containing all your data will be found in the Hearthstone installation directory:

* **Windows**:
`C:\Program Files (x86)\Hearthstone\Logs\Power.log` (or just Program Files for 32 bit people)
* **Mac**: `/Applications/Hearthstone/Logs/Power.log`

Power.log is the most important file for Hearthstone scientists, because it contains almost everything that occurs in a game - every tag change, every Entity being created or changing zones, every trigger and more. For example, here's Lorewalker Cho triggering:

```
D 16:01:46.3267045 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Lorewalker Cho id=38 zone=PLAY zonePos=2 cardId=EX1_100 player=2] SubType=TRIGGER Index=0 Target=0
D 16:01:46.3282047 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=73 CardID=
D 16:01:46.3292048 GameState.DebugPrintPower() -             tag=ZONE value=HAND
D 16:01:46.3297049 GameState.DebugPrintPower() -             tag=CONTROLLER value=2
D 16:01:46.3307050 GameState.DebugPrintPower() -             tag=ENTITY_ID value=73
D 16:01:46.3317051 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=8
D 16:01:46.3322052 GameState.DebugPrintPower() -             tag=CANT_PLAY value=0
D 16:01:46.3332053 GameState.DebugPrintPower() -     ACTION_END
```

This information is detailed enough to create a game replay (Hearthstone Deck Tracker does this, for example).

Every time you re-open Hearthstone, Power.log will be erased and started from scratch, so be careful to save what you need before doing that.

### Achievements.log: Log card pack openings

With the Achievements logger enabled, whenever you gain a card, that will be logged to the `Achievements.log` file. It is therefore possible to track which cards have been opened in a card pack or after an arena run. For example, opening a classic and a GVG card pack:

```
D 14:34:46.6134320 NotifyOfCardGained: [name=Shadow Madness cardId=EX1_334 type=ABILITY] [CardFlair: Premium=GOLDEN] 2
D 14:34:46.6147410 NotifyOfCardGained: [name=Coldlight Oracle cardId=EX1_050 type=MINION] [CardFlair: Premium=STANDARD] 3
D 14:34:46.6157700 NotifyOfCardGained: [name=Knife Juggler cardId=NEW1_019 type=MINION] [CardFlair: Premium=STANDARD] 3
D 14:34:46.6167030 NotifyOfCardGained: [name=Lightning Storm cardId=EX1_259 type=ABILITY] [CardFlair: Premium=STANDARD] 3
D 14:34:46.6175550 NotifyOfCardGained: [name=Young Dragonhawk cardId=CS2_169 type=MINION] [CardFlair: Premium=STANDARD] 3
D 14:35:32.0669540 NotifyOfCardGained: [name=Glaivezooka cardId=GVG_043 type=WEAPON] [CardFlair: Premium=STANDARD] 3
D 14:35:32.0675820 NotifyOfCardGained: [name=Kezan Mystic cardId=GVG_074 type=MINION] [CardFlair: Premium=STANDARD] 3
D 14:35:32.0681060 NotifyOfCardGained: [name=Lightbomb cardId=GVG_008 type=ABILITY] [CardFlair: Premium=GOLDEN] 2
D 14:35:32.0686110 NotifyOfCardGained: [name=Seal of Light cardId=GVG_057 type=ABILITY] [CardFlair: Premium=STANDARD] 3
D 14:35:32.0691240 NotifyOfCardGained: [name=Goblin Sapper cardId=GVG_095 type=MINION] [CardFlair: Premium=STANDARD] 3
```


### Reading Power.log programmatically

The Python HSLog library can read Power.log files and extract game state out of them: https://github.com/HearthSim/python-hslog

The full gamestate protocol is explained here: https://hearthsim.info/docs/gamestate-protocol/