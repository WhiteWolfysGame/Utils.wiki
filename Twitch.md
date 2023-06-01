Eine neue Funktionalität, die ich hinzugefügt habe, sind verschiedene Twitch-Verarbeitungen. Diese wurde im Rahmen eines Projektes erstellt, als ich auf bestimmte Twitch-Aktionen Einfluss nehmen wollte. In diese Klasse habe ich folgende Funktionen definiert, die dabei nützlich waren:

- URL erstellen mit bestimmten Twitch-Scopes, um eine Oauth zu generieren
- vorhandene Oauth setzen, um weitere Funktionen anwenden zu können
  - Stream-Informationen einholen (Stream-Titel, Kategorie, Startzeitpunkt)
  - Liste aller Follower
  - Verbindung mit dem Twitch-Chat aufbauen
    - Nachrichten empfangen und senden
    - Verbindung unterbrechen
  - Name des Oauth-Users zurückgeben