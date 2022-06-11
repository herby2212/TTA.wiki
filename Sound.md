# General
This enum class provides a list of all minecraft sounds with their names for different minecraft versions and a method to retreive the corect sound for a version.

***

## Methods

### GetSoundByName
* `TTA_Sounds.GetSoundByName(String soundName)` - returns the `Sound` for the provided soundName if one is found else `null`
  * corrently the `soundName` needs to match the name of the sound for the server version the plugin is running on