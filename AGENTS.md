# Sicherheitsregeln für Intervals.icu-Aktionen

## Verfügbare MCP-Server

- `intervals-official`: offizieller Intervals MCP Connector
  (`https://mcp.intervals.icu/mcp`, OAuth-Anmeldung, kein API-Key). Bevorzugt
  für Analysen, Kalender, Bibliothek und Einstellungen verwenden.
- `shadowcoach-intervals`: lokaler Fallback-Server (`scripts/intervals_mcp.py`,
  API-Key in `.env`). Nur nutzen, wenn der offizielle Connector nicht verfügbar
  ist oder ein benötigtes Feld fehlt.

## Regeln für den lokalen Server `shadowcoach-intervals`

- Behandle API-Aufrufe als nicht lesend, wenn ihre HTTP-Methode nicht `GET` ist.
- Rufe `intervals_api_request` für eine nicht lesende Anfrage niemals direkt auf:
  Verwende zuerst `ask_user`, um Methode, API-Pfad, Parameter und Nutzdaten in
  einer Sicherheitsabfrage zu nennen und warte auf eine ausdrückliche
  Bestätigung für genau diese Anfrage. Frage nicht nur im Fließtext.
- Eine frühere allgemeine Bitte, eine Vermutung, eine Zustimmung des Agenten oder
  eine Bestätigung für eine andere Anfrage gilt nicht als Freigabe. Bei geänderten
  Methoden, Pfaden, Parametern oder Nutzdaten ist erneut nachzufragen.
- Bei Ablehnung, unklarer Antwort oder fehlender Möglichkeit zur Sicherheitsabfrage
  darf der API-Aufruf nicht ausgeführt werden.
- Der MCP-Server verlangt zusätzlich eine Elicitation-Bestätigung. Ist diese
  Funktion im MCP-Client nicht verfügbar, muss der Aufruf fehlschlagen; die
  Sicherheitsabfrage darf nicht umgangen werden.

## Regeln für den offiziellen Connector `intervals-official`

- Lesende Werkzeuge (Aktivitäten, Wellness, Fitness, Power-Kurve usw.) dürfen
  ohne Rückfrage genutzt werden.
- Jedes Werkzeug, das Daten ändert, anlegt, verschiebt oder löscht (Kalender,
  Aktivitäten, Einstellungen, Bibliothek, Coaching-Datei, Saisonplanung), darf
  erst nach einer Sicherheitsabfrage per `ask_user` aufgerufen werden. Nenne
  Werkzeug, Ziel, Datum und Nutzdaten und warte auf ein ausdrückliches Ja für
  genau diese Änderung. Bei Änderungen erneut fragen.
- Die Bestätigungsdialoge des Connectors (Löschen, Einstellungen, Sammel-
  änderungen) sind eine zusätzliche Prüfung und ersetzen die Rückfrage nicht.
- Zahlen stammen aus Intervals.icu und werden zitiert, nicht neu berechnet.
  Eigene Berechnungen oder Interpretationen als solche kennzeichnen.
- Activities aus Strava liefern nur das Datum; Lücken in den Daten nicht
  auffüllen oder raten.
- Der Connector benötigt einen Intervals.icu-Supporter-Account. Nach Updates
  kann ein einmaliges erneutes Verbinden nötig sein.
