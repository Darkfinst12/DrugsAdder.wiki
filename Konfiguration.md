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


