# Wortarten
Im Deutschen gibt es 10 Wortarten.

Flektierbar (Veränderlich):
- Verben
- Artikel
- Nomen
- Pronomen
- Numerale
- Adjektive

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

# Algorithmus zur Wortbestimmung
## Zerlege den Text
Zerlege den Text in Sätze. Hierzu wird der Text auf die Zeichen .!? durchsucht und dies jeweils als Satzende interpretiert. Die Zeichen werden dabei beim Satz gelassen sodass sie zur weiteren Analyse zur Verfügung stehen.

Anschließend wird der Satz in Wörter aufgetrennt. Als Trennzeichen gelten hier: .!?,()<>"'. Auch hier werden die Trennzeichen als eigene Elemente des Satzes behalten.

## Erstbestimmung mit DB
Jedes Wort oder Satzzeichen wird in der Wort-Datenbank nachgeschlagen und jede mögliche Bedeutung vermerkt. Hiermit bauen wir unseren Optionenbaum auf. Da die Datenbank case-sensitive ist und Substantive einen großen Anfangsbuchstaben haben wird jedes Wort einmal als komplett kleingeschrieben und zusätzlich mit dem ersten Buchstaben großgeschrieben in allen Tabellen gesucht. Das Ergebnis aus der Datenbank ist der jeweilige Typ (z.B. Substantiv genitiv singular).

## Setzen der Anfangsposition
Aus dem Optionenbaum wird für jedes Wort der erste mögliche Eintrag gesetzt. Sowohl für die Wortart als auch für die Deklination bzw. Konjugation wird eine Wahrscheinlichkeit vergeben basierend auf den möglichen Optionen. Wenn für ein Wort also auf Wortartebene fie Option Verb und Artikel verfügbar ist. So wird Verb initisö gewählt aber die Wahrscheinlichkeit beträgt nur 50% dass das richtig ist. Wenn für das Verb jetzt beispielsweise die Konjugation präsens_ich und Imperativ singular möglich ist so wird präsens_ich gesetzt. Aber ebenfalls nur mit einer Wahrscheinlichkeit von 50%.

## Puzzelstunde
Natürlich ist das Ergebnis aus dem setzen der Anfangsposition mit hoher Wahrscheinlichkeit nicht die richtige Bestimmung. Wir ben



