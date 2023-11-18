Mit `/drugsadder` oder sein Alias `/da` kann DrugsAdder gesteuert werden.
Der Befehl ist für Manager und Administratorren des servers designt.

* [Geben](#geben)
    * [CustomItems](#customitems)
    * [Pflanzen](#pflanzen)
    * [Drogen](#drogen)
* [Info](#info)
    * [Plugin](#plugin)
    * [CustomItems](#customitems-1)
    * [Pflanzen](#pflanzen-1)
    * [Drogen](#drogen-1)
    * [Rezepte](#rezepte)
* [Liste](#liste)
    * [CustomItems](#customitems-2)
    * [Pflanzen](#pflanzen-2)
    * [Drogen](#drogen-2)
    * [Rezepte](#rezepte-1)
* [Spieler](#spieler)
    * [Setzen](#setzen)
    * [Erhalten](#erhalten)
    * [Bereinigen](#bereinigen)
    * [Entfernen](#entfernen)
* [Neuladen](#neuladen)

---

# Geben

Das Argument geben ermöglicht dir CustomItems, Pflanzen und Drogen zu erhalten.

## CustomItems

Um ein CustomItem zu erhalten, musst du den Befehl `/drugsadder geben customItem [CustomItem ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.give.customItems`

## Pflanzen

Um eine Pflanze (Den Samen, um diese zu pflanzen) zu erhalten, musst du den Befehl `/drugsadder geben
pflanze [Pflanzen ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.give.plants`

## Drogen

Um eine Droge zu erhalten, musst du den Befehl `/drugsadder geben drogen [Drogen ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.give.drugs`

---

# Info

Das Argument info ermöglicht dir Informationen über das Plugin, CustomItems, Pflanzen, Drogen, Spieler und Rezepte zu
erhalten.

## Plugin

Um Informationen über das Plugin zu erhalten, musst du den Befehl `/drugsadder info plugin` ausführen.
<br>
Berechtigung: `drugsadder.cmd.info.plugin`

## CustomItems

Um Informationen über ein CustomItem zu erhalten, musst du den Befehl `/drugsadder info customItems [CustomItem ID]`
ausführen.
<br>
Berechtigung: `drugsadder.cmd.info.customItems`

## Pflanzen

Um Informationen über eine Pflanze zu erhalten, musst du den Befehl `/drugsadder info pflanze [Pflanzen ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.info.plants`

## Drogen

Um Informationen über eine Droge zu erhalten, musst du den Befehl `/drugsadder info drogen [Drogen ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.info.drugs`

## Rezepte

Um Informationen über ein Rezept zu erhalten, musst du den Befehl `/drugsadder info recipes [Rezept Typ] [Rezept ID]`
ausführen.
<br>
Es gibt folgende Rezept Typen:
<ul>
    <li>alle</li>
    <li>crafter</li>
    <li>crafting</li>
    <li>fass</li>
    <li>offen</li>
    <li>presse</li>
    <li>tisch</li>
</ul>

Daher ergibt sich folgende Berechtigung: `drugsadder.cmd.info.recipes.[Rezept Typ]`

---

# Liste

Das Argument liste ermöglicht dir eine Liste von CustomItems, Pflanzen, Drogen und Rezepten zu erhalten.

## CustomItems

Um eine Liste von CustomItems zu erhalten, musst du den Befehl `/drugsadder liste customItems` ausführen.
<br>
Berechtigung: `drugsadder.cmd.list.customItems`

## Pflanzen

Um eine Liste von Pflanzen zu erhalten, musst du den Befehl `/drugsadder liste pflanzen` ausführen.
<br>
Berechtigung: `drugsadder.cmd.list.plants`

## Drogen

Um eine Liste von Drogen zu erhalten, musst du den Befehl `/drugsadder liste drogen` ausführen.
<br>
Berechtigung: `drugsadder.cmd.list.drugs`

## Rezepte

Um eine Liste von Rezepten zu erhalten, musst du den Befehl `/drugsadder liste rezepte [Rezept Typ]` ausführen.
<br>
Es gibt folgende Rezept Typen:
<ul>
    <li>alle</li>
    <li>crafter</li>
    <li>crafting</li>
    <li>fass</li>
    <li>offen</li>
    <li>presse</li>
    <li>tisch</li>
</ul>

Daher ergibt sich folgende Berechtigung: `drugsadder.cmd.list.recipes.[Rezept Typ]`

---

# Spieler

Das Argument spieler ermöglicht dir Informationen über einen Spieler zu erhalten, dessen Abhängigkeitswert zu setzen.

## Setzen

Um den Abhängigkeitswert eines Spielers zu setzen, musst du den
Befehl `/drugsadder spieler [Spielername] set [Drogen ID] [Wert]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.player.set`

## Erhalten

Um den Abhängigkeitswert eines Spielers zu erhalten, musst du den
Befehl `/drugsadder spieler [Spielername] get [Drogen ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.player.get`

## Bereinigen

Um den Abhängigkeitswert eines Spielers zu bereinigen, musst du den
Befehl `/drugsadder spieler [Spielername] bereinigen` ausführen.
<br>
Berechtigung: `drugsadder.cmd.player.clear`

## Entfernen

Um eine Droge aus der Abhängigkeit eines Spielers zu entfernen, musst du den Befehl
`/drugsadder spieler [Spielername] entfernen [Drogen ID]` ausführen.
<br>
Berechtigung: `drugsadder.cmd.player.remove`


---

# Neuladen

Das Argument neu laden ermöglicht dir das Plugin neu zu laden.
Dies ist nützlich, wenn du die Konfiguration oder die Sprache geändert hast
und diese neu laden möchtest, ohne den Server neu zu starten.
<br>
Um neu zuladen musst du den Befehl `/drugsadder neuladen` ausführen.
<br>
Berechtigung: `drugsadder.cmd.reload`