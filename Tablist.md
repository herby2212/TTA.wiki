# General
Function overview and API explanation for the Tablist part (normal & animated) of TTA.

***

## Methods
### sendTablist
* `TTA_Methods.sendTablist(Player player, String header, String footer)` - sets a `Tablist` for the given player

### sendAnimatedTablist
* `TTA_Methods.sendAnimatedTablist(Player player, List<String> headers, List<String> footers, int refreshRateInTicks)` - sets a animated tablist for the given player
  * the `refreshRateInTicks` affects both the header and footer _(20 ticks = 1 second)_
  * to change a header or footer re-execute this function with the updated parameters

## Notes
Directly using the NMS_Tablist or AnimatedTablist class is currently not recommended as it skips server version handling. For sending a Tablist the functions above should be used.