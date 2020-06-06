# Protection creation
### **`/cpublic`** - _Create a public protection_<br />
Alias of `/lwc -create public`, or `/lwc -c public`<br />

Anyone can use a public protection, but no one can unlock it except for the owner.<br />

### **`/cprivate`** - _Create a private protection_<br />
Alias of `/lock`, `/lwc -create private`, or `/lwc -c private`<br />

Private means private: only you are able to access the protection unless you grant other users or groups access as well. This is done by adding them to the end of the command. You can add more than one user / group / town per command. When you prefix a user or group with an `@`, this user/group will be able to modify the protection to add or remove other users. They cannot disable the owner from modifying it. Several modifications can be made in a single command by separating each one with a space.<br />

**destrictions:**<br />

`<playername>` - give a player inventory-access<br />
`-<playername>` - deny a player inventory-access<br />
`@<playername>` - give a player inventory-access + permission to change the block-lock<br />
<br />
`g:<groupname>` - give a group inventory-access<br />
`-g:<groupname>` - deny a group inventory-access<br />
`@g:<groupname>` - give a group inventory-access + permission to change the block-lock<br />
<br />
`t:<townyname>` - give a town-group (e.g. with Towny plugin) inventory-access<br />
`-t:<townyname>` - deny a town-group (e.g. with Towny plugin) inventory-access<br />
`@t:<townyname>` - give a town-group (e.g. with Towny plugin) inventory-access + permission to change the block-lock<br />
<br />
**Examples:**<br />

* `/lock` - creates a private protection for yourself<br />

* `/cprivate Hidendra g:moderator` - creates a private protection for yourself, Hidendra, and the moderator group<br />

* `/lwc -c private @pop4959` - creates a private protection for yourself, and pop4959, who may also modify the protection<br />

* `/cmodify t:berlin` - grants access to the protection for all members of the town "berlin" (tested with Towny)<br />

### **`/cpassword`** - _Password-protect a block_<br />
Alias of `/lwc -create password`, or `/lwc -c password`<br />

Every time you log in you need to re-enter the password to access the protection. Anyone who knows the password can access the protection.<br />

### **`/cdonation`** - _Create a donation protection_<br />
Alias of `/lwc -create donation`, or `/lwc -c donation`<br />

Anyone can put items inside the protection, but they cannot be taken back out.<br />

### **`/cdisplay`** - _Create a display protection_<br />
Alias of `/lwc -create display`, or `/lwc -c display`<br />

Anyone can view the protection's contents, but cannot modify them.<br />
<br />

# Protection management

### **`/cmodify`** - _Modify an existing protection_<br />
Alias of `/lwc -modify`, or `/lwc -m`<br />
This command allow the same restriction-arguments as [/cprivate](https://github.com/pop4959/LWCX/wiki/Commands/_edit#cprivate---create-a-private-protection)

### **`/cremove`** - _Removes protection from a block_<br />
Alias of `/unlock`, `/lwc -remove`, or `/lwc -r`<br />

### **`/cunlock`** - _Unlock a password-protected block_<br />
Alias of `/lwc -unlock`, or `/lwc -u`<br />

### **`/cinfo`** - _Punch a protection to view information on it_<br />
Alias of `/lwc -info`, or `/lwc -i`<br />

### **`/climits`** - _View the number of protections you own, and the number you are allowed to create_<br />
Alias of `/lwc -info limits`, or `/lwc -i limits`<br />
<br />

# Protection flags

**`/credstone`** - _Toggles whether redstone should affect the protection_<br />
Alias of `/lwc flag redstone`<br />

**`/cmagnet`** - _Put nearby dropped items into the protected chest (or other blocks with inventories)_<br />
Alias of `/lwc flag magnet`<br />

**`/cautoclose`** - _Automagically close a protected door if it was opened_<br />
Alias of `/lwc flag autoclose`<br />

**`/callowexplosions`** - _Allows the protected block to be destroyed by an explosion_<br />
Alias of `/lwc flag allowexplosions`<br />

**`/chopper`** - _Controls whether or not hoppers can be used on a protected block_<br />
Note: This flag is functionally equivalent to adding both hopperin + hopperout flags.<br />
Alias of `/lwc flag hopper`<br />

**`/chopperin`** - _Controls whether or not hoppers can be used to place items into a protected block_<br />
Note: This flag is not supported when using alternative hopper protection.<br />
Alias of `/lwc flag hopperin`<br />

**`/chopperout`** - _Controls whether or not hoppers can be used to take items out of a protected block_<br />
Note: This flag is not supported when using alternative hopper protection.<br />
Alias of `/lwc flag hopperout`<br />

**`/cexemption` (admin-only)** - _Protection is exempt from being auto removed from LWC_<br />
Alias of `/lwc flag exemption`<br />

For more information read [Protection Flags](../Protection-Flags)<br />
<br />

# User modes

### **Persistent mode**<br />
will let you perform your last action on several blocks without needing to re-type the command.<br />
<br />
**`/cpersist`** - _Turns on/off the persist mode_<br />
Alias of `/lwc mode persist`<br />
<br />
### **Drop transfer mode**<br />
makes dropped items automatically go to a designated chest.<br />
<br />

**`/cdroptransfer`**<br />
Alias of `/lwc mode droptransfer`<br />

**`/cdroptransfer select`** - _Select the chest drops go to_<br />

**`/cdroptransfer <on/off>`** - _Enable/disable the droptransfer_<br />

**`/cdroptransfer status`** - _Display the status of the droptransfer_<br />
<br />

### **No lock mode**<br />
will disable automatic protection creation.<br />
<br />
**`/cnolock`** - _Turns on/off the no-lock mode_<br />
Alias of `/lwc mode nolock`<br />
<br />
### **No spam mode**<br />
will disable protection creation messages.<br />
<br />
**`/nospam`** - _Turns on/off the no-spam mode_<br />
Alias of `/lwc mode nospam`<br>
<br />

# Admin access
**`/lwc admin view`** - _View a protected inventory as if you were standing beside it using the protection's id._<br />

**`/lwc admin find`** - _View all protections created by a player_<br />

**`/lwc admin forceowner`** - _Change the owner of a protection_<br />

**`/lwc admin forceownerall`** - _Change the owner of all of a player's protections_<br />

**`/lwc admin remove`** - _Remove a protection by using its id_<br />

**`/lwc admin purge`** - _Remove all protections by a player_<br />

**`/lwc admin cleanup`** - _Attempt to cleanup the database_<br />

**`/lwc admin version`** - _View the loaded LWC version and the latest available_<br />

**`/lwc admin update`** - _Update to the latest version of LWC_<br />

**`/lwc admin report`** - _View the LWC performance report_<br />

**`/lwc admin convert`** - _Convert another plugin's database to LWC_<br />

**`/lwc admin clear`** - _Either removes all protections or all permissions from the protections_<br />
<br />

# Miscellaneous

**`/lwc history <player name>`** - _Search the history_<br />

**`/lwc details <history id>`** - _Filter the history_<br />
Display details from "History Id" obtained from `/lwc history`.<br />
<br />