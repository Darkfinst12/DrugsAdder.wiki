Permission-Groups are in **Bold** written, the Permissions below are included in the group, if it is written in *Italic*
it is an own group that is included.

The group `drugsadder.user` is the default group and is assigned to all players.
Individual permissions can be withdrawn.
Depending on the permission plugin, this is possible by:

* Set the permission to false: `drugsadder.barrel.create: false`
* Or by the prefix '**-**' : `-drugsadder.barrel.create`

| Permission                           | Description                                             | Info           |
|--------------------------------------|---------------------------------------------------------|----------------|
| **drugsadder.user**                  | Access to everything needed to process Drugs            | Default-Group  |
| *drugsadder.barrel*                  |                                                         |                |
| *drugsadder.crafter*                 |                                                         |                |
| *drugsadder.press*                   |                                                         |                |
| *drugsadder.plant*                   |                                                         |                |
| *drugsadder.table*                   |                                                         |                |
|                                      |                                                         |                |
| **drugsadder.***                     | Gives Access to every Permission                        |                |
| *drugsadder.admin*                   |                                                         |                |
| *drugsadder.cmd*                     |                                                         |                |
| *drugsadder.user*                    |                                                         |                |
|                                      |                                                         |                |
| **drugsadder.admin**                 | Gives access to every Command                           | Default for OP |
| *drugsadder.cmd*                     |                                                         |                |
| *drugsadder.user*                    |                                                         |                |
|                                      |                                                         |                |
| **drugsadder.crafter**               | Allow to create and access Crafters                     |                |
| drugsadder.crafter.create            | Allow to create a Crafter                               |                |
| drugsadder.crafter.open              | Allow to open a Crafter                                 |                |
|                                      |                                                         |                |
| **drugsadder.barrel**                | Allow to create and access Barrels                      |                |
| drugsadder.barrel.create             | Allow to create a Barrel                                |                |
| drugsadder.barrel.open               | Allow to open a Barrel                                  |                |
|                                      |                                                         |                |
| **drugsadder.press**                 | Allow to create and use the Press to process Drugs      |                |
| drugsadder.press.create              | Allow to create a Press                                 |                |
| drugsadder.press.use                 | Allow to use a Press                                    |                |
|                                      |                                                         |                |
| **drugsadder.table**                 | Allow to create and access the Table to process Drugs   |                |
| drugsadder.table.create              | Allow to create a Table                                 |                |
| drugsadder.table.open                | Allow to open a Table                                   |                |
|                                      |                                                         |                |
| **drugsadder.plant**                 | Allow to create and harvest a Plant                     |                |
| drugsadder.plant.create              | Allow to plant a Plant                                  |                |
| drugsadder.plant.harvest             | Allow to harvest a Plant                                |                |
|                                      |                                                         |                |
| **drugsadder.cmd**                   | Gives access to all DrugsAdder Commands                 |                |
| *drugsadder.cmd.reload*              | Reload config                                           |                |
| *drugsadder.cmd.info*                |                                                         |                |
| *drugsadder.cmd.list*                |                                                         |                |
| *drugsadder.cmd.player*              |                                                         |                |
|                                      |                                                         |                |
| **drugsadder.cmd.info**              | Information about the Plugin                            |                |
| drugsadder.cmd.info.drugs            | Information about a specific Drug                       |                |
| *drugsadder.cmd.info.recipes*        |                                                         |                |
| drugsadder.cmd.info.customitems      | Information about a specific CustomItem                 |                |
| drugsadder.cmd.info.plants           | Information about a specific Plant                      |                |
|                                      |                                                         |                |
| **drugsadder.cmd.info.recipes**      | Information about Recipes                               |                |
| drugsadder.cmd.info.recipes.barrel   | Information about a specific Barrel Recipe              |                |
| drugsadder.cmd.info.recipes.press    | Information about a specific Press Recipe               |                |
| drugsadder.cmd.info.recipes.table    | Information about a specific Table Recipe               |                |
| drugsadder.cmd.info.recipes.crafting | Information about a specific Crafting Recipe            |                |
| drugsadder.cmd.info.recipes.crafter  | Information about a specific Crafter Recipe             |                |
| drugsadder.cmd.info.recipes.furnace  | Information about a specific Furnace Recipe             |                |
|                                      |                                                         |                |
| **drugsadder.cmd.list**              | Lists all, Drugs, Recipes or CustomItems                |                |
| drugsadder.cmd.list.drugs            | List all Drugs                                          |                |
| *drugsadder.cmd.list.recipes*        |                                                         |                |
| drugsadder.cmd.list.customitems      | List all CustomItems                                    |                |
| drugsadder.cmd.list.plants           | List all Plants                                         |                |
|                                      |                                                         |                |
| **drugsadder.cmd.list.recipes**      | List all Recipes                                        |                |
| drugsadder.cmd.list.recipes.all      | List all Recipes                                        |                |
| drugsadder.cmd.list.recipes.barrel   | List all Barrel Recipes                                 |                |
| drugsadder.cmd.list.recipes.press    | List all Press Recipes                                  |                |
| drugsadder.cmd.list.recipes.table    | List all Table Recipes                                  |                |
| drugsadder.cmd.list.recipes.crafting | List all Crafting Recipes                               |                |
| drugsadder.cmd.list.recipes.crafter  | List all Crafter Recipes                                |                |
| drugsadder.cmd.list.recipes.furnace  | List all Furnace Recipes                                |                |
|                                      |                                                         |                |
| **drugsadder.cmd.player**            | Gives access to all Player Commands                     |                |
| drugsadder.cmd.player.set            | Set the addiction of a Player for a Drug                |                |
| drugsadder.cmd.player.clear          | Clear the addiction of a Player for a Drug or all Drugs |                |
| drugsadder.cmd.player.get            | Get the addiction of a Player for a Drug                |                |
| drugsadder.cmd.player.remove         | Remove the addiction of a Player for a Drug             |                |
| drugsadder.cmd.player.info           | Get the addiction of a Player for all Drugs             |                |
|                                      |                                                         |                |
| **drugsadder.cmd.reload**            | Reload the config                                       |                |
|                                      |                                                         |                |
| **drugsadder.cmd.give**              | Gives access to all Give Commands                       |                |
| drugsadder.cmd.give.drugs            | Give a Drug                                             |                |
| drugsadder.cmd.give.customitems      | Give a CustomItem                                       |                |
| drugsadder.cmd.give.plants           | Give a Plant                                            |                |
