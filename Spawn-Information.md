The spawn information file is a uniquely named file in the the "FTD_Summons" folder of the configuration folder. 
This file is formatted as JSON and should have a .json extension though it is not required.

The JSON for this file has the following properties:

* **key** (_Required_): This is the unique identifier for this boss. There can only be one spawn information file which has this key as it is used to register the unique item in the game and it's associated recipe. Warnings are printed if this is not unique.
* **bossInfo** (_Required_): This is the boss information for the main boss summoned with this file. More information about bosses can be found in the boss information page.
* **bossAddInfo** (_Optional_): This is an array of boss add information. These can be summoned before or after the boss is summoned. More information about this section can be found in the minion information page.
* **recipe** (_Optional_): This is the standard minecraft recipe format. Use this field to define a recipe for the boss. This section is optional. If not provided; players would have to get the item registered as part of quest rewards (other mods) or through loot in chests or some other means.

Sample Layout:
```
{
    "key": "Custom_Creeper",
    "bossInfo": {},
    "bossAddInfo": [{}],
    "recipe": {}
}
```