## Markup-Syntax
Die Texte werden mit **Asciidoctor Markup Syntax** erstellt. 
* [Kurzübersicht zur AsciiDoc-Syntax](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/)
* [Vergleich zu Markdown](https://docs.asciidoctor.org/asciidoc/latest/asciidoc-vs-markdown/#comparison-by-example)
* [Asciidoc Dokumentation](https://docs.asciidoctor.org/asciidoc/latest/)

### Wichtig: 
Die Zeilenumbrüche in den alten Texten waren „willkürlich“ und durch die Übernahme aus dem Buch bedingt. Für die weitere Bearbeitung und der für später angestrebten Übersetzung sind sie aber hinderlich.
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
Asciidoc erstellt standardmäßig automatisch Anker aus den Überschriften (`= `, `== `, `=== `, bis `====== `) indem es eine ID für diesen Abschnitt vergibt.
Die Überschrift `=== Anker und Querverweise` wird zur ID `_anker_und_querverweise` und dem Anker `[[_anker_und_querverweise]]`. <br>
Näheres siehe auch: https://docs.asciidoctor.org/asciidoc/latest/sections/auto-ids/

Es gilt zu unterscheiden, ob Anker und Querverweis **innerhalb des gleichen Artikels** oder zu einem **weiteren Artikel** verlinken sollen.

#### Verweis innerhalb des selben Artikels
Im ersten Fall wollen wir zu dem Abschnitt "Anker und Querverweise" springen.
Dazu erstellen wir im Text einen Querverweis nach folgendem Schema: <br>
`... beliebiger Text, siehe <<_anker_und_querverweise>> noch mehr Text` beim Rendern wird dies umgewandelt zu:<br>
`... beliebiger Text, siehe Anker und Querverweise noch mehr Text` <br>
Wir können den Referenztext des Ziels auch überschreiben und einen eigenen Text verwenden: <br>
Aus `... siehe auch <<_anker_und_querverweise,Holla, die Waldfee>>` wird `... siehe auch Holla, die Waldfee`. :grin: 

Neben den automatisch erstellten Ankern können wir eigene Anker an einer beliebigen Stelle des Artikels einfügen.
So ein Anker wird mit `[[neuer_anker]]` definiert. 
**Bitte beachten: Der Ankertext darf keine Großbuchstaben und Leerzeichen enthalten!**
Am Ausgangspunkt für den Querverweis im Text muss entsprechend eingefügt werden: `<<neuer_anker>>` oder mit eigenem Alternativtext: `<<neuer_anker,Flußpiraten>>`

#### Verweis/Link zu einem zweiten Artikel
Ein anderer, wenngleich der wesentlich häufigere Fall ist, wenn der Zielpunkt des Ankers in einem anderen Artikel im selben Repository oder ev. sonst wo im Web liegt. Nehmen wir an, der Querverweis ist im Dokument *dokument-a.adoc* definiert und der Zielabschnitt in einem separaten Dokumentaber im selben Ordner, z.B. *dokument-b.adoc*. Dann kommt`xref: ` zum Einsatz. Wenn wir in diesem Fall auf den Abschnitt `==== Modulpositionen` verweisen wollen, so lautet der Querverweis: `xref:dokument-b.adoc#_modulpositionen[Angezeigter Text]`. 
**Zu beachten ist**, dass hier der Eintrag „Angezeigter Text“ für den anzuzeigenden Text steht und **zwingend erforderlich** ist.

#### Zielartikel nicht im selben Ordner
Ist der Zielartikel nicht im selben Ordner, aber im selben Dateisystem, so muss, im Vergleich zum vorherigen Beispiel, nur die Pfadangabe ergänzt werden. Wobei die Pfadangabe immer relativ zum Anker in der Ausgangsdatei anzugeben ist: <br>
`xref:/pfad/zur/datei/dokument-b.adoc#_modulpositionen[Angezeigter Text]`
Angenommen, die Datei *dokument-a.adoc* liegt im Verzeichnis *Ordner-1*, das innerhalb des übergeordneten Verzeichnises *Home* liegt und die Datei *dokument-b.adoc* liegt im Verzeichnis *Ordner-2*, das ebenfalls innerhalb des übergeordneten Verzeichnises *Home* liegt, so lautet bei diesem Beispiel der Querverweis: `xref:../Ordner-2/dokument-b.adoc#_modulpositionen[Angezeigter Text]` <br>
**Hinweis:** Die Angabe von `../` bezeichnet dabei den Rücksprung auf das übergeordnete Verzeichnis.






### Codebeispiele hervorheben


### Textboxen


### Kleine Bemerkungen am Rand (Marginalien)


## Tipps
### Asciidoctor Dateien im Browserfenster darstellen
Für Firefox und Chrome ist die Erweiterung „Asciidoctor.js Live Preview“ verfügbar, mit der es möglich ist, eine Vorschau zu generieren.


