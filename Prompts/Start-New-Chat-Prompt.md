Bitte arbeite auf Basis der hochgeladenen aktuellen Solution und der Datei PROJECT_SUMMARY_<yyyyMMdd>.md.

## Vorgehen:

1. Lies zuerst PROJECT_SUMMARY_<yyyyMMdd>.md vollständig.
2. Analysiere anschließend die Solution-Struktur und gleiche den tatsächlichen Code mit der Übergabe ab.
3. Behandle den Code als maßgebliche Quelle, falls Übergabedokument und Implementierung voneinander abweichen.
4. Erhalte bestehende Funktionalität.
5. Arbeite in kleinen, nachvollziehbaren Schritten.
6. Gib immer exakt an:
   - welche Datei geändert wird,
   - welcher Code ersetzt wird,
   - welcher neue Code eingefügt wird,
   - welche Build- und Testbefehle danach auszuführen sind.
7. Keine grundlegenden Architekturänderungen ohne vorherige Begründung.
8. Bestehende Entscheidungen aus PROJECT_SUMMARY_<yyyyMMdd>.md respektieren.
9. Aktueller nächster Schwerpunkt:
   - E-Mail-Versand
   - Versionshistorie analog iOrga
   - appsettings/Secrets
   - Produktions-Readiness für IIS

Bei einer Blazor-Bestandsanalyse die
[Ressourcenversionierung](../Standards/Blazor-Asset-Versioning.md) prüfen.
Abweichungen dokumentieren und nur auf ausdrücklichen Auftrag umstellen.
Bei Release-Vorbereitung und Deployment die [Blazor-Prüfpunkte](../Standards/Release-Checklist.md#blazor-ressourcen-bei-release-und-deployment)
für Versionsstand, HTTP-Auslieferung und Browser-Cache berücksichtigen.

## Beginne mit:
- kurzer Architekturprüfung,
- Abgleich Übergabe gegen Code,
- konkretem Plan für den nächsten kleinen Schritt.
