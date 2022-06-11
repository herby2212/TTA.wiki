# General
Function overview and API explanation for the Titles part of TTA.

***

## Methods
### sendTitle
* `TTA_Methods.sendTitle(Player player, String title, int fadeint, int stayt, int fadeoutt, String subtitle, int fadeinst, int stayst, int fadeoutst)` - displays a `Title` and `Subtitle` to the player for the given duration
  * the total display duration is comprised of: `fadein + stay + fadeout`
  * if `subtitle` is null only the `Title` gets displayed
  * `Title` and `Subtitle` timings can differ as they are seperate parameters

## Notes
The function of TTA_Methods is recommended and listed above as it uses the right method for the the server version automatically.

Directly using the NMS_Title or LegacyTitle class is not recommended.