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

***

## Position
This class contains methods to get the view direction of the player. 
It also contains methods to get the required position to spawn a EnderDragon/Wither for a legacy BossBar.

### getCardinalDirection
* getCardinalDirection(Player player) - returns the cardinal direction of the player depending on his orientation as String
  * e.g. rotation between `157.5 and 202.5` => `S` for South

### getPlayerLocEnderDragon
* Position.getPlayerLocEnderDragon(Player player) - returns the required `Location` for a BossBar depending on the players view direction
  * Intended for BossBars for minecraft versions 1.6 & 1.7

### getPlayerLocWither
* Position.getPlayerLocWither(Player player) - returns the required `Location` for a BossBar depending on the players view direction
  * Intended for BossBars for minecraft version 1.8

***

## Reflection
This class contains of methods regarding the usage of NMS.

### getNMSClass
* `Reflection.getNMSClass(String name)` - returns the `Class` from net.minecraft.server for the server version
  * e.g. Class = IChatBaseComponent, server version = 1.12.2 => class `IChatBaseComponent` gets returned from `net.minecraft.server.v1_12_R1.IChatBaseComponent`

### getCraftClass
* `Reflection.getCraftClass(String name)` - returns the `Class` from org.bukkit.craftbukkit for the server version
  * e.g. Class = CraftServer, server version = 1.12.2 => class `CraftServer` gets returned from `org.bukkit.craftbukkit.v1_12_R1.CraftServer`

### sendPacket
* `Reflection.sendPacket(Player player, Object packet)` - sends a package to a player
* `Reflection.sendPacket(ArrayList<Player> players, Object packet)` - sends a package to a `List` of players

***

## TPS
This class can be used to get the TPS (ticks per second) of the server.

### getTPS
* `TPS.getTPS(int ticks)` - returns the TPS of the server as double
  * e.g. TPS.getTPS(100) => ideally results in 20.0 ticks per second