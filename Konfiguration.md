Die Config.yml enthält:

* [Einstellungen](#Einstellungen)
* [Eigene Items](#Eigene-Items)
* [Rezepte](#Rezepte)
    * [Fass](#Fass)
    * [Werkbank](#Werkbank)
    * [Crafter](#Crafter)
    * [Offen](#Offen)
    * [Presse](#Presse)
    * [Labortische](#Labortisch)
* [Drogen](#Drogen)
* [Pflanzen](#Pflanzen)
* [Texturen ändern](#Texturen-ändern)
    * [Labortisch](#Labortisch-ändern)
    * [Crafter](#Crafter-ändern)

# Wichtig

**Im Ordner configs/de/ gibt es eine deutsche config. Beim ersten Benutzen sollte die generierte config mit der
deutschen ersetzt werden, damit alle Funktionen für die Sprache richtig funktionieren.**

---

Die config kann frei editiert und nach Belieben angepasst werden. Die Änderungen werden nach Ausführen des Befehls '
drugsadder neuladen' oder nach eines Serverrestart übernommen.

Alle Teile der Config sind kommentiert. Die Kommentare enthalten Erklärungen und Beispiele.

Die bereits vorhandenen Rezepte, Drogen, Pflanzen und Einstellungen sind gleichzeitig Beispiele, um z.B. eigene Rezepte
zu erstellen.

## Einstellungen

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

Unter dem Punkt ``logGeneralInfo`` kann angepasst werden, ob die allgemeinen Informationen in der Konsole angezeigt
werden sollen.
<br>
Der Standardwert ist:

```yaml
logGeneralInfo: true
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

![Labeled_Item](https://i.imgur.com/iqVe5Fz.png) ![Crafting_OG_Item](https://i.imgur.com/4OV8U3Z.png)

Unter dem Punkt ``resetItemSmelting`` kann angepasst werden, ob die Items im Offen in ihre ursprüngliche Version
zurückgesetzt werden sollen.
<br>
Der Standardwert ist:

```yaml
resetItemSmelting: true
```

![Labeled_Item](https://i.imgur.com/iqVe5Fz.png) ![Furnace_OG_Item](https://i.imgur.com/I5Kzq3T.png)

**Für Entwickler:**
<br>
Unter dem Punkt ``debugLogg`` kann angepasst werden, ob Debug-Informationen in der Konsole angezeigt werden sollen.
<br>
Der Standardwert ist:

```yaml
debugLogg: false
```

---

## Eigene Items

Unter dem Punkt ``customItems`` können eigene Items erstellt werden. Hier ein Beispiel:

```yaml
    #Name des CustomItems - Dies ist die ID des CustomItems, die NamespacedID ist dann drugsadder:CUSTOMITEM_NAME
    cocaine:
      #Displayname vom Item
      #Du kannst auch Farbcodes verwenden - Beispiel: '<dark_red>Das ist ein Name</dark_red>'.
      #Du kannst auch Unicode-Zeichen verwenden - Beispiel: '\uE000'
      #Wenn der Name zu lang ist, wird er von Minecraft abgeschnitten und man sieht nicht den ganzen Namen.
      name: '<white>Cocaine'
      #Material des Gegenstandes - Hier sind nur Gegenstände aus Minecraft erlaubt
      material: 'apple'
      #Die Beschreibung des Gegenstandes - Du kannst so viele Zeilen hinzufügen, wie du willst, füge einfach ein '-' vor der Zeile ein.
      #Du kannst auch Farbcodes verwenden - Beispiel: '<dark_red>Das ist eine Lore</dark_red>'.
      #Für eine genaue Erklärung siehe in der Wiki nach
      #Du kannst auch Unicode-Zeichen verwenden - Beispiel: '\uE000'
      #Wenn deine Lore zu lang ist, wird sie von Minecraft abgeschnitten und du wirst nicht die ganze Lore sehen.
      lore:
        - '<gray>Cocaine'
      #CustomModelData von dem Item
      #Beachten, dass das Modell aus dem höchsten Texturenpacket des Benutzers entnommen wird, welches diese hat.
      customModelData: 3
```
_DrugsAdder verwendet MiniMessage für Textfarben und Style. Hier ein [Link](https://webui.advntr.dev/) um diese zu erstellen_

---

## Rezepte

Unter dem Punkt ``recipes`` können eigene Rezepte erstellt werden. Dabei gibt es folgende Arten von Rezepten:

* [Fass](#Fass)
* [Werkbank](#Werkbank)
* [Crafter](#Crafter)
* [Offen](#Offen)
* [Presse](#Presse)
* [Labortisch](#Labortisch)

### Fass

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
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und
          #mit DrugsAdder kompatibel ist. Um zu überprüfen, ob ein Plugin mit DrugsAdder kompatibel ist, siehe in der Wiki nach
          itemStack: 'minecraft:coal'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          #Für weitere Informationen zu MatchTypes siehe in der Wiki nach
          matchType: "ALL"
        2:
          itemStack: 'drugsadder:coca_leaf'
          amount: 4
          matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:dirty_cocaine/1'
```

### Werkbank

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
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und
          #mit DrugsAdder kompatibel ist. Um zu überprüfen, ob ein Plugin mit DrugsAdder kompatibel ist, siehe in der Wiki nach
          itemStack: 'minecraft:coal'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Ein MatchType ist nicht erforderlich
          #Alle Items, die in einer Werkbank verwendet werden, werden auf ihre ursprüngliche Version zurückgesetzt
          #Das heißt, wenn eine Lore oder ein Name hinzugefügt wurde von einem Spieler oder einem Plugin, wird es entfernt
          #Für weitere Informationen schaue in der Wiki nach
          #Du kannst, diese Einstellung auch Deaktivieren, indem Du die Einstellung resetItemCrafting auf false setzt
        V:
          itemStack: 'drugsadder:coca_leaf'
          amount: 4
          matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:dirty_cocaine/3'
```

### Crafter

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
        #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und
        #mit DrugsAdder kompatibel ist. Um zu überprüfen, ob ein Plugin mit DrugsAdder kompatibel ist, siehe in der Wiki nach
        itemStack: 'minecraft:coal'
        #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
        amount: 1
        #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
        #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
        #Für weitere Informationen zu MatchTypes siehe in der Wiki nach
        matchType: "ALL"
      V:
        itemStack: 'drugsadder:coca_leaf'
        amount: 4
        matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
    result: 'drugsadder:dirty_cocaine/4'
```

### Offen

Unter dem Punkt ``furnace`` können Offen rezepte erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    cocaine:
      #Der Typ des Rezeptes - Du kannst zwischen FURNACE, SMOKING, BLASTING wählen
      recipeType: "BLASTING"
      #Wie lange das Rezept dauert - In Sekunden
      cookingTime: 100
      #Die Erfahrung, die der Spieler erhält, wenn er das Rezept ausführt
      exp: 0
      #Das Material des Rezepts - Du kannst maximal 1 Material hinzufügen
      material:
        #Das Material des ItemStacks - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
        #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und
        #mit DrugsAdder kompatibel ist. Um zu überprüfen, ob ein Plugin mit DrugsAdder kompatibel ist, siehe in der Wiki nach
        itemStack: 'drugsadder:dirty_cocaine'
        #Die Anzahl is immer 1
        #Ein MatchType ist nicht erforderlich
        #Alle Items, die in dem Ofenrezept verwendet werden, werden auf ihre ursprüngliche Version zurückgesetzt
        #Das heißt, wenn eine Lore oder ein Name hinzugefügt wurde von einem Spieler oder einem Plugin, wird es entfernt
        #Für weitere Informationen schaue in der Wiki nach
        #Du kannst, diese Einstellung auch Deaktivieren, indem Du die Einstellung resetItemCrafting auf false setzt
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:cocaine/1'
```

### Presse

Unter dem Punkt ``press`` können Pressen rezepte erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    cocaine_pills:
      #Wie lange das Rezept dauert - In Sekunden
      duration: 5.0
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
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und
          #mit DrugsAdder kompatibel ist. Um zu überprüfen, ob ein Plugin mit DrugsAdder kompatibel ist, siehe in der Wiki nach
          itemStack: 'drugsadder:cocaine'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 5
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          #Für weitere Informationen zu MatchTypes siehe in der Wiki nach
          matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:cocaine_pill/6'
```

### Labortisch

Unter dem Punkt ``table`` können Labortischrezepte erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Rezeptes - Dies ist die ID des Rezeptes, die NamespacedID ist dann drugsadder:RECIPE_NAME
    heroin:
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
          #CustomItems können in dem CustomItems Abschnitt konfiguriert werden oder ein anderes Plugin verwenden, das CustomItems hinzufügt und
          #mit DrugsAdder kompatibel ist. Um zu überprüfen, ob ein Plugin mit DrugsAdder kompatibel ist, siehe in der Wiki nach
          itemStack: 'drugsadder:red_pill'
          #Die Anzahl dieses Materials, die für dieses Rezept erforderlich sind
          amount: 1
          #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
          #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
          #Für weitere Informationen zu MatchTypes siehe in der Wiki nach
          matchType: "ALL"
        2:
          itemStack: 'drugsadder:blue_pill'
          amount: 1
          matchType: "ALL"
      #Das Ergebnis des Rezepts - Vor dem '/' ist der ItemStack und nach dem '/' ist die Anzahl
      result: 'drugsadder:heroin_syringe/1'
```

---

## Drogen

Unter dem Punkt ``drugs`` können eigene Drogen erstellt werden. Hier ein Beispiel:

```yaml
   #Name der Droge - Dies ist die ID der Droge, die NamespacedID ist dann drugsadder:DRUG_NAME
   cocaine:
     #Welcher Gegenstand für die Droge verwendet wird - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
     #Beachte, dass der Gegenstand ein konsumierbarer Gegenstand sein muss
     itemStack: 'drugsadder:cocaine'
     #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
     #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
     #Für weitere Informationen zu MatchTypes siehe in der Wiki nach
     #Der MatchType wird verwendet, um zu überprüfen, ob der konsumierte Gegenstand der Droge entspricht
     matchType: "ALL"
     #Hier kannst du konfigurieren, ob die Droge süchtig macht oder nicht
     #Wenn du die Sucht deaktivieren möchtest, setze addictionAble auf false
     addictionSettings:
       #Ob die Droge süchtig macht oder nicht
       addictionAble: true
       #Die addictionPoints werden dem Spieler hinzugefügt, wenn die Droge konsumiert wird
       addictionPoints: 10
       #Wie oft der Spieler diese Droge konsumieren kann, bevor er eine Überdosis bekommt
       #Für den Zeitraum, der Überdosis siehe overdoseTime
       overdose: 3
       #Der Zeitraum, in dem der Spieler eine Überdosis bekommt, wenn er die Droge zu oft konsumiert
       #BSP: 600 bedeutet 10 Minuten, in diesen 10 Minuten kann der Spieler die Droge dreimal konsumieren, ohne eine Überdosis zu bekommen
       overdoseTime: 600
       #Die Zeit, die benötigt wird, um die addictionPoints in Minuten zu reduzieren
       reductionTime: 10
       #Die Anzahl der addictionPoints, die reduziert werden, wenn die Zeit abgelaufen ist
       reductionAmount: 1
       #Ob die addictionPoints nur reduziert werden sollen, wenn der Spieler online ist
       reductionOnlyOnline: true
       #Welche Effekte du bekommst, wenn du süchtig nach der Droge bist und sie konsumierst
       #Füge einfach einen Wert von addictionPoints hinzu und dann eine Liste von Effekten
       #Die Effekte werden von den addictionPoints des Spielers ausgewählt, wenn er nicht in der Liste ist, wird er der nächstgelegene Wert genommen
       #Die Effekte sind Minecraft PotionEffects - Du kannst so viele hinzufügen, wie du willst
       #Beispiel: 15: - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
       #Das bedeutet, wenn der Spieler 15 addictionPoints hat, erhält er den Effekt
       #Wenn der Spieler 16 addictionPoints hat, erhält er auch den Effekt
       consummation:
         15:
           - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
         30:
           - 'PotionEffect{type=WEAKNESS, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
       #Welche Effekte du bekommst, wenn du süchtig nach der Droge bist und sie nicht konsumierst
       #Füge einfach einen Wert von addictionPoints hinzu und dann eine Liste von Effekten
       #Die Effekte werden von den addictionPoints des Spielers ausgewählt, wenn er nicht in der Liste ist, wird er der nächstgelegene Wert genommen
       #Die Effekte sind Minecraft PotionEffects - Du kannst so viele hinzufügen, wie du willst
       #Beispiel: 15: - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
       #Das bedeutet, wenn der Spieler 15 addictionPoints hat, erhält er den Effekt
       #Wenn der Spieler 16 addictionPoints hat, erhält er auch den Effekt
       deprivation:
         15:
           - 'PotionEffect{type=WEAKNESS, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
         30:
           - 'PotionEffect{type=WEAKNESS, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
           - 'PotionEffect{type=SLOW, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=30, particles=true, icon=true}'
     #Die Effekte, die der Spieler erhält, wenn er die Droge konsumiert - Du kannst so viele hinzufügen, wie du willst
     effects:
       - 'PotionEffect{type=SPEED, minDuration=600, maxDuration=700, minLevel=1, maxLevel=2, probability=100, particles=true, icon=true}'
     #Die Befehle welche ausgeführt werden, wenn die Droge konsumiert wird - Du kannst so viele hinzufügen, wie du willst
     #Du kannst die folgenden Platzhalter verwenden: %player%, %drug%
     #Du kannst auch Unicode-Zeichen verwenden - Beispiel: '\uE000'
     #Die Befehle werden vom Server ausgeführt
     serverCommands:
       - 'say %player% hat %drug% genommen!'
     #Spielerbefehle bedeutet, dass der Befehl vom Spieler ausgeführt wird
     #Beachte, dass der Spieler die Berechtigung haben muss, den Befehl auszuführen
     playerCommands:
       - 'say Ich habe %drug% konsumiert!'
     #Die Nachricht, die an den Spieler gesendet wird, wenn die Droge konsumiert wird
     #Du kannst die folgenden Platzhalter verwenden: %player%, %drug%
     consumeMessage: 'Du hast %drug% konsumiert'
     #Der Titel, der dem Spieler angezeigt wird, wenn die Droge konsumiert wird
     #Du kannst die folgenden Platzhalter verwenden: %player%, %drug%
     consumeTitle: 'Du has %drug% konsumiert'
```

Anmerkung:

Wenn bei einem ItemsAdder Items ein Event Cooldown verwendet wird, wird dies ignoriert. Dies trifft nicht auf die
Haltbarkeit von einem Custom Item zu.

---

## Pflanzen

Unter dem Punkt ``seeds`` können eigene Pflanzen (Samen) erstellt werden. Hier ein Beispiel:

```yaml
    #Name des Samens - Dies ist die ID des Samens du kannst jede NamespacedID verwenden die eine unterstützte Pflanze ist
    #Für unterstützte Pflanzen siehe in der Wiki nach
    "drugsadder:coca_seeds":
      #Ob die Pflanze beim Ernten zerstört werden soll
      destroyOnHarvest: true
      #Wie lange die Pflanze zum Wachsen braucht - In Sekunden
      growTime: 60
      #Der MatchType des Materials - Du kannst zwischen ALL, CONTAINS_LORE, CONTAINS_NAME, EXACT_CMD, EXACT_LORE, EXACT_NAME, VANNILA wählen
      #Du kannst MatchTypes auch mit einem ',' kombinieren - Beispiel: "EXACT_NAME,EXACT_LORE"
      #Für weitere Informationen zu MatchTypes siehe in der Wiki nach
      matchType: "ALL"
      #Die Werkzeuge, die verwendet werden können, um die Pflanze zu ernten - Du kannst so viele hinzufügen, wie du willst
      #Es wird wie folgt geschrieben: "NamespacedID": damage - Es können CustomItems verwendet werden
      #Die Zahl repräsentiert den Schaden, welchen das Werkzeug erhält, wenn es die Pflanze erntet
      #Wenn der Schaden größer ist als die Haltbarkeit des Werkzeugs, wird das Werkzeug zerstört
      #Es können nur Werkzeuge schaden erhalten, die eine Haltbarkeit haben
      #Wenn du möchtest das sie keinen Schaden erhalten, setze den Schaden auf 0
      #Die Verzauberung Haltbarkeit wird berücksichtigt
      allowedTools:
        "minecraft:air": 0
        "minecraft:diamond_hoe": 1
      #Die Drops, die die Pflanze fallen lässt, wenn sie geerntet wird - Du kannst so viele hinzufügen, wie du willst
      #Die reihenfolge der Drops spielt keine Rolle
      #Die Verzauberung Glück wird nicht berücksichtigt
      drops:
        1:
          #Der ItemStack, der fallen gelassen wird - Verwende einfach eine gültige NamespacedID eines Gegenstandes, es kann ein CustomItem sein
          itemStack: 'drugsadder:coca_leaf'
          #Wie viele Items fallen gelassen werden sollen
          amount: 1
          #Die Wahrscheinlichkeit, dass der Drop fallen gelassen wird in Prozent - 100 bedeutet 100%
          #Die Wahrscheinlichkeit muss zwischen 0 und 100 liegen - Wenn die Wahrscheinlichkeit 0 ist, wird der Drop nicht fallen gelassen
          #Die Wahrscheinlichkeit kann 3 Nachkommastellen haben - Beispiel: 50.333
          probability: 100
        2:
          itemStack: 'drugsadder:coca_seeds'
          amount: 1
          probability: 10
```

Dabei kann folgende Liste an Pflanzen und Seeds verwendet werden:

* Alle Samen
* Alle Blumen
* Alle Setzlinge
* Alle Büsche
* Alle Korallen
* Alle Pilze

---

## Texturen ändern

Ändere nur die Texturen, wenn Du Ahnung von Texturenpacketen hast, ansonsten kann es zu Problemen führen.

### Labortisch ändern

Möchtest Du die Textur des Labortisches ändern, so kannst Du dies im Texturenpacket machen.
<br>
Beachte jedoch folgende Einstellungen in der Config:

Unter dem Punkt ``tableTitleArray`` kann angepasst werden, wo der Titel des Labortisches sein soll.

Dabei sind die ersten zwei Werte für die Verschiebung des Unicode-Charakters zuständig, welcher das Bild des
Labortisches anzeigt und die anderen zwei für die Verschiebung des eigentlichen Titels.
Der erste Wert ist ein Multiplikator und der zweite ein Subtraktor.
Der dritte Wert ist wieder ein Multiplikator und die vierte ein Additionswert.
Für eine genaue Erklärung, wie die Werte verwendet werden, einfach in den JavaDocs nachschauen oder im Quellcode.
<br>
Der Standardwert ist:
Labortisch

```yaml
tableTitleArray: "-7,-4,12,-2"
```

Um deine änderungen zu testen, kannst du den command, in der Konsole ``drugsadder tableArray v1 v2 v3 v4`` ausführen.
<br>
Möchtest du einen spezifischen state testen nutze  ``drugsadder tableArray v1 v2 v3 v4 state`` in der Konsole.
<br>
Beachte das du einen Labortisch offen haben musst, um die änderungen zu sehen.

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
<br>
Die Texturen sind unter `assets/minecraft/textures/font/` zu finden.

### Crafter ändern

Möchtest du die Textur des Crafters ändern, so kannst du dies im Texturenpacket machen.
<br>
Beachte jedoch folgende Einstellungen in der Config:

Unter dem Punkt ``crafterTitleArray`` kann angepasst werden, wo der Titel des Crafters sein soll.

Dabei sind die ersten zwei Werte für die Verschiebung des Unicode-Charakters zuständig, welcher das Bild des
Labortisches anzeigt und die anderen zwei für die Verschiebung des eigentlichen Titels.
Der erste Wert ist ein Multiplikator und der zweite ein Subtraktor.
Der dritte Wert ist wieder ein Multiplikator und die vierte ein Additionswert.
Für eine genaue Erklärung, wie die Werte verwendet werden, einfach in den JavaDocs nachschauen oder im Quellcode.
<br>
Der Standardwert ist:

```yaml
crafterTitleArray: "0,8,10,-10"
```

Um deine änderungen zu testen, kannst du den command, in der Konsole ``drugsadder crafterArray v1 v2 v3 v4`` ausführen.
<br>
Möchtest du einen spezifischen state testen nutze  ``drugsadder crafterArray v1 v2 v3 v4 state`` in der Konsole.
<br>
Beachte das du einen Crafter offen haben musst, um die änderungen zu sehen.

Unter dem Punkt ``crafterStates`` kann angepasst werden, was die Unicodecharaktere für den jeweiligen State sind.
Es muss immer von 0 bis 7 gehen, da es sonst zu Problemen kommen kann.
<br>
Die Standardwerte sind:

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

Die Charakters werden im Texturenpacket unter `assets/minecraft/font/default.json` definiert.
<br>
Die Texturen sind unter `assets/minecraft/textures/font/` zu finden.
