# Wortarten
Im Deutschen gibt es 10 Wortarten.

Flektierbar (Veränderlich):
- Verben
- Artikel
- Nomen
- Pronomen
- Numerale
- Adjektive
  - Attributiv: Kasus + Numerus des Nomens
  - Prädikativ: ist <lemma>: Der Baum ist alt.
  - Nominalisiert: Wird wie ein Nomen gebraucht (auch erster Buchstabe Groß)
  - Steigerunsformen:
    - Positiv
    - Komparativ
    - Superlativ

Nicht Flektierbar (Unveränderlich):
- Adverbien
- Interjektionen
- Konjunktionen
- Präpositionen

## Verben
Verben werden konjugiert. Es wird zwischen starken und schwachen Verben unterschieden. Da es hier zu viele Sonderregeln gibt sind alle Konjugationen eines Verbs in der Sprach-Datenbank hinterlegt.

## Artikel
Alle Formen stehen in der Sprach-Datenbank

## Nomen
Alle Formen stehen in der Sprach-Datenbank

## Pronomen
Alle Formen stehen in der Sprachdatenbank

## Numerale
Alle Formen stehen in der Sprachdatenbank

## Adjektive
Hier steht nur der jeweilige lemma in der Datenbank. Alle deklinierten Formen müssen hergeleitet beziehungsweise Rückgeformt werden.

### Arten der Änderung
tbd

# Satzteile
Im Deutschen gibt es 4 Typen von Satzteilen:
- Subjekt
- Prädikat
- Objekt
  - Nominativ
  - Dativ
  - Genitiv
  - Akkusativ
- Adverbialbestimmung

Appositionen sind Nominalphrasen, die postnominal als Supplemente einer Nominalphrase eingesetzt werden können, mit der sie meist in Numerus und Kasus übereinstimmen.
Ludwig Wittgenstein, Spross einer reichen Industriellenfamilie

Appositionen wirken stets als nicht-restriktive Zusatzinformationen. Sie unterscheiden sich darin von Namensbestandteilen wie

Karl der Große
Heinrich der Achte
die restriktiv zu interpretieren sind.

Andere Bezeichnungen
Beisatz, Hauptwortbeifügung

# Algorithmus zur Wortbestimmung
## Zerlege den Text
Zerlege den Text in Sätze. Hierzu wird der Text auf die Zeichen .!? durchsucht und dies jeweils als Satzende interpretiert. Die Zeichen werden dabei beim Satz gelassen sodass sie zur weiteren Analyse zur Verfügung stehen.

Anschließend wird der Satz in Wörter aufgetrennt. Als Trennzeichen gelten hier: .!?,()<>"'. Auch hier werden die Trennzeichen als eigene Elemente des Satzes behalten.

## Erstbestimmung mit DB
Jedes Wort oder Satzzeichen wird in der Wort-Datenbank nachgeschlagen und jede mögliche Bedeutung vermerkt. Hiermit bauen wir unseren Optionenbaum auf. Da die Datenbank case-sensitive ist und Substantive einen großen Anfangsbuchstaben haben wird jedes Wort einmal als komplett kleingeschrieben und zusätzlich mit dem ersten Buchstaben großgeschrieben in allen Tabellen gesucht. Das Ergebnis aus der Datenbank ist der jeweilige Typ (z.B. Substantiv genitiv singular).

## Setzen der Anfangsposition
Aus dem Optionenbaum wird für jedes Wort der erste mögliche Eintrag gesetzt. Sowohl für die Wortart als auch für die Deklination bzw. Konjugation wird eine Wahrscheinlichkeit vergeben basierend auf den möglichen Optionen. Wenn für ein Wort also auf Wortartebene fie Option Verb und Artikel verfügbar ist. So wird Verb initisö gewählt aber die Wahrscheinlichkeit beträgt nur 50% dass das richtig ist. Wenn für das Verb jetzt beispielsweise die Konjugation präsens_ich und Imperativ singular möglich ist so wird präsens_ich gesetzt. Aber ebenfalls nur mit einer Wahrscheinlichkeit von 50%.

