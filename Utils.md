# General
The Utils part of TTA consists of multiple smaller classes each designed for a feature.

***

## Ping
This class contains methods to get the current ping of the player his server.

### ~~getPingV1~~
* `Ping.getPingV1(Player player)` - returns the ping of the player as int
  * **deprecated**
  * For old MC versions 1.7.10 & 1.8 this method can be tried if `getPingV2` does not work

### getPingV2
* `Ping.getPingV2(Player player)` - returns the ping of the player as int

## Position
This class contains methods to get the view direction of the player. 
It also contains methods to get the required position to spawn a EnderDragon/Wither for a legacy BossBar.

### getCardinalDirection
* getCardinalDirection(Player player) - returns the cardinal direction of the player depending on his orientation
  * e.g. rotation between `157.5 and 202.5` => `S` for South

### getPlayerLocEnderDragon
* Position.getPlayerLocEnderDragon(Player player) - returns the required `Location` for a BossBar depending on the players view direction
  * Intended for BossBars for minecraft versions 1.6 & 1.7

### getPlayerLocWither
* Position.getPlayerLocWither(Player player) - returns the required `Location` for a BossBar depending on the players view direction
  * Intended for BossBars for minecraft version 1.8

## Reflection
## TPS