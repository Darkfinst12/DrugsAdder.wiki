Die Config.yml enthält:

* Einstellungen
* Eigene Items
* Rezepte
* Drogen
* Pflanzen

# Wichtig

**Im Ordner configs/de/ gibt es eine deutsche config. Beim ersten Benutzen sollte die generierte config mit der
deutschen ersetzt werden, damit alle Funktionen für die Sprache richtig funktionieren.**

***


Die config kann frei editiert und nach Belieben angepasst werden. Die Änderungen werden nach Ausführen des Befehls '
drugsadder reload' oder nach eines Serverrestart übernommen.

Alle Teile der Config sind kommentiert. Die Kommentare enthalten Erklärungen und Beispiele.

Die bereits vorhandenen Rezepte, Drogen, Pflanzen und Einstellungen sind gleichzeitig Beispiele, um z.B. eigene Rezepte
zu erstellen.

## **Einstellungen**

Unter dem Punkt ``language`` kann die Sprach des Plugins verändert werden. Hierbei ist der angegebene Name der Datei,
welche im Ordner `languages/` zu finden ist.
<br>
Für die deutsche Sprache:

```yaml
language: de
```

Unter dem Punkt ``loadDataAsync`` kann angepasst werden, ob die Daten des Plugins Synchron oder Asynchron geladen werden
sollen.
<br>
Der Standardwert ist:

```yaml
loadDataAsync: true
```

Unter dem Punkt ``logCustomItemLoadInfo`` kann angepasst werden, ob die Informationen über das Laden von CustomItems in
der Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logCustomItemLoadInfo: true
```

Unter dem Punkt ``logCustomItemLoadComplete`` kann angepasst werden, ob die abschließende Information über das Laden von
CustomItems in der Konsole angezeigt werden soll.
<br>
Der Standardwert ist:

```yaml
logCustomItemLoadComplete: true
```

Unter dem Punkt ``logCustomItemLoadError`` kann angepasst werden, ob die Fehlermeldungen beim Laden von CustomItems in
der Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logCustomItemLoadComplete: true
```

Unter dem Punkt ``logRecipeLoadInfo`` kann angepasst werden, ob die Informationen über das Laden von Rezepten in der
Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logRecipeLoadInfo: true
```

Unter dem Punkt ``logRecipeLoadComplete`` kann angepasst werden, ob die abschließende Information über das Laden von
Rezepten in der Konsole angezeigt werden soll.
<br>
Der Standardwert ist:

```yaml
logRecipeLoadComplete: true
```

Unter dem Punkt ``logRecipeLoadError`` kann angepasst werden, ob die Fehlermeldungen beim Laden von Rezepten in der
Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logRecipeLoadError: true
```

Unter dem Punkt ``logDrugLoadInfo`` kann angepasst werden, ob die Informationen über das Laden von Drogen in der Konsole
angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logDrugLoadInfo: true
```

Unter dem Punkt ``logDrugLoadComplete`` kann angepasst werden, ob die abschließende Information über das Laden von
Drogen in der Konsole angezeigt werden soll.
<br>
Der Standardwert ist:

```yaml
logDrugLoadComplete: true
```

Unter dem Punkt ``logDrugLoadError`` kann angepasst werden, ob die Fehlermeldungen beim Laden von Drogen in der Konsole
angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logDrugLoadError: true
```

Unter dem Punkt ``logSeedLoadInfo`` kann angepasst werden, ob die Informationen über das Laden von den Custom Pflanzen
in der Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logSeedLoadInfo: true
```

Unter dem Punkt ``logSeedLoadComplete`` kann angepasst werden, ob die abschließende Information über das Laden von den
Custom Pflanzen in der Konsole angezeigt werden soll.
<br>
Der Standardwert ist:

```yaml
logSeedLoadComplete: true
```

Unter dem Punkt ``logSeedLoadError`` kann angepasst werden, ob die Fehlermeldungen beim Laden von den Custom Pflanzen in
der Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
logSeedLoadError: true
```

