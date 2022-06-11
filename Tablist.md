# General
Function overview and API explanation for the Tablist part of TTA.

***

## Methods
### sendTablist
* `TTA_Methods.sendTablist(Player player, String header, String footer)` - sets a `Tablist` for the given player

## Notes
Directly using the NMS_Tablist class is currently not recommended as it skips server version handling. For sending a Tablist the function above should be used.