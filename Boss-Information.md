This page contains the full property information for the "bossInfo" section of the spawn information file.
A "bossInfo" object contains the following properties.

Please note that casing is important. If you miss capitalization on any of the properties they will not be loaded correctly.

* **domain** (_Required_): This is the monster's registered domain. This is typically the mod_id. Examples: minecraft
* **name** (_Required_): This is the monster's registered game name. This will not be the display name. Examples: zombie
* **displayName** (_Optional_): This property contains the custom display name to show above the monster's head.
* **maxHealth** (_Optional_): This property changes the monster's maximum health. 
* **attackDamage** (_Optional_): This property changes the monster's attack damage.
* **alwaysShowDisplayName** (_Optional_): Determines if the nameplate for this monster is always shown.
* **timeToWaitBeforeSpawn** (_Optional_): The number of ticks (NOT SECONDS) to wait before this monster is spawned. Defaults to 20 ticks (1 second) if not provided.
* **additionalDrops** (_Optional_): This is an object array of "dropInfo" objects. These are additional drops which can be spawned with the monster when it dies in addition to the monster's normal loot pool. Please see the Drop Information page for details.
* **commandToRunAtSpawn** (_Optional_): This property contains the minecraft command to run at spawn. This runs the command at the same permission level available to command blocks. So if a command block cannot run a command; neither can this spawn. **Note**: There can only ever be a single command run for a spawn. Commands cannot be chained.
* **nbt** (_Optional_): "Custom NBT data for this entity spawn. This will allow you to overwrite ANY data associated with this monster.

```
{
    "domain": "minecraft",
    "name": "zombie",
    "displayName": "Tuff Zombie!",
    "maxHealth": 100,
    "attackDamage": 50,
    "alwaysShowDisplayName": false,
    "timeToWaitBeforeSpawn": 200,
    "additionalDrops": [{}],
    "commandToRunAtSpawn": "/weather thunder",
    "nbt": {}
}
```
