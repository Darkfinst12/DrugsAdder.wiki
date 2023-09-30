Die Config.yml contains:

* [Settings](#Settings)
* [CustomItems](#CustomItems)
* [Recipes](#Recipes)
    * [Barrel](#Barrel)
    * [Crafting](#Crafting)
    * [Furnace](#Furnace)
    * [Press](#Press)
    * [Table](#Table)
* [Drugs](#Drugs)
* [Plants](#Plants)
* [Texture change](#Texture-change)
    * [Table](#Table-change)
    * [Crafter](#Crafter-change)

It can be freely edited at will. The changes will be applied after the command 'drugsadder reload' or after a server
restart.

All parts of the config are commented. The comments contain descriptions and samples.

The already existing Recipes, Drugs, Plants and Settings are also examples, to created e.g. a new recipe.

## Settings

Under the point ``language`` the language of the plugin can be changed. Here the specified name of the file is,
which can be found in the folder `languages/`.
<br>
For the english language:

```yaml
language: en
```

Under the point ``loadDataAsync`` can be adjusted whether the data of the plugin should be loaded synchronously or
asynchronously.
<br>
The default value is:

```yaml
loadDataAsync: true
```

Under the point ``logCustomItemLoadInfo`` can be adjusted whether the information about the loading of CustomItems
should be displayed in the console.
<br>
The default value is:

```yaml
logCustomItemLoadInfo: true
```

Under the point ``logCustomItemLoadComplete`` can be adjusted whether the final information about the loading of
CustomItems should be displayed in the console.
<br>
The default value is:

```yaml
logCustomItemLoadComplete: true
```

Under the point ``logCustomItemLoadError`` can be adjusted whether the error messages when loading CustomItems should be
displayed in the console.
<br>
The default value is:

```yaml
logCustomItemLoadComplete: true
```

Under the point ``logRecipeLoadInfo`` can be adjusted whether the information about the loading of recipes should be
displayed in the console.
<br>
The default value is:

```yaml
logRecipeLoadInfo: true
```

Under the point ``logRecipeLoadComplete`` can be adjusted whether the final information about the loading of recipes
should be displayed in the console.
<br>
The default value is:

```yaml
logRecipeLoadComplete: true
```

Under the point ``logRecipeLoadError`` can be adjusted whether the error messages when loading recipes should be
displayed in the console.
<br>
The default value is:

```yaml
logRecipeLoadError: true
```

Under the point ``logDrugLoadInfo`` can be adjusted whether the information about the loading of drugs should be
displayed in the console.
<br>
The default value is:

```yaml
logDrugLoadInfo: true
```

Under the point ``logDrugLoadComplete`` can be adjusted whether the final information about the loading of drugs should
be displayed in the console.
<br>
The default value is:

```yaml
logDrugLoadComplete: true
```

Under the point ``logDrugLoadError`` can be adjusted whether the error messages when loading drugs should be displayed
in the console.
<br>
The default value is:

```yaml
logDrugLoadError: true
```

Under the point ``logSeedLoadInfo`` can be adjusted whether the information about the loading of the custom plants
should be displayed in the console.
<br>
The default value is:

```yaml
logSeedLoadInfo: true
```

Under the point ``logSeedLoadComplete`` can be adjusted whether the final information about the loading of the custom
plants should be displayed in the console.
<br>
The default value is:

```yaml
logSeedLoadComplete: true
```

Under the point ``logSeedLoadError`` can be adjusted whether the error messages when loading the custom plants should be
displayed in the console.
<br>
The default value is:

```yaml
logSeedLoadError: true
```

Under the point ``logGeneralInfo`` can be adjusted whether the general information should be displayed in the console.
<br>
The default value is:

```yaml
logGeneralInfo: true
```

Under the point ``returnBucket`` can be adjusted whether the bucket should be returned after crafting.
<br>
The default value is:

```yaml
returnBucket: true
```

Under the point ``returnBottle`` can be adjusted whether the bottle should be returned after crafting.
<br>
The default value is:

```yaml
returnBottle: true
```

Under the point ``resetItemCrafting`` can be adjusted whether the items in the crafting table should be reset to their
original version.
<br>
The default value is:

```yaml
resetItemCrafting: true
```

Under the point ``resetItemSmelting`` can be adjusted whether the items in the furnace should be reset to their original
version.
<br>
The default value is:

```yaml
resetItemSmelting: true
```

**For developers:**
<br>
Under the point ``debugLogg`` can be adjusted whether debug information should be displayed in the console.
<br>
The default value is:

```yaml
debugLogg: false
```

***

## CustomItems

Under the point ``customItems`` you can create own Items. Here is an example:

```yaml

```

***

## Recipes

Under the point ``recipes`` you can create own recipes. There are the following types of recipes:

### Barrel

Under the point ``barrel`` you can create barrel recipes. Here is an example:

```yaml

```

### Crafting

Under the point ``crafting`` you can create crafting recipes. Here is an example:

```yaml

```

### Crafter

Under the point ``crafter`` you can create crafter recipes. Here is an example:

```yaml

```

### Furnace

Under the point ``furnace`` you can create furnace recipes. Here is an example:

```yaml

```

### Press

Under the point ``press`` you can create press recipes. Here is an example:

```yaml

```

### Table

Under the point ``table`` you can create table recipes. Here is an example:

```yaml

```

***

## Drugs

Under the point ``drugs`` you can create own drugs. Here is an example:

```yaml

```

***

## Plants

Under the point ``seeds`` you can create own plants (seeds). Here is an example:

```yaml

```

You can use the following list of plants and seeds:

* All seeds
* All flowers
* All saplings
* All bushes
* All corals
* All mushrooms

***

## Texture change

Change the textures only if you know what you are doing. If not, it can lead to errors.

### Table change

If you want to change the texture of the table, you have to change it in the TexturePack.
<br>
Note that you need to change the following settings in the config:

Under the point ``tableTitleArray`` you can change the position of the title.

The first two values are responsible for the displacement of the Unicode character, which displays the image of the
table and the other two for the displacement of the actual title.
The first value is a multiplier and the second is a subtractor.
The third value is again a multiplier and the fourth is an addition value.
For an exact explanation of how the values are used, just look at the JavaDocs or the source Code.
<br>
The default value is:

```yaml
tableTitleArray: "0,8,10,-10"
```

To test your changes, you can use the command in the console ``drugsadder tableArray v1 v2 v3 v4``.
<br>
If you want to test it at a specif state use ``drugsadder tableArray v1 v2 v3 v4 state``  in the console.
<br>
Note that you need to open a table to see the changes.

Under the point ``tableStates`` you can change which Unicode character is used for which state of the table.
It needs to be always from 0 to 20, otherwise it will not work properly.
<br>
The default value is:

```yaml
tableStates:
  0: "\uF000"
  1: "\uF001"
  2: "\uF002"
  3: "\uF003"
  4: "\uF004"
  5: "\uF005"
  6: "\uF006"
  7: "\uF007"
  8: "\uF008"
  9: "\uF009"
  10: "\uF00A"
  11: "\uF00B"
  12: "\uF00C"
  13: "\uF00D"
  14: "\uF00E"
  16: "\uF00F"
  17: "\uF011"
  18: "\uF012"
  19: "\uF013"
  20: "\uF014"
```

The Unicode characters are defined in the TexturePack under `assets/minecraft/font/default.json`
<br>
The Textures are defined under `assets/minecraft/textures/font/`

### Crafter change

If you want to change the texture of the crafter, you have to change it in the TexturePack.
<br>
Note that you need to change the following settings in the config:

Under the point ``crafterTitleArray`` you can change the position of the title.

The first two values are responsible for the displacement of the Unicode character, which displays the image of the
crafter and the other two for the displacement of the actual title.
The first value is a multiplier and the second is a subtractor.
The third value is again a multiplier and the fourth is an addition value.
For an exact explanation of how the values are used, just look at the JavaDocs or the source Code.
<br>
The default value is:

```yaml
crafterTitleArray: "0,8,10,-10"
```

To test your changes, you can use the command in the console ``drugsadder crafterArray v1 v2 v3 v4``.
<br>
If you want to test it at a specif state use ``drugsadder crafterArray v1 v2 v3 v4 state`` in the console.
<br>
Note that you need to open a crafter to see the changes.

Under the point ``crafterStates`` you can change which Unicode character is used for which state of the crafter.
It needs to be always from 0 to 7, otherwise it will not work properly.
<br>
The default value is:

```yaml
crafterStates:
  0: "\uF020"
  1: "\uF021"
  2: "\uF022"
  3: "\uF023"
  4: "\uF024"
  5: "\uF025"
  6: "\uF026"
  7: "\uF027"
```

The Unicode characters are defined in the TexturePack under `assets/minecraft/font/default.json`
<br>
The Textures are defined under `assets/minecraft/textures/font/`

