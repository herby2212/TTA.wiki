# General
This class features several methods for a easier version management of a plugin by providing either **direct checks for a version**, **a group of versions** or **if a version is higher/smaller**.

***

## Methods

### getVersion
* `TTA_BukkitVersion.getVersion();` - returns the bukkit version of the server e.g. 1.16.5-R0.1-SNAPSHOT
* `TTA_BukkitVersion.getVersion(boolean split, int parts);`
    * `split` disabled: returns the full server version e.g. 1.16.5-R0.1-SNAPSHOT
    * `split` enabled: returns the version indication e.g. 1.16.5
    * The options parts allows to select the amount of numbers to return **(**`split` **need to be enabled)**
        * e.g. `parts` = 2 -> 1.16; `parts` = 3 -> 1.16.5

### getVersionAsInt
* `TTA_BukkitVersion.getVersionAsInt();` - returns the version as int
    * e.g. 1.16 -> 116
* `TTA_BukkitVersion.getVersionAsInt(int parts);` - returns the version as int while allowing to specify the amount of parts of the version indication for the integer
    * e.g. 1.16.5 with `parts` = 2 -> 116; `parts` = 3 -> 1165

### isVersion
* `TTA_BukkitVersion.isVersion(String version);` - check a string against the version indication of the server
    * e.g. 1.16.5 == 1.16.5
* `TTA_BukkitVersion.isVersion(String version, int parts);` - same as before while allowing to specify the amount of parts (can be useful if you only want to check for the major version e.g. 1.16)

### matchVersion
* `TTA_BukkitVersion.matchVersion(List<String> versions);` - checks a list of versions (e.g. 1.16.5, 1.14.4) against the server version
* `TTA_BukkitVersion.matchVersion(List<String> versions, int parts);` - allows to set the amount of parts to check for a match (e.g. 1.16, 1.14 when `parts` = 2)

### getMajorVersionAsInt
* `TTA_BukkitVersion.getMajorVersionAsInt()` - returns the major version of the servers bukkit version as integer
  * e.g. bukkit version = 1.18.2 => returns: 1

### getMinorVersionAsInt
* `TTA_BukkitVersion.getMinorVersionAsInt()` - returns the minor version of the servers bukkit version as integer
  * e.g. bukkit version = 1.18.2 => returns: 18

### getPatchVersionAsInt
* `TTA_BukkitVersion.getPatchVersionAsInt()` - returns the patch version of the servers bukkit version as integer
  * e.g. bukkit version = 1.18.2 => returns: 2