There is only one command and that is `/drugsadder` or its alias `/da`.
The command is designed for managers and administrators of the server.

* [Give](#give)
    * [CustomItems](#customitems)
    * [Plants](#plants)
    * [Drugs](#drugs)
* [Info](#info)
    * [Plugin](#plugin)
    * [CustomItems](#customitems-1)
    * [Plants](#plants-1)
    * [Drugs](#drugs-1)
    * [Recipes](#recipes)
* [List](#list)
    * [CustomItems](#customitems-2)
    * [Plants](#plants-2)
    * [Drugs](#drugs-2)
    * [Recipes](#recipes-1)
* [Player](#player)
    * [Set](#set)
    * [Get](#get)
    * [Clear](#clear)
    * [Remove](#remove)
* [Reload](#reload)

---

# Give

The give argument allows you to get custom items, plants and drugs.

## CustomItems

To get a custom item, you have to execute the command `/drugsadder give customItem [CustomItem ID]`.
<br>
Permission: `drugsadder.cmd.give.customItems`

## Plants

To get a plant (the seed to plant it), you have to execute the command `/drugsadder give plant [Plant ID]`.
<br>
Permission: `drugsadder.cmd.give.plants`

## Drugs

To get a drug, you have to execute the command `/drugsadder give drugs [Drug ID]`.
<br>
Permission: `drugsadder.cmd.give.drugs`

---

# Info

The info argument allows you to get information about the plugin, customItems, plants, drugs, players and recipes.

## Plugin

To get information about the plugin, you have to execute the command `/drugsadder info plugin`.
<br>
Permission: `drugsadder.cmd.info.plugin`

## CustomItems

To get information about a custom item, you have to execute the command `/drugsadder info customItems [CustomItem ID]`.
<br>
Permission: `drugsadder.cmd.info.customItems`

## Plants

To get information about a plant, you have to execute the command `/drugsadder info plant [Plant ID]`.
<br>
Permission: `drugsadder.cmd.info.plants`

## Drugs

To get information about a drug, you have to execute the command `/drugsadder info drugs [Drug ID]`.
<br>
Permission: `drugsadder.cmd.info.drugs`

## Recipes

To get information about a recipe, you have to execute the command `/drugsadder info recipes [Recipe Type] [Recipe ID]`.
<br>
There are the following recipe types:

* all
* crafter
* crafting
* barrel
* oven
* press
* table

Therefore, the Permission is `drugsadder.cmd.info.recipes.[Recipe Type]`.

---

# List

The list argument allows you to get a list of custom items, plants, drugs and recipes.

## CustomItems

To get a list of custom items, you have to execute the command `/drugsadder list customItems`.
<br>
Permission: `drugsadder.cmd.list.customItems`

## Plants

To get a list of plants, you have to execute the command `/drugsadder list plants`.
<br>
Permission: `drugsadder.cmd.list.plants`

## Drugs

To get a list of drugs, you have to execute the command `/drugsadder list drugs`.
<br>
Permission: `drugsadder.cmd.list.drugs`

## Recipes

To get a list of recipes, you have to execute the command `/drugsadder list recipes`.
<br>
There are the following recipe types:

* all
* crafter
* crafting
* barrel
* oven
* press
* table

Therefore, the Permission is `drugsadder.cmd.list.recipes.[Recipe Type]`.

---

# Player

The player argument allows you to set, get, clear and remove the drugs of a player.

## Set

To set the drugs of a player, you have to execute the command `/drugsadder player [Player Name] set [Drug ID] [Value]`.
<br>
Permission: `drugsadder.cmd.player.set`

## Get

To get the drugs of a player, you have to execute the command `/drugsadder player [Player Name] get [Drug ID]`.
<br>
Permission: `drugsadder.cmd.player.get`

## Clear

To clear the drugs of a player, you have to execute the command `/drugsadder player [Player Name] clear`.
<br>
Permission: `drugsadder.cmd.player.clear`

## Remove

To remove the drugs of a player, you have to execute the command `/drugsadder player [Player Name] remove [Drug ID]`.
<br>
Permission: `drugsadder.cmd.player.remove`

---

# Reload

The reload argument allows you to reload the plugin.
This is useful if you have changed something in the configuration
or language file and want to apply the changes, without restarting the server.
<br>
To reload the plugin, you have to execute the command `/drugsadder reload`.
<br>
Permission: `drugsadder.cmd.reload`