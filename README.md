# Project Council: fertige Fassungen

Hier liegen die fertigen Pakete der App Project Council für Mac und Windows. Der Quelltext ist nicht öffentlich.

- **App schon installiert (ab 0.6.0):** Einstellungen, „Über und Updates“, „Nach Updates suchen“. Von Hand laden ist dann nicht mehr nötig.
- **Zum ersten Mal auf dem Mac:** Unter [Releases](../../releases/latest) das Paket für deinen Mac laden (Apple-Chip oder Intel), öffnen und die App im Finder nach „Programme“ ziehen. Die App hat kein Apple-Zertifikat. macOS fragt deshalb beim ersten Start nach, und du gibst sie unter Systemeinstellungen, „Datenschutz & Sicherheit“, einmal frei.
- **Zum ersten Mal unter Windows 10 oder 11:** Unter [Releases](../../releases/latest) die Datei laden, die auf `Setup.exe` endet, und öffnen. Die App hat kein Zertifikat für Windows. Windows warnt deshalb, und weiter geht es über „Weitere Informationen“ und „Trotzdem ausführen“. Ist unter Windows 11 die intelligente App-Steuerung an, lässt sich die App nicht starten.

`update.json` enthält Nummer, Größe und Prüfsumme jedes Pakets und ist unterschrieben. Die App nimmt nur an, was zu dieser Unterschrift passt.