## Puzzelstunde
Natürlich ist das Ergebnis aus dem setzen der Anfangsposition mit hoher Wahrscheinlichkeit nicht die richtige Bestimmung. Wir benötigen einen Algorithmus der die richtigen Zweige aus dem Baum auswählt. Konkrekt heißt das, dass das Confidence-Level im Idealfall für alle Wörter 100% erreichen soll. Um entscheiden zu können welche Zweige am ehesten die richtigen sind werden Regeln benötigt. Diese Regeln definieren in erster Linie was womit wie zusammen passt. Ein Beispiel: Nach unbestimmter Artikel plural muss wenigstens Substantiv Plural folgen (potentiell mit adjektiven dazwischen). Es kann aber z.B. kein Verb folgen.
Diese Regeln konnen kein erreichen von 100% Confidence garantieren. Allerdings sorgen sie für einen Ausschluss aller Optionen die keinen Sinn machen. Daher bleibt am Ende eine Anzahl an Kombinationsmöglichleoten übrig die dann auf den weiteren Abstraktionsebenen berücksichtigt werden müssen und eventuell weiter reduziert werden können.

Zusammengefasst: Unser Puzzlealgorithmus hat das Ziel das Confidencelevel für jedes Wort sowohl für Wortart als auch für Deklination/Konjugation soweit wie möglich zu erhöhen. Einträge die 100% erreicht haben werden als abgeschlossen betrachtet. Es werden Iterationen durchgeführt bis der Algorithmus in einer Iteration keine Änderung mehr vorgenommen hat. 
Achtung: Zusätzlich muss ein Max Iteration eingeführt werden um Sprünge um zwei Lösungswegen die zu einer Endlosschleife führen zu vermeiden.
Die Regeln werden in einer Datenbank formuliert. Hierzu muss eine Beschreibungssprache für diese Regeln  entwickelt und entsprechend implementiert werden.

# Regeln
- Ein Punkt steht immer am Ende eines Satzes
- Ein Ausrufezeichen steht immer am Ende eines Satzes
- Ein Fragezeichen steht immer am Ende eines Satzes
- Jedes andere Zeichen außer Punkt, Ausrufezeichen und Fragezeichen steht nie am Ende eines Satzes.
- Außer als erstes Wort im Satz sind Adjektive immer klein geschrieben
- Substantive sind immer groß geschrieben.
- Außer als erstes Wort im Satz sind Adverbien immer klein geschrieben.
- Das Imperativ Verb steht immer als erstes im Satz.
- Nur beim Imperativ Höflichkeitsform wird das Personalpronomen genannt.
- Eigennamen sind entweder Unbekannte Wörter oder Wörter in < bis >

# Abgeleitete Beschreibungselemente
## Satzposition
- Anfang
- Ende
- Irgendwo im Satz
- Ein Wort vorher
- Ein Wort nachher
- Irgendwo vorher
- Irgendwo nachher
## Wortschema
Regexunterstützung
## 

# Anwendung der Regeln
Die Regeln werden als Aussagen hinterlegt. Auf jeden Satz werden die Regeln angewendet. Wenn die Aussage wahr ist dann muss keine Änderung erfolgen.

## Prädikatenlogik
Für die einfachen Regeln wird die Prädikatenlogik verwendet. Hierfür wird eine Grammatik-SQL-DB angelegt mit einer Tabelle in der jede Regel als ein Tabelleneintrag eingetragen ist.

Folgende Syntax wird innerhalb der Regeln verwendet:
- && und
- || oder
- () zur Priorisierung
- ! negiert/nicht
- <Wortart>:<Typ> Art des Wortes
- Pos:<PosDetail> Position im Satz. Pos Detail kann hierbei folgende Werte annehmen.
  - [ Anfang
  - ] Ende
  - [*] Jede Position
  - [*| Jede Position vor dem aktuellen Wort.
  - |*] Jede Position nach dem aktuellen Wort.
  - | Aktuelle Position
  - .| Direkt vor dem aktuellen Wort
  - |. Direkt hinter dem aktuellen Wort