# General
This class features a **advanced scoreboard** with several features listed below and corresponding methods to manage it.

## Features
* Anti-Flicker
* Full support for all MC versions between 1.8 and 1.18
* A animated title with a 1s refresh interval
   * The updating is handling by TTA internaly only a `List<String>` needs to be provided for the several title iterations
* 48 Character support for pre 1.13.2 MC versions
   * Content can be provided via `List<String>` for the several rows
   * The content can be updated on a per row basis


***
## Initilization
`new TTA_Scoreboards(Player player, List<String> headerContent, List<String> content);`

**Example**

`TTA_Scoreboards s = new TTA_Scoreboards(p, Arrays.asList("§aTitle", "§bTitle", "§cTitle", "§fTitle"),
 Arrays.asList("First Row", "§aSecond Color Row"));`

* _This scoreboard will further be used as example in the methods_

**Result**



## Methods

### updateTitle
* `TTA_Scoreboards.updateTitle();` - updates title to the next iteration in the list
    * gets automatically executed by TTA every second
    * e.g. `s.updateTitle();` - title `§aTitle` would move to next iteration `§bTitle`
* `TTA_Scoreboards.updateTitleData(List<String> newTitle);` - updates the current list of titles
    * animated title gets stopped while updating and then continues with the first element of the updated list
    * e.g. `s.updateTitleData(Arrays.asList("§2Updated Title", "§6Updated Title"));`
      * if executed when title is at `§bTitle` next title will be `§2Updated Title`

### updateRow
* `TTA_Scoreboards.updateRow(int row, String content);` - updates a selected row of the scoreboard
    * The counting is, if looking on the scoreboard, downwards starting at 0 for the first row and 15 for the last row
    * e.g. `s.updateRow(2, "§a§lUpdated Row!");` - row 2 turns from `§aSecond Color Row` to `§a§lUpdated Row!`

### updateContent
* `TTA_Scoreboards.updateContent(List<String> rowContents);` - updates all rows at once with the provided list of contents
    * if not enough rows are provided the left ones retain their value
    * if provided with null all rows get refreshed with their existing value

### remove
* `TTA_Scoreboards.remove();` - deletes the scoreboard and removes it from the player
    * e.g. `s.remove();`

## Additional Informations

### Scheduled Content Updating
If you want to update the content e.g. every second, with the current position of the player, the following way is recommended.

```
public static BukkitTask scoreboardcontent;

YourClass.scoreboardcontent = new BukkitRunnable() {
			
    @Override
    public void run() {
        try {
            Location loc = player.getLocation();
	    String playerLoc = "§aPosition X: §6"+ loc.getX() + " §aY: " + loc.getY() + " §aZ: " + loc.getZ();
	    s.updateRow(2, playerLoc);
        } catch(ConcurrentModificationException ex) {
            ex.printStackTrace();
        }

    }
}.runTaskTimerAsynchronously(this, 0, 20L);
```
