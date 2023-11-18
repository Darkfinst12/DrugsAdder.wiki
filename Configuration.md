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
`<br>`
For the english language:

```yaml
language: en
```

Under the point ``loadDataAsync`` can be adjusted whether the data of the plugin should be loaded synchronously or
asynchronously.
`<br>`
The default value is:

```yaml
loadDataAsync: true
```

Under the point ``logCustomItemLoadInfo`` can be adjusted whether the information about the loading of CustomItems
should be displayed in the console.
`<br>`
The default value is:

```yaml
logCustomItemLoadInfo: true
```

Under the point ``logCustomItemLoadComplete`` can be adjusted whether the final information about the loading of
CustomItems should be displayed in the console.
`<br>`
The default value is:

```yaml
logCustomItemLoadComplete: true
```

Under the point ``logCustomItemLoadError`` can be adjusted whether the error messages when loading CustomItems should be
displayed in the console.
`<br>`
The default value is:

```yaml
logCustomItemLoadComplete: true
```

Under the point ``logRecipeLoadInfo`` can be adjusted whether the information about the loading of recipes should be
displayed in the console.
`<br>`
The default value is:

```yaml
logRecipeLoadInfo: true
```

Under the point ``logRecipeLoadComplete`` can be adjusted whether the final information about the loading of recipes
should be displayed in the console.
`<br>`
The default value is:

```yaml
logRecipeLoadComplete: true
```

Under the point ``logRecipeLoadError`` can be adjusted whether the error messages when loading recipes should be
displayed in the console.
`<br>`
The default value is:

```yaml
logRecipeLoadError: true
```

Under the point ``logDrugLoadInfo`` can be adjusted whether the information about the loading of drugs should be
displayed in the console.
`<br>`
The default value is:

```yaml
logDrugLoadInfo: true
```

Under the point ``logDrugLoadComplete`` can be adjusted whether the final information about the loading of drugs should
be displayed in the console.
`<br>`
The default value is:

```yaml
logDrugLoadComplete: true
```

Under the point ``logDrugLoadError`` can be adjusted whether the error messages when loading drugs should be displayed
in the console.
`<br>`
The default value is:

```yaml
logDrugLoadError: true
```

Under the point ``logSeedLoadInfo`` can be adjusted whether the information about the loading of the custom plants
should be displayed in the console.
`<br>`
The default value is:

```yaml
logSeedLoadInfo: true
```

Under the point ``logSeedLoadComplete`` can be adjusted whether the final information about the loading of the custom
plants should be displayed in the console.
`<br>`
The default value is:

```yaml
logSeedLoadComplete: true
```

Under the point ``logSeedLoadError`` can be adjusted whether the error messages when loading the custom plants should be
displayed in the console.
`<br>`
The default value is:

```yaml
logSeedLoadError: true
```

Under the point ``logGeneralInfo`` can be adjusted whether the general information should be displayed in the console.
`<br>`
The default value is:

```yaml
logGeneralInfo: true
```

Under the point ``returnBucket`` can be adjusted whether the bucket should be returned after crafting.
`<br>`
The default value is:

```yaml
returnBucket: true
```

Under the point ``returnBottle`` can be adjusted whether the bottle should be returned after crafting.
`<br>`
The default value is:

```yaml
returnBottle: true
```

