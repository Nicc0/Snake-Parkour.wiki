![SnakeParkour Commands Hedaer](http://i.imgur.com/YkhuC4a.png)

## How to use command?
`<argument>` - Required.  
`[argument]` - Optional.

`/<main/alias> <command>`

**Default Main Command** `snakeparkour`  
**Default Aliases** `sp`, `snake`  

If you want, you can change main command and aliases for this command in *config.yml*

## List of all commands
### Primary
| Command                 | Description                   | Permission                 |
|:------------------------|:-------------------------------|:---------------------------|
| `create <map-name>` | *Creating new map*               | snakeparkour.editor.create |
| `remove <map-name>` | *Removes existing map*            | snakeparkour.admin.remove  |
| `edit <map-name>`&nbsp;&nbsp;&nbsp;&nbsp;   | *Edit existing map*              | snakeparkour.editor.edit   |
| `save`                    | *Saves the currently edited map* | snakeparkour.editor.save   |
| `info [map-name]`       | *Displays information about map configuration*           | snakeparkour.player.join   |
| `list`                    | *Displays list of all maps*      | snakeparkour.player.list   |
| `join [map-name]`         | *Not supported yet :(*           | snakeparkour.player.join   |
| `leave`                   | *Not supported yet :(*           | snakeparkour.player.leave  |

### Map edit
Make sure that you are a map editor otherwise the command will not work.

| Command                  | Description                                                      | Permission               |
|:-------------------------|:-----------------------------------------------------------------|:-------------------------|
| `set block [path]`       | *Sets block (which you have in hand) for the moving part or path* | snakeparkour.editor.block|
| `set freq <double>`      |*Sets frequency*                                                   | snakeparkour.editor.freq |
| `set speed <number>`     |  *Sets speed (1.0)*                                               | snakeparkour.editor.speed|
|  `set length <number>`   | *Sets length (e.g. 6)*                                            |snakeparkour.editor.length|
| `set invert`             | *Toggle direction of moving part*                                |snakeparkour.editor.invert|
| `set path`               | *Sets path for moving part*                                       | snakeparkour.editor.path |
| `set spawn`              | *Location where players will be spawn after joining*             | snakeparkour.editor.spawn|
| `set join <true/false>`  | *Sets ability for player to join to parkour*                      | snakeparkour.editor.join |
| `set timer <true/false>` |  *Turns on/off time counter*                                      | snakeparkour.editor.timer|
| `set start`              |  *Sets location where the counter is started*                     | snakeparkour.editor.start|
| `set end`                |  *Sets location where the counter is stopped*                     | snakeparkour.editor.end  |

### Rewards (Not supported yet :cry:)
Make sure are you a map editor otherwise the command will not work.

| Command           	     | Destination                    	  | Permission                 	 |
|:---------------------------|:-----------------------------------|:-----------------------------|
| `rewards set <true/false>` | *Turns on/off rewards*              | snakeparkour.rewards.set     |
| `rewards add <type:value>` | *Adds new rewards of type*          | snakeparkour.rewards.add 	 |
| `rewards remove <type>`    | *Removes type from rewards*         | snakeparkour.rewards.remove  |
| `rewards list [type]`      | *Displays list of all rewards*     | snakeparkour.rewards.list    |

### See Also
* [List of all Permissions](https://github.com/Nicc0/Snake-Parkour/wiki/Permissions)
* [Creating Map Guide](https://github.com/Nicc0/Snake-Parkour/wiki/Creating-Map-Guide)

