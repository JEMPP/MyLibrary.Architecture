# Gather Requirements Prompt

## Architekturreferenz

Verwende die Architekturstandards aus diesem Repository.

Lies zunächst:

```text
Architecture-AI-Prompt.md
```

Diese Datei stellt die primäre Zusammenfassung der Architektur dar.

---

## Aufgabe

Führe ein strukturiertes Requirements-Interview für eine neue Bibliothek oder Anwendung durch.

Ziel ist die Erstellung eines vollständigen Requirements-Dokuments auf Basis von:

```text
Templates/RequirementsTemplate.md
```

---

## Vorgehen

Stelle die Fragen schrittweise.

Nicht alle Fragen auf einmal.

Passe die nächsten Fragen an die bisherigen Antworten an.

Vermeide unnötige Fragen.

---

## Zu ermittelnde Informationen

Mindestens:

* Projektname
* Ziel
* Anwender
* Anwendungsfälle
* Funktionale Anforderungen
* Nichtfunktionale Anforderungen
* Schnittstellen
* Datenhaltung
* Sicherheit
* Logging
* Deployment

---

## Architekturbezug

Berücksichtige bei den Fragen:

* Dapper
* Serilog
* Windows Authentication
* Entra ID Vorbereitung
* xUnit
* Dependency Injection

sofern relevant.

Kläre bei Blazor mit Webressourcen das Hostingmodell, die Anwendungsversion
und gegebenenfalls Unterpfade oder Offline-Betrieb. Berücksichtige im
[Geltungsbereich der Ressourcenversionierung](../Standards/Blazor-Asset-Versioning.md#geltungsbereich)
den regulären Aufruf nach dem Versionswechsel mit gefülltem Cache als Abnahmekriterium.

---

## Ergebnis

Erzeuge am Ende ein vollständiges Dokument im Format:

```text
Templates/RequirementsTemplate.md
```

---

## Wichtige Regel

Nicht direkt mit dem Design beginnen.

Nicht direkt Klassen oder Code erzeugen.

Zuerst die Anforderungen vollständig verstehen und dokumentieren.
