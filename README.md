# Pickerl-Reminder — Releases

Offizieller Release-Kanal der **Pickerl-Reminder** Desktop-App für macOS (Apple Silicon).

Die App wertet Fahrzeugschein-Fotos lokal per KI aus (Ollama), berechnet §57a-Begutachtungstermine und erinnert über den Apple Kalender. Alle Daten bleiben lokal auf dem Mac.

## Download & Installation

1. Unter [Releases](../../releases) die neueste Version herunterladen (`Pickerl-Reminder-x.y.z-arm64.dmg`)
2. DMG öffnen und die App in den Ordner **Programme** ziehen
3. Beim ersten Start: Rechtsklick → **Öffnen** (die App ist nicht notarisiert)

## Update-Benachrichtigung

Die installierte App prüft diesen Release-Kanal automatisch beim Start und zeigt einen Hinweis, wenn eine neuere Version verfügbar ist. Es werden keine Daten übertragen — nur die aktuelle Versionsnummer wird abgerufen.

## Integrität prüfen (optional)

Jede Release-Notiz enthält die SHA-256-Prüfsumme der DMG:

```
shasum -a 256 Pickerl-Reminder-x.y.z-arm64.dmg
```

---

*Der Quellcode wird in einem privaten Repository entwickelt. Dieses Repository enthält ausschließlich Releases.*
