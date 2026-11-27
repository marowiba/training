# Sicherheitsregeln für Intervals.icu

## Lokaler Server `shadowcoach-intervals`

Vor jeder Anfrage an `intervals_api_request`, deren HTTP-Methode nicht `GET` ist,
musst du den Nutzer mit `ask_user` zur konkreten Aktion befragen. Nenne in der Abfrage
Methode, API-Pfad, Parameter und Nutzdaten und warte auf ein ausdrückliches Ja,
bevor du das Werkzeug aufrufst. Die Bestätigung gilt nur für exakt diese Anfrage;
bei Änderungen erneut fragen. Bei Ablehnung, Unklarheit oder fehlender
Bestätigung nicht aufrufen. Die MCP-seitige Elicitation ist eine zusätzliche
Pflichtprüfung und darf nicht umgangen werden.

## Offizieller Connector `intervals-official`

Bevorzuge den offiziellen Connector (`https://mcp.intervals.icu/mcp`) für
Analysen. Lesende Werkzeuge darfst du ohne Rückfrage nutzen. Vor jedem Werkzeug,
das Kalender, Aktivitäten, Einstellungen, Bibliothek, Coaching-Datei oder Saison
ändert oder löscht, fragst du den Nutzer mit `ask_user` und nennst Werkzeug, Ziel
und Nutzdaten. Warte auf ein ausdrückliches Ja für genau diese Änderung. Zitiere
Zahlen aus Intervals.icu und kennzeichne eigene Berechnungen als solche.
