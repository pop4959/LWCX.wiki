| Node | Description |  
|:---|:---|
| lwc.* | Full administrative access to LWC add `lwc.protect` and `lwc.admin`
| lwc.protect | The main permission node that should be given to players. It allows players to:<br><ul><li>Create and remove their own protections</li><li>Viewing the owner of any protection</li><li>Setting non-Admin flags and modes</li><li>Unlock password-protected chests</li></ul><br>This permission works seperately from the ones listed here. If you want to have finer control, you must set this one to false first! <br>This permission node is also effectively the same as the following permission nodes combined:<br><ul><li>lwc.create.&#8727;</li><li>lwc.modify</li><li>lwc.unlock</li><li>lwc.info</li><li>lwc.remove</li><li>lwc.flag.&#8727; </li><li>lwc.autoprotect</li></ul> |
| lwc.admin | Gives the player **absolute** access to LWC. It gives them **destructive** powers along with the ability to view **and remove** any protection at will. The player can essentially **delete every protection** if they are not careful with one command. They also have access to any command under `/lwc admin` |  
| lwc.deny | Prevents players with this node from interacting with anything LWC can protect. For example, from opening or destroying protected and unprotected chests, furnaces, etc if protectable. | 
| lwc.mod | Allows the player to open any LWC protection, but does not give them destructive powers such as being able to remove a protection or access to `/lwc admin` |  
| lwc.shownotices | Shows protection notices to the player. For example, when they click on a protection they can access, they will see `Notice: This XXXX is protected by YYY`. This is mainly useful for administrative roles so that you know that a chest you opened is protected by LWC and who it is protected by. |  

## Advanced permissions

| Node | Description |  
|:---|:---|
| lwc.admin.remove | Allows the player to remove any protection using `/remove` or simply destroying the block normally. |  
| lwc.admin.`command` | Aside from `lwc.admin.remove`, any other lwc.admin permission only gives the command from `/lwc admin`.  <br>For example, `lwc.admin.cleanup` will give the player access to just `/lwc admin cleanup` |

## Others permissions

| Node | Description |  
|:---|:---|
| lwc.flag.* or lwc.allflags | Gives you access to every usable flag. <ul><li>lwc.flag.redstone</li><li>lwc.flag.magnet</li><li>lwc.flag.autoclose</li><li>lwc.flag.allowexplosions</li></ul>|
| lwc.mode.* or lwc.allmodes | Gives you access to every usable mode, provided they are already disable <ul><li>lwc.mode.persist</li><li>lwc.mode.droptransfer</li><li>lwc.mode.nospam</li></ul>|
| lwc.autoprotect | Will allow you to control whose blocks (Blocks as outlined in the config) will be auto-protected. You need to have disabled lwc.protect before this permission will take effect.|