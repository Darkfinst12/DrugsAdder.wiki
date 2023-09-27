Die Config.yml enthält:

* Einstellungen
* Eigene Items
* Rezepte
* Drogen
* Pflanzen

# Wichtig  
**Im Ordner configs/de/ gibt es eine deutsche config. Beim ersten Benutzen sollte die generierte config mit der deutschen ersetzt werden, damit alle Funktionen für die Sprache richtig funktionieren.**

***


Die config kann frei editiert und nach Belieben angepasst werden. Die Änderungen werden nach Ausführen des Befehls 'drugsadder reload' oder nach eines Serverrestart übernommen.

Alle Teile der Config sind kommentiert. Die Kommentare enthalten Erklärungen und Beispiele.

Die bereits vorhandenen Rezepte, Drogen, Pflanzen und Einstellungen sind gleichzeitig Beispiele, um z.B. eigene Rezepte zu erstellen.
#
**Einstellungen**
Unter dem Punkt ``language`` kann die Sprach des Plugins verändert werden. Hierbei ist der angegebene Name der Datei, welche im Ordner `languages/` zu finden ist.
Für die deutsche Sprache:
```yaml
language: de
```

Unter dem Punkt ``loadDataAsync`` kann angepasst werden, ob die Daten des Plugins Synchron oder Asynchron geladen werden sollen.
Der Standardwert ist:
```yaml
loadDataAsync: true
```

Unter dem Punkt ``tableTitleArray`` kann angepasst werden, wo der Titel des Labortisches sein soll.

Dabei sind die ersten zwei Werte für die Verschiebung des Unicode-Charakters zuständig, welcher das Bild des Labortisches anzeigt und die anderen zwei für die Verschiebung des eigentlichen Titels.
Der erste Wert ist ein Multiplikator und der zweite ein Subtraktor.
Der dritte Wert ist wieder ein Multiplikator und die vierte ein Additionswert.
Für eine genaue Erklärung, wie die Werte verwendet werden, einfach in den JavaDocs nachschauen.
Der Standardwert ist:
```yaml
tableTitleArray: "-7,-4,12,-2"
```