Unter dem Punkt ``returnBucket`` kann angepasst werden, ob der Eimer nach dem Craften zurückgegeben werden soll.
<br>
Der Standardwert ist:

```yaml
returnBucket: true
```

Unter dem Punkt ``returnBottle`` kann angepasst werden, ob die Flasche nach dem Craften zurückgegeben werden soll.
<br>
Der Standardwert ist:

```yaml
returnBottle: true
```

Unter dem Punkt ``resetItemCrafting`` kann angepasst werden, ob die Items in der Werkbank in ihre ursprüngliche Version
zurückgesetzt werden sollen.
<br>
Der Standardwert ist:

```yaml
resetItemCrafting: true
```

Unter dem Punkt ``resetItemSmelting`` kann angepasst werden, ob die Items im Offen in ihre ursprüngliche Version
zurückgesetzt werden sollen.
<br>
Der Standardwert ist:

```yaml
resetItemSmelting: true
```

#

**Für Entwickler:**
<br>
Unter dem Punkt ``debugLogg`` kann angepasst werden, ob Debug-Informationen in der Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
debugLogg: false
```

#

## **Eigene Items**

Unter dem Punkt ``customItems`` können eigene Items erstellt werden. Hier ein Beispiel:

```yaml
  #Name des CustomItems - Dies ist die ID des CustomItems, die NamespacedID ist dann drugsadder:CUSTOMITEM_NAME
  cocaine:
    #Displayname vom Item
    #Du kannst auch Farbcodes mit '&' verwenden - Beispiel: '&7This is a Name'.
    #Du kannst auch Unicode-Zeichen verwenden - Beispiel: '\uE000'
    #Wenn der Name zu lang ist, wird er von Minecraft abgeschnitten und man sieht nicht den ganzen Namen.
    name: '&fCocaine'
    #Material des Gegenstandes - Hier sind nur Gegenstände aus Minecraft erlaubt
    material: 'paper'
    #Die Beschreibung des Gegenstandes - Du kannst so viele Zeilen hinzufügen, wie du willst, füge einfach ein '-' vor der Zeile ein.
    #Du kannst auch Farbcodes mit '&' verwenden - Beispiel: '&7This is a Name'.
    #Du kannst auch Unicode-Zeichen verwenden - Beispiel: '\uE000'
    #Wenn deine Lore zu lang ist, wird sie von Minecraft abgeschnitten und du wirst nicht die ganze Lore sehen.
    lore:
      - '&7Cocaine'
    #CustomModelData von dem Item
    #Beachten, dass das Modell aus dem höchsten Texturenpacket des Benutzers entnommen wird, welches diese hat.
    customModelData: 1
```

#

## **Rezepte**

Unter dem Punkt ``recipes`` können eigene Rezepte erstellt werden. Dabei gibt es folgende Arten von Rezepten:

### **Fass**

Unter dem Punkt ``barrel`` können Fass rezepte erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    dirty_cocaine:
      #Wie lange das Rezept dauert - In Minuten
      duration: 10
      #Wie lange das Rezept maximal noch liegen darf, nachdem es fertig ist - In Minuten
      processOverdueAcceptance: 5.5
      #Die Materialien des Rezepts - Du kannst maximal 3 Materialien hinzufügen
      #Die Position des Materials spielt keine Rolle.
      materials:
        1:
          #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und mit DrugsAdder kompatibel ist.
          itemStack: 'minecraft:coal'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          matchType: "ALL"
        2:
          itemStack: 'drugsadder:coca'
          amount: 4
          matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:dirty_cocaine/1'
```

### **Werkbank**

Unter dem Punkt ``crafting`` können Werkbank rezepte erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    dirty_cocaine:
      #Ob das Rezept geformt ist oder nicht
      isShaped: true
      #Die Form des Rezeptes - Du musst 3 Zeilen hinzufügen und 3 Zeichen pro Zeile
      shape:
        - 'XVX'
        - 'XVX'
        - 'XVX'
      #Die Materialien des Rezepts - Du kannst maximal 9 Materialien hinzufügen
      #Die Position des Materials spielt keine Rolle, aber die Section muss in der Shape sein
      materials:
        #Die Schlüssel sind die Zeichen in der From
        X:
          #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und mit DrugsAdder kompatibel ist
          itemStack: 'minecraft:coal'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Ein MatchType ist nicht erforderlich da er immer VANILLA ist
        V:
          itemStack: 'drugsadder:coca'
          amount: 4
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:dirty_cocaine/6'
```

### **Crafter**

Unter dem Punkt ``crafter`` können Crafter rezepte erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    dirty_cocaine:
      #Ob das Rezept geformt ist oder nicht
      isShaped: true
      #Die Form des Rezeptes - Du musst 5 Zeilen hinzufügen und 5 Zeichen pro Zeile
      shape:
        - 'OXVXO'
        - 'OXVXO'
        - 'OXVXO'
        - 'OXVXO'
        - 'OXVXO'
      #Die Zeit die benötigt wird, um das Rezept zu verarbeiten - In Sekunden
      processingTime: 10.0
      #Die Anzahl der Spieler, die für das Rezept benötigt werden
      requiredPlayers: 1
      #Die Materialien des Rezepts - Du kannst maximal 25 Materialien hinzufügen
      #Die Position des Materials spielt keine Rolle, aber die Section muss in der Shape sein
      materials:
        #The Shape Key
        X:
          #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und mit DrugsAdder kompatibel ist.
          itemStack: 'minecraft:coal'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          matchType: "ALL"
        V:
          itemStack: 'drugsadder:coca'
          amount: 4
          matchType: "ALL"
        #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:dirty_cocaine/6'
```

### **Offen**

Unter dem Punkt ``furnace`` können Offen rezepte erstellt werden. Hier ein Beispiel:
```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    cocaine:
      #Der Typ des Rezeptes - Du kannst zwischen FURNACE, SMOKING, BLASTING wählen
      recipeType: "FURNACE"
      #Wie lange das Rezept dauert - In Sekunden
      cookingTime: 100
      #Die Erfahrung, die der Spieler erhält, wenn er das Rezept ausführt
      exp: 0
      #Das Material des Rezepts - Du kannst maximal 1 Material hinzufügen
      material:
        #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
        #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und mit DrugsAdder kompatibel ist.
        itemStack: 'drugsadder:dirty_cocaine'
        #Die Anzahl is immer 1
        #Ein MatchType ist nicht erforderlich da er immer VANILLA ist
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:cocaine/1'
```

### **Presse**

Unter dem Punkt ``press`` können Pressen rezepte erstellt werden. Hier ein Beispiel:
```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    cocaine_pills:
      #Wie lange das Rezept dauert - In Sekunden
      duration: 2.0
      #Die Form des Rezeptes - Verwende einfach ein gültiges NamespacedID eines Gegenstandes, es kann ein CustomItem sein
      mold: 'drugsadder:pill_mold'
      #Ob die Form zurückgegeben werden soll, wenn das Rezept abgeschlossen ist
      returnMold: true
      #Die Materialien des Rezepts - Du kannst so viele Materialien hinzufügen, wie du willst
      #Die Position des Materials spielt keine Rolle
      #Es Wird empfohlen nicht mehr als 3 Materialien zu verwenden
      materials:
        1:
          #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und mit DrugsAdder kompatibel ist
          itemStack: 'drugsadder:dirty_cocaine'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:cocaine_pills/1'
```

### **Labortische**

Unter dem Punkt ``table`` können Labortischrezepte erstellt werden. Hier ein Beispiel:
```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    mein_rezept:
      #Du kannst das Rezept aus bis zu zwei Materialien erstellen
      #Der Filter, welcher für das erste Material benötigt wird
      filterOne: 'minecraft:paper/1'
      #Ob der Filter verbraucht werden soll
      consumeFilterOne: true
      #Der Brennstoff, welcher für das erste Material benötigt wird
      fuelOne: 'minecraft:coal/1'
      #Die Zeit, die benötigt wird, um das erste Material zu verarbeiten - In Sekunden
      processingTimeOne: 10.0
      #Der Filter, welcher für das zweite Material benötigt wird
      filterTwo: 'minecraft:paper/1'
      #Ob der Filter verbraucht werden soll
      consumeFilterTwo: true
      #Der Brennstoff, welcher für das zweite Material benötigt wird
      fuelTwo: 'minecraft:coal/1'
      #Die Zeit, die benötigt wird, um das zweite Material zu verarbeiten - In Sekunden
      processingTimeTwo: 10.0
      #Die Position des Materials spielt eine Rolle
      #1 = one, 2 = two
      materials:
        1:
          #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und mit DrugsAdder kompatibel ist.
          itemStack: 'drugsadder:dirty_cocaine'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          matchType: "ALL"
        2:
          itemStack: 'drugsadder:dirty_cocaine'
          amount: 1
          matchType: "ALL"
          #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:cocaine/1'
```

***

## Texturen ändern

Ändere nur die Texturen, wenn Du Ahnung von Texturenpacketen hast, ansonsten kann es zu Problemen führen

### **Labortisch**

Möchtest Du die Textur des Labortisches ändern, so kannst Du dies im Texturenpacket machen.
<br>
Beachte jedoch folgende Einstellungen in der Config:

Unter dem Punkt ``tableTitleArray`` kann angepasst werden, wo der Titel des Labortisches sein soll.

Dabei sind die ersten zwei Werte für die Verschiebung des Unicode-Charakters zuständig, welcher das Bild des
Labortisches anzeigt und die anderen zwei für die Verschiebung des eigentlichen Titels.
Der erste Wert ist ein Multiplikator und der zweite ein Subtraktor.
Der dritte Wert ist wieder ein Multiplikator und die vierte ein Additionswert.
Für eine genaue Erklärung, wie die Werte verwendet werden, einfach in den JavaDocs nachschauen.
<br>
Der Standardwert ist:

```yaml
tableTitleArray: "-7,-4,12,-2"
```

Unter dem Punkt ``tableStates`` kann angepasst werden, was die Unicodecharaktere für den jeweiligen State sind.
Es muss immer von 0 bis 20 gehen, da es sonst zu Problemen kommen kann.
<br>
Die Standardwerte sind:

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

Die Charakters werden im Texturenpacket unter `assets/minecraft/font/default.json` definiert.
Die Texturen sind unter `assets/minecraft/textures/font/` zu finden.

### **Crafter**

Möchtest du die Textur des Crafters ändern, so kannst du dies im Texturenpacket machen.
Beachte jedoch folgende Einstellungen in der Config:

Unter dem Punkt ``crafterTitleArray`` kann angepasst werden, wo der Titel des Crafters sein soll.

Dabei sind die ersten zwei Werte für die Verschiebung des Unicode-Charakters zuständig, welcher das Bild des
Labortisches anzeigt und die anderen zwei für die Verschiebung des eigentlichen Titels.
Der erste Wert ist ein Multiplikator und der zweite ein Subtraktor.
Der dritte Wert ist wieder ein Multiplikator und die vierte ein Additionswert.
Für eine genaue Erklärung, wie die Werte verwendet werden, einfach in den JavaDocs nachschauen.
<br>
Der Standardwert ist:

```yaml
crafterTitleArray: "0,8,10,-10"
```

Unter dem Punkt ``crafterStates`` kann angepasst werden, was die Unicodecharaktere für den jeweiligen State sind.
Es muss immer von 0 bis 7 gehen, da es sonst zu Problemen kommen kann.
<br>
Die Standardwerte sind:

```yaml
tableStates:
  0: "\uF020"
  1: "\uF021"
  2: "\uF022"
  3: "\uF023"
  4: "\uF024"
  5: "\uF025"
  6: "\uF026"
  7: "\uF027"
```

Die Charakters werden im Texturenpacket unter `assets/minecraft/font/default.json` definiert.
<br>
Die Texturen sind unter `assets/minecraft/textures/font/` zu finden.


