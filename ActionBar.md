# General
This class features several methods for sending an ActionBar to a player.

***

## Methods

### sendActionBar
* `TTA_Methods.sendActionBar(Player player, String msg)` - displays a `ActionBar` for the player
  * It automatically fades out based on the default MC times
* `TTA_Methods.sendActionBar(Player player, String msg, int duration)` - displays a `ActionBar` for the player for the given duration
  * the duration is given in ticks e.g. duration = 60 => 3 seconds

## Notes
Directly using the NMS_ActionBar class is currently not recommended as it skips server version handling. For sending a ActionBar the function above should be used.