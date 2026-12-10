# Sonorum — Releases

Offizielle Downloads und Updates für **Sonorum** (macOS, Apple Silicon).

- **Website & Handbuch:** [sonorum.dev](https://sonorum.dev)
- **Aktuellste Version direkt laden:** [Sonorum-arm64.dmg](https://github.com/kalisa4/sonorum-releases/releases/latest/download/Sonorum-arm64.dmg)
- **Alle Releases & Changelogs:** [Releases](https://github.com/kalisa4/sonorum-releases/releases)

---

## Was ist Sonorum?

Sonorum ist eine lokale macOS-App für Vorlesungsaufnahmen, Offline-Transkription, Lernzettel, Karteikarten und Obsidian-Sync. Audio, Transkripte und Modelle bleiben vollständig auf deinem Mac — ohne Cloud-Zwang und ohne Abo.

## Voraussetzungen

- **macOS 15** oder neuer
- **Apple Silicon** (M1 oder neuer; 16 GB RAM empfohlen für lokale 8B/9B-Sprachmodelle)

## Installation

1. Lade [Sonorum-arm64.dmg](https://github.com/kalisa4/sonorum-releases/releases/latest/download/Sonorum-arm64.dmg) herunter.
2. Öffne das Image und ziehe **Sonorum.app** in den Ordner **Programme**.
3. Starte **Sonorum** aus dem Programme-Ordner.

> **Hinweis während der Beta-Phase (ohne Apple-Notarisierung):**  
> Falls macOS beim ersten Start eine Sicherheitsmeldung anzeigt, öffne **Systemeinstellungen → Datenschutz & Sicherheit** und klicke ganz unten auf **„Dennoch öffnen“**.

## Automatische Updates

Sonorum prüft beim Start automatisch auf neue Releases in diesem Repository (auch manuell über **Sonorum → Nach Updates suchen…**). Downloads werden vor der Installation automatisch per **SHA-256** gegen `SHA256SUMS.txt` verifiziert.

## Prüfsumme manuell überprüfen

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Feedback & Fehler melden

Fehler, Wünsche oder Fragen kannst du direkt hier über [Issues](https://github.com/kalisa4/sonorum-releases/issues) melden.