![Labeled_Item](https://i.imgur.com/iqVe5Fz.png) ![Crafting_OG_Item](https://i.imgur.com/4OV8U3Z.png)

Under the point ``resetItemCrafting`` can be adjusted whether the items in the crafting table should be reset to their
original version.
`<br>`
The default value is:

```yaml
resetItemCrafting: true
```

Under the point ``resetItemSmelting`` can be adjusted whether the items in the furnace should be reset to their original
version.
`<br>`
The default value is:

```yaml
resetItemSmelting: true
```

![Labeled_Item](https://i.imgur.com/iqVe5Fz.png) ![Furnace_OG_Item](https://i.imgur.com/I5Kzq3T.png)

**For developers:**
`<br>`
Under the point ``debugLogg`` can be adjusted whether debug information should be displayed in the console.
`<br>`
The default value is:

```yaml
debugLogg: false
```

---

## CustomItems

Under the point ``customItems`` you can create own Items. Here is an example:

```yaml
  #Name of the Item – This is the ID of the Item, the NamespacedID is then drugsadder:ITEMNAME
  cocaine:
    #Displayname of the Item
    #You can also use color codes – Example: '<dark_red>This is a Name</dark_red>'
    #You can also use Unicode Characters – Example: '\uE000'
    #But note that if your Name is too long it will be cut off from Minecraft and you will not see the full Name
    name: '<white>Cocaine</white>'
    #Material of the Item – Only items from Minecraft are allowed here
    material: 'apple'
    #Lore of the Item – You can add as many lines as you want just add a '–' before the line
    #You can also use color codes – Example: '<dark_red>This is a Lore</dark_red>'
    #For more Information about color codes check the Wiki
    #You can also use Unicode Characters – Example: '\uE000'
    #But note that if your Lore is too long it will be cut off from Minecraft and you will not see the full Lore
    lore:
      - '<gray>Some nice clean Cocaine</gray>'
    #CustomModelData of the Item
    #Note the Model will be taken from the Users highest Resourcepack, wich contains the Model
    customModelData: 3
```

_DrugsAdder uses MiniMessage for text color and style. Here is a [link](https://webui.advntr.dev/) to create these_

---

## Recipes

Under the point ``recipes`` you can create own recipes. There are the following types of recipes:

* [Barrel](#Barrel)
* [Crafting](#Crafting)
* [Crafter](#Crafter)
* [Furnace](#Furnace)
* [Press](#Press)
* [Table](#Table)

### Barrel

Under the point ``barrel`` you can create barrel recipes. Here is an example:

```yaml
  #The Section for the Barrel Recipes adds here your Recipes
  barrel:
    #Name of the Recipe - This is the ID of the Recipe, the NamespacedID is then drugsadder:RECIPE_NAME
    dirty_cocaine:
      #Duration of the Recipe - In Minutes
      duration: 10
      #How long the Recipe is valid after the processing in Minutes
      processOverdueAcceptance: 5.5
      #The Materials of the Recipe - You can add three Materials
      #The position of the Material does not matter
      materials:
        1:
          #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
          #CustomItems can be configured in the CustomItems Section or use another Plugin that adds CustomItems and
          #is compatible with DrugsAdder. To check if a Plugin is compatible with DrugsAdder, check the Wiki
          itemStack: 'minecraft:coal'
          #The Amount of this Material that is required for this Recipe
          amount: 1
          #The MatchType of the Material - You can choose between ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA
          #You can also combine MatchTypes with a ',' - Example: "EXACT_NAME, EXACT_LORE"
          #For more Information about MatchTypes check the Wiki
          matchType: "ALL"
        2:
          itemStack: 'drugsadder:coca_leaf'
          amount: 4
          matchType: "ALL"
        #The Result of the Recipe - Before the '/' is the ItemStack and after the '/' is the Amount
      result: 'drugsadder:dirty_cocaine/1'
```

### Crafting

Under the point ``crafting`` you can create crafting recipes. Here is an example:

```yaml
    #Name of the Recipe - This is the ID of the Recipe, the NamespacedID is then drugsadder:RECIPE_NAME
    dirty_cocaine:
      #Whether the Recipe is Shaped or not
      isShaped: true
      #The Shape of the Recipe - You musst add three Lines and three Characters per Line
      shape:
        - 'XVX'
        - 'XVX'
        - 'XVX'
      #The Materials of the Recipe - You can add nine Materials
      #The position of the Material does not matter, but the Section must be in the Shape
      materials:
        #The Shape Key
        X:
          #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
          #CustomItems can be configured in the CustomItems Section or use another Plugin that adds CustomItems and
          #is compatible with DrugsAdder. To check if a Plugin is compatible with DrugsAdder, check the Wiki
          itemStack: 'minecraft:coal'
          #The Amount of this Material that is required for this Recipe
          amount: 1
          #An MatchType is not needed
          #All Items in a CraftingBench will be reverted to their clean Version
          #That means if a Lore or a Name is added by a Player to the Item, it will be removed
          #For more Information check the Wiki
          #You can disable this Option, just set resetItemCrafting to false
        V:
          itemStack: 'drugsadder:coca_leaf'
          amount: 4
          matchType: "ALL"
      #The Result of the Recipe - Before the '/' is the ItemStack and after the '/' is the Amount
      result: 'drugsadder:dirty_cocaine/3'
```

### Crafter

Under the point ``crafter`` you can create crafter recipes. Here is an example:

```yaml
    #Name of the Recipe - This is the ID of the Recipe, the NamespacedID is then drugsadder:RECIPE_NAME
    dirty_cocaine:
      #Whether the Recipe is Shaped or not
      isShaped: true
      #The Shape of the Recipe - You musst add five Lines and five Characters per Line
      shape:
        - 'OXVXO'
        - 'OXVXO'
        - '0XVX0'
        - '0XVX0'
        - '0XVX0'
      #The time it takes to process the Recipe in Seconds
      processingTime: 10.0
      #The amount of Players that are required for the Recipe
      requiredPlayers: 1
      #The Materials of the Recipe - You can add 25 Materials
      #The position of the Material does not matter, but the Section must be in the Shape
      materials:
        #The Shape Key
        X:
          #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
          #CustomItems can be configured in the CustomItems Section or use another Plugin that adds CustomItems and
          #is compatible with DrugsAdder. To check if a Plugin is compatible with DrugsAdder, check the Wiki
          itemStack: 'minecraft:coal'
          #The Amount of this Material that is required for this Recipe
          amount: 1
          #The MatchType of the Material - You can choose between ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA
          #You can also combine MatchTypes with a ',' - Example: "EXACT_NAME, EXACT_LORE"
          #For more Information about MatchTypes check the Wiki
          matchType: "ALL"
        V:
          itemStack: 'drugsadder:coca_leaf'
          amount: 4
          matchType: "ALL"
        #The Result of the Recipe - Before the '/' is the ItemStack and after the '/' is the Amount
      result: 'drugsadder:dirty_cocaine/5'
```

### Furnace

Under the point ``furnace`` you can create furnace recipes. Here is an example:

```yaml
    #Name of the Recipe - This is the ID of the Recipe, the NamespacedID is then drugsadder:RECIPE_NAME
    cocaine:
      #The Type of the Recipe - You can choose between FURNACE, BLASTING and SMOKING
      recipeType: "BLASTING"
      #The Duration of the Recipe - In Seconds
      cookingTime: 100
      #The Experience you receive for the Recipe
      exp: 0
      #The Materials of the Recipe - You can only add one Material
      material:
        #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
        #CustomItems can be configured in the CustomItems Section or use another Plugin that adds CustomItems and
        #is compatible with DrugsAdder. To check if a Plugin is compatible with DrugsAdder, check the Wiki
        itemStack: 'drugsadder:dirty_cocaine'
        #The Amount is always 1
        #An MatchType is not needed
        #All Items in a Furnace (smelting slot) will be reverted to their clean Version
        #That means if a Lore or a Name is added by a Player to the Item, it will be removed
        #For more Information check the Wiki
        #You can disable this Option, just set resetItemSmelting to false
      #The Result of the Recipe - Before the '/' is the ItemStack and after the '/' is the Amount
      result: 'drugsadder:cocaine/1'
```

### Press

Under the point ``press`` you can create press recipes. Here is an example:

```yaml
    #Name of the Recipe - This is the ID of the Recipe, the NamespacedID is then drugsadder:RECIPE_NAME
    cocaine_pills:
      #The Duration of the Recipe - In Seconds
      duration: 5.0
      #The Mold of the Recipe - Just use a valid NamespacedID of an Item
      mold: 'drugsadder:pill_mold'
      #If the Mold should be returned after the pressing
      returnMold: true
      #The Materials of the Recipe - You can add as many as you want
      #The position of the Material does not matter
      #It is not recommended to use more than three Materials
      materials:
        1:
          #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
          #CustomItems can be configured in the CustomItems Section or use another Plugin that adds CustomItems and
          #is compatible with DrugsAdder. To check if a Plugin is compatible with DrugsAdder, check the Wiki
          itemStack: 'drugsadder:cocaine'
          #The Amount of this Material that is required for this Recipe
          amount: 5
          #The MatchType of the Material - You can choose between ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA
          #You can also combine MatchTypes with a ',' - Example: "EXACT_NAME, EXACT_LORE"
          #For more Information about MatchTypes check the Wiki
          matchType: "ALL"
      #The Result of the Recipe - Before the '/' is the ItemStack and after the '/' is the Amount
      result: 'drugsadder:cocaine_pill/6'
```

### Table

Under the point ``table`` you can create table recipes. Here is an example:

```yaml
  table:
    #Name of the Recipe - This is the ID of the Recipe, the NamespacedID is then drugsadder:RECIPE_NAME
    heroin:
      #You can create the recipe with up to two Materials
      #The filter for the first Material
      filterOne: 'minecraft:paper/1'
      #If the filter should be consumed when the Recipe is processed
      consumeFilterOne: true
      #The fuel for the first Material
      fuelOne: 'minecraft:coal/1'
      #The time it takes to process the first Material in Seconds
      processingTimeOne: 20.0
      #The filter for the second Material
      filterTwo: 'minecraft:paper/1'
      #If the filter should be consumed when the Recipe is processed
      consumeFilterTwo: true
      #The fuel for the second Material
      fuelTwo: 'minecraft:coal/1'
      #The time it takes to process the second Material in Seconds
      processingTimeTwo: 20.0
      #The position of the Material does matter
      #1 = one, 2 = two
      materials:
        1:
          #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
          itemStack: 'drugsadder:red_pill'
          #The Amount of this Material that is required for this Recipe
          amount: 1
          #The MatchType of the Material - You can choose between ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA
          #You can also combine MatchTypes with a ',' - Example: "EXACT_NAME, EXACT_LORE"
          #For more Information about MatchTypes check the Wiki
          matchType: "ALL"
        2:
          itemStack: 'drugsadder:blue_pill'
          amount: 1
          matchType: "ALL"
      #The Result of the Recipe - Before the '/' is the ItemStack and after the '/' is the Amount
      result: 'drugsadder:heroin_syringe/1'
```

---

## Drugs

Under the point ``drugs`` you can create own drugs. Here is an example:

```yaml
  #Name of the Drug - This is the ID of the Drug, the NamespacedID is then drugsadder:DRUG_NAME
  cocaine:
    #Which Item is used for the Drug - Just use a valid NamespacedID of an Item it can be a CustomItem
    #Note that the Item must be a consumable Item
    itemStack: 'drugsadder:cocaine'
    #The MatchType of the Material - You can choose between ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA
    #You can also combine MatchTypes with a ',' - Example: "EXACT_NAME,EXACT_LORE"
    #For more Information about MatchTypes check the Wiki
    #The MatchType will be used to check if the Item is a Drug on consume of an Item
    matchType: "ALL"
    #Here you can configure if a Drug is addictive or not
    #If you want to disable the addiction just set addictionAble to false
    addictionSettings:
      #Is the Drug addictive
      addictionAble: true
      #The addictionPoints that are added to the player when the Drug is consumed
      addictionPoints: 10
      #How much of this Drug can be consumed before the player overdoses
      #For the timespan of the overdose check the overdoseTime
      overdose: 3
      #The timespan in wich the player overdoses, if the drug is consumed to often
      #example: 600 means 10 Minutes, in thies 10 minutes the player can consume three times the Drug without overdosing
      overdoseTime: 120
      #The time it takes to reduce the addictionPoints in minutes
      reductionTime: 10
      #The amount of addictionPoints that is reduced when the reductionTime is over
      reductionAmount: 1
      #If the reduction should only be made if the player is online
      reductionOnlyOnline: true
      #Which effects you get when you are addicted to the Drug and consume it
      #Just add a value of addictionPoints and then a List of effects
      #The effects will be chosen by the players addictionPoints if it is not in the list it will be the closest value
      #The effects are Minecraft PotionEffects - You can add as many as you want
      #Example: 15: - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
      #This means if the player has 15 addictionPoints he will get the effect
      #If the player has 16 addictionPoints he will also get the effect
      consummation:
        15:
          - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
        30:
          - 'PotionEffect{type=WEAKNESS, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
      #Which effects you get when the player is in deprivation
      #Just add a value of addictionPoints and then a List of effects
      #The effects will be chosen by the players addictionPoints if it is not in the list it will be the closest value
      #The effects are Minecraft PotionEffects - You can add as many as you want
      #Example: 15: - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
      #This means if the player has 15 addictionPoints he will get the effect
      #If the player has 16 addictionPoints he will also get the effect
      deprivation:
        15:
          - 'PotionEffect{type=WEAKNESS, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
        30:
          - 'PotionEffect{type=WEAKNESS, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
          - 'PotionEffect{type=SLOW, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
    #The Effects of the Drug - The effects are Minecraft PotionEffects - You can add as many as you want
    effects:
      - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
    #The Commands that are executed when the Drug is consumed - You can add as many as you want
    #You can use the following Placeholders: %player%, %drug%
    #You can also use Unicode Characters in your Command lines - Example: '\uE000'
    #ServerCommands means that the Command will be executed by the Server
    serverCommands:
      - 'say %player% has %drug% consumed!'
    #PlayerCommands means that the Command will be executed by the Player
    #Note that the Player must have the Permission to execute the Command
    playerCommands:
      - 'say I have %drug% consumed!'
    #The Message that is sent to the Player when the Drug is consumed
    #You can use the following Placeholders: %player%, %drug%
    consumeMessage: 'You have %drug% consumed'
    #The Title that is sent to the Player when the Drug is consumed
    #You can use the following Placeholders: %player%, %drug%
    consumeTitle: 'You have %drug% consumed'
```

Note:

If you use an ItemsAdder item that has an event cooldown, the cooldown will be ignored. This doesn't affect durabilty
from the custom item.

---

## Plants

Under the point ``seeds`` you can create own plants (seeds). Here is an example:

```yaml
  #Name of the Seed - This is the ID of the Seed you can use any namespacedID that is a supported Plant
  #For Plants check the Wiki
  "drugsadder:coca_seeds":
    #If the Plant should be destroyed when it is harvested
    destroyOnHarvest: true
    #The time it takes to grow the Plant in Seconds
    growTime: 60
    #The MatchType of the Material - You can choose between ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA
    #You can also combine MatchTypes with a ',' - Example: "EXACT_NAME, EXACT_LORE"
    #For more Information about MatchTypes check the Wiki
    matchType: "ALL"
    #The Tools that are allowed to harvest the Plant - You can add as many as you want
    #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
    #The Number represents the damage the Item takes when it is used to harvest the Plant
    #Be reminded that the Item will be destroyed when the damage is higher than the maxDamage of the Item
    #Also only Items that are damageable will receive damage
    #If you want to disable the damage just set the damage to 0
    allowedTools:
      "minecraft:air": 0
      "minecraft:diamond_hoe": 1
    #The Drops of the Plant - You can add as many as you want
    #The order of the Drops does not matter
    drops:
      1:
        #The Material of the ItemStack - Just use a valid NamespacedID of an Item it can be a CustomItem
        itemStack: 'drugsadder:coca_leaf'
        #The Amount of this Material that is dropped
        amount: 1
        #The Probability of the Drop - The Probability is in Percent - 100 means 100%
        #The Probability must be between 0 and 100 - If the Probability is 0, the Drop will not be dropped.
        #The Probability can have 3 decimal places - Example: 50.333
        probability: 100
      2:
        itemStack: 'drugsadder:coca_seeds'
        amount: 1
        probability: 10
```

You can use the following list of plants and seeds:

* All seeds
* All flowers
* All saplings
* All bushes
* All corals
* All mushrooms

---

## Texture change

Change the textures only if you know what you are doing. If not, it can lead to errors.

### Table change

If you want to change the texture of the table, you have to change it in the TexturePack.
`<br>`
Note that you need to change the following settings in the config:

Under the point ``tableTitleArray`` you can change the position of the title.

The first two values are responsible for the displacement of the Unicode character, which displays the image of the
table and the other two for the displacement of the actual title.
The first value is a multiplier and the second is a subtractor.
The third value is again a multiplier and the fourth is an addition value.
For an exact explanation of how the values are used, just look at the JavaDocs or the source Code.
`<br>`
The default value is:

```yaml
tableTitleArray: "0,8,20,-2"
```

To test your changes, you can use the command in the console ``drugsadder tableArray v1 v2 v3 v4``.
`<br>`
If you want to test it at a specif state use ``drugsadder tableArray v1 v2 v3 v4 state``  in the console.
`<br>`
Note that you need to open a table to see the changes.

Under the point ``tableStates`` you can change which Unicode character is used for which state of the table.
It needs to be always from 0 to 20, otherwise it will not work properly.
`<br>`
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
`<br>`
The Textures are defined under `assets/minecraft/textures/font/`

### Crafter change

If you want to change the texture of the crafter, you have to change it in the TexturePack.
`<br>`
Note that you need to change the following settings in the config:

Under the point ``crafterTitleArray`` you can change the position of the title.

The first two values are responsible for the displacement of the Unicode character, which displays the image of the
crafter and the other two for the displacement of the actual title.
The first value is a multiplier and the second is a subtractor.
The third value is again a multiplier and the fourth is an addition value.
For an exact explanation of how the values are used, just look at the JavaDocs or the source Code.
`<br>`
The default value is:

```yaml
crafterTitleArray: "0,8,25,5"
```

To test your changes, you can use the command in the console ``drugsadder crafterArray v1 v2 v3 v4``.
`<br>`
If you want to test it at a specif state use ``drugsadder crafterArray v1 v2 v3 v4 state`` in the console.
`<br>`
Note that you need to open a crafter to see the changes.

Under the point ``crafterStates`` you can change which Unicode character is used for which state of the crafter.
It needs to be always from 0 to 7, otherwise it will not work properly.
`<br>`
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
`<br>`
The Textures are defined under `assets/minecraft/textures/font/`

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.
