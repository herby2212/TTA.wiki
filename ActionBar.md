# General
This class features several methods for sending an ActionBar to a player.

***

## Methods

### ~~sendOldActionBar~~
* `NMS_ActionBar.sendOldActionBar(Player player, String message)` - displays a `ActionBar` for the player
  * **deprecated**
  * Not recommended to use anymore. **The function will be marked as private in a future release.**

### sendActionBar
* `NMS_ActionBar.sendActionBar(Player player, String msg)` - displays a `ActionBar` for the player
  * It automatically fades out based on the default MC times
* `NMS_ActionBar.sendActionBar(final Player p, final String msg, final int duration)` - displays a `ActionBar` for the player for the given duration
  * the duration is given in ticks e.g. duration = 60 => 3 seconds

### switchActionBar
* `NMS_ActionBar.switchActionBar(final Player p, final String msg, final int duration)` - displays an ActionBar after the 10 ticks
  * Can be used after a normal ActionBar (without duration) is sent, but is primarly designed for TTA internal use.