This page contains the full property information for the "additionalDrops" section of the boss and minion information sections.
An "additionalDrop" object contains the following properties.

Please note that casing is important. If you miss capitalization on any of the properties they will not be loaded correctly.

* **item** (_Required_): This is the fully qualified domain:path name of the item to drop. Examples: minecraft:stone
* **minDrops** (_Required_): This is the minimum number of items to drop when creating drops.
* **maxDrops** (_Required_): This is the maximum number of items to drop when creating drops.
* **dropChance** (_Optional_): This is a percentage chance of dropping the item specified when the monster dies. 

```
{
    "item": "minecraft:gold_ingot",
    "minDrops": "1",
    "maxDrops": "5",
    "dropChance": 75
}
```