Permission-Gruppen steht in **Bold** geschrieben, darunter liegende Permissions sind in der Gruppe enthalten, ist diese
in *Italic* geschrieben so ist es eine eigene Gruppe die enthalten ist.

Die Gruppe `drugsadder.user` ist die Standard Gruppe und wird an alle Spieler vergeben. Einzelne Permissions können
entzogen werden. Abhängig vom Permission Plugin ist dies möglich durch:

* Setzen der Permission auf false: `drugsadder.barrel.create: false`
* Oder durch den prefix '**-**' : `-drugsadder.barrel.create`

| Permission                           | Beschreibung                                                   | Info            |
|--------------------------------------|----------------------------------------------------------------|-----------------|
| **drugsadder.user**                  | Zugriff auf alles nötige um Drogen machen zu können            | Standartgruppe  |
| *drugsadder.barrel*                  |                                                                |                 |
| *drugsadder.crafter*                 |                                                                |                 |
| *drugsadder.press*                   |                                                                |                 |
| *drugsadder.plant*                   |                                                                |                 |
| *drugsadder.table*                   |                                                                |                 |
|                                      |                                                                |                 |
| **drugsadder.***                     | Zugriff auf alle Rechte, inkl. Umgehungen und Überschreibungen |                 |
| *drugsadder.admin*                   |                                                                |                 |
| *drugsadder.cmd*                     |                                                                |                 |
| *drugsadder.user*                    |                                                                |                 |
|                                      |                                                                |                 |
| **drugsadder.admin**                 |                                                                | Standard für OP |
| *drugsadder.cmd*                     |                                                                |                 |
| *drugsadder.user*                    |                                                                |                 |
|                                      |                                                                |                 |
| **drugsadder.crafter**               | Erlaubt Crafter zu erstellen und zu verwenden                  |                 |
| drugsadder.crafter.create            | Crafter zu erstellen                                           |                 |
| drugsadder.crafter.open              | Crafter zu öffen                                               |                 |
|                                      |                                                                |                 |
| **drugsadder.barrel**                | Erlaubt Fässer zu erstellen und zu verwenden                   |                 |
| drugsadder.barrel.create             | Fässer zu erstellen                                            |                 |
| drugsadder.barrel.open               | Fässer zu öffen                                                |                 |
|                                      |                                                                |                 |
| **drugsadder.press**                 | Erlaubt Pressen zu erstellen und zu verwenden                  |                 |
| drugsadder.press.create              | Erlaubt Pressen zu erstellen                                   |                 |
| drugsadder.press.use                 | Erlaubt Pressen zu benutzen                                    |                 |
|                                      |                                                                |                 |
| **drugsadder.table**                 | Erlaubt Labortische zu erstellen und zu verwenden              |                 |
| drugsadder.table.create              | Erlaubt Labortische zu erstellen                               |                 |
| drugsadder.table.open                | Erlaubt Labortische zu öffen                                   |                 |
|                                      |                                                                |                 |
| **drugsadder.plant**                 | Erlaubt Pflanzen zu pflanzen und zu ernten                     |                 |
| drugsadder.plant.create              | Erlaubt Pflanzen zu pflanzen                                   |                 |
| drugsadder.plant.harvest             | Erlaubt Pflanzen zu ernten                                     |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd**                   | Zugriff auf alles im Command                                   |                 |
| *drugsadder.cmd.reload*              | Reloaden des Plugins                                           |                 |
| *drugsadder.cmd.info*                |                                                                |                 |
| *drugsadder.cmd.list*                |                                                                |                 |
| *drugsadder.cmd.player*              |                                                                |                 |
| *drugsadder.cmd.give*                |                                                                |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.info**              | Infos über Drogen, Rezepte und Spieler zu erhalten             |                 |
| drugsadder.cmd.info.drugs            | Infos über eine Droge                                          |                 |
| *drugsadder.cmd.info.recipes*        |                                                                |                 |
| drugsadder.cmd.info.customitems      | Infos über ein CustomItem                                      |                 |
| drugsadder.cmd.info.plants           | Infos über eine Pflanze                                        |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.info.recipes**      | Infos über Rezepte                                             |                 |
| drugsadder.cmd.info.recipes.all      | Infos über ein Rezepte                                         |                 |
| drugsadder.cmd.info.recipes.barrel   | Infos über ein Fass rezepte                                    |                 |
| drugsadder.cmd.info.recipes.press    | Infos über ein Press rezepte                                   |                 |
| drugsadder.cmd.info.recipes.table    | Infos über ein Labortischrezepte                               |                 |
| drugsadder.cmd.info.recipes.crafting | Infos über ein Crafting rezepte                                |                 |
| drugsadder.cmd.info.recipes.crafter  | Infos über ein Crafter rezepte                                 |                 |
| drugsadder.cmd.info.recipes.furnace  | Infos über ein Offen rezepte                                   |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.list**              | Listet alle Drogen, Rezepte oder CustomItems auf               |                 |
| drugsadder.cmd.list.drugs            | Listet alle Drogen                                             |                 |
| *drugsadder.cmd.list.recipes*        |                                                                |                 |
| drugsadder.cmd.list.customitems      | Listet alle CustomItems                                        |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.list.recipes**      | Listet Alle Rezepte                                            |                 |
| drugsadder.cmd.list.recipes.all      | Listet alle Rezepte                                            |                 |
| drugsadder.cmd.list.recipes.barrel   | Listet alle Fass rezepte                                       |                 |
| drugsadder.cmd.list.recipes.press    | Listet alle Press rezepte                                      |                 |
| drugsadder.cmd.list.recipes.table    | Listet alle Labortischrezepte                                  |                 |
| drugsadder.cmd.list.recipes.crafting | Listet alle Crafting rezepte                                   |                 |
| drugsadder.cmd.list.recipes.crafter  | Listet alle Crafter rezepte                                    |                 |
| drugsadder.cmd.list.recipes.furnace  | Listet alle Offen Rezepte                                      |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.player**            | Setzt die Werte eines Spielers                                 |                 |
| drugsadder.cmd.player.set            | Setzt den Wert                                                 |                 |
| drugsadder.cmd.player.clear          | Setzt den Wert zurück                                          |                 |
| drugsadder.cmd.player.get            | Erhalte den Wert eines Spielers für eine Droge                 |                 |
| drugsadder.cmd.player.remove         | Entfernt die Abhängigkeit für eine Droge                       |                 |
| drugsadder.cmd.player.info           | Erhalte alle Abhängigkeiten eines Spielers für alle Drogen     |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.reload**            | Läd die Config neu                                             |                 |
|                                      |                                                                |                 |
| **drugsadder.cmd.give**              | Zugriff auf den geben Command                                  |                 |
| drugsadder.cmd.give.drugs            | Gib dir eine Droge                                             |                 |
| drugsadder.cmd.give.customitems      | Gib dir ein CustomItem                                         |                 |
| drugsadder.cmd.give.plants           | Gib dir eine Pflanze                                           |                 |
