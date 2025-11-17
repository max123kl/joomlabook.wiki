# Dokumente erstellen
## Markup-Syntax
Die Texte werden mit **Asciidoctor Markup Syntax** erstellt. 
* [Kurzübersicht zur AsciiDoc-Syntax](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/)
* [Vergleich zu Markdown](https://docs.asciidoctor.org/asciidoc/latest/asciidoc-vs-markdown/#comparison-by-example)
* [Dokumentation](https://docs.asciidoctor.org/asciidoc/latest/)

### Wichtig: 
Die Zeilenumbrüche in den alten Texten waren "willkürlich" und durch die Übernahme aus dem Buch bedingt. Für die weitere Bearbeitung und der für später angestrebten Übersetzung sind sie aber hinderlich.
**Deshalb sollte pro Zeile jetzt nur ein vollständiger Satz geschrieben werden.** 

Gewünschter, manueller Zeilenumbruch ist mit ` + ` zu setzen. <br>
Für Alternativen siehe auch: https://docs.asciidoctor.org/asciidoc/latest/blocks/hard-line-breaks/

Eine Leerzeile definiert das Absatzende.

### Automatisiertes Inhaltsverzeichnis (ToC) und Stichwortverzeichnis (Index) erstellen
**Standardmäßig** wird das Inhaltsverzeichnis automatisch aus den **h1** und **h2** Überschriften generiert, kann aber auch anders konfiguriert werden. <br>
Siehe auch: https://docs.asciidoctor.org/asciidoc/latest/toc/

**Einträge für das Stichwortverzeichnis müssen manuell gesetzt werden.** Es ist möglich, mehrstufige Stichworte anzulegen. <br>
Ein **primärer Eintrag** wird am Anfang eines Absatzes in einer separaten Zeile wie folgt erstellt: `((Stichwort))`. <br>
Soll **ein Stichwort der Ebene 2 oder 3** erstellt werden, so geschieht das mit `(((Stichwort, 2. Ebene, 3. Ebene)))`. <br>
Diese Variante kann, wie vor, sowohl am Anfang des Absatzes als auch *Inline* innerhalb einer Zeile platziert werden. <br>
Für Alternativen siehe auch: https://docs.asciidoctor.org/asciidoc/latest/sections/user-index/#index-terms

### Anker und Querverweise
Asciidoc erstellt standardmäßig automatisch Anker aus den Überschriften (`= `, `== `, `=== ` usw.) indem es eine ID für diese Sektion vergibt.
Die Überschrift `=== Anker und Querverweise` wird zur ID `_anker_und_querverweise`. <br>
Näheres siehe auch: https://docs.asciidoctor.org/asciidoc/latest/sections/auto-ids/



Es gilt zu unterscheiden, ob Anker und Querverweis innerhalb des gleichen Artikels oder zu einem weiteren Artikel verlinken sollen.


### Codebeispiele


### Textboxen


### Kleine Bemerkungen am Rand (Marginalien)


# Screenshots und Grafiken