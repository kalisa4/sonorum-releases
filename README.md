<p align="left">
  <img src="assets/icon.svg" width="56" height="56" alt="Sonorum Logo" />
</p>

# Sonorum — Releases

Offizielle Downloads und Updates für **Sonorum** (macOS, Apple Silicon).

- **Website & Handbuch:** [sonorum.dev](https://sonorum.dev)
- **Aktuellste Version direkt laden:** [Sonorum-arm64.dmg](https://github.com/kalisa4/sonorum-releases/releases/latest/download/Sonorum-arm64.dmg)
- **Alle Releases & Changelogs:** [Releases](https://github.com/kalisa4/sonorum-releases/releases)

---

## Was ist Sonorum?

Sonorum ist eine native macOS-App für lokale Vorlesungsmitschriften, strukturierte Lernzettel, Karteikarten, Multiple-Choice-Tests und eine integrierte Kursbibliothek — komplett lokal auf Apple Silicon, ohne Cloud-Upload und ohne Abo.

- **Zero-Audio:** Live-Mitschriften (Mikrofon, System-Audio für Zoom/Panopto und lokales iPhone-Companion) werden direkt im Arbeitsspeicher transkribiert und ohne Tonspur als Text gespeichert.
- **Lokale KI-Modelle:** Cohere Transcribe 2.0, Parakeet Ultra & WhisperKit für Sprache; Apple MLX (`Qwen 3.5 4B/9B`, `Qwen 4 35B-A3B Pro` im Split-Modus, `Ministral 3`, `Gemma 3`) sowie Apple Intelligence für Lernzettel und Aufgaben.
- **Kursbibliothek & Sonorum Kanon (Opt-in):** PDFs, Word-Dateien und Folien direkt in Sonorum lesen; optionaler, streng kursbezogener Fakten- & Normen-Abgleich (RIS, gesetze-im-internet.de, Wikipedia) ohne Übertragung von Transkripttext.
- **Offene Dateien:** Alle Inhalte liegen lokal im Finder; Dateiimporte lassen sich optional mit einem Obsidian-Vault oder als Anki-Karteikarten (`.tsv`) synchronisieren.

## Voraussetzungen

- **macOS 15** oder neuer
- **Apple Silicon** (M1 oder neuer; 16 GB RAM empfohlen für lokale 9B- und 35B-Split-Modelle)

## Installation

1. Lade [Sonorum-arm64.dmg](https://github.com/kalisa4/sonorum-releases/releases/latest/download/Sonorum-arm64.dmg) herunter.
2. Öffne das Image und ziehe **Sonorum.app** in den Ordner **Programme**.
3. Starte **Sonorum** aus dem Programme-Ordner.

> **Hinweis während der Beta-Phase (ohne Apple-Notarisierung):**  
> Falls macOS beim ersten Start eine Sicherheitsmeldung anzeigt, öffne **Systemeinstellungen → Datenschutz & Sicherheit** und klicke ganz unten auf **„Dennoch öffnen“**.

## Automatische Updates

Sonorum prüft beim Start automatisch auf neue Releases in diesem Repository (auch manuell über **Sonorum → Nach Updates suchen…**). Downloads werden vor der Installation verpflichtend per **SHA-256** gegen `SHA256SUMS.txt` verifiziert.

## Prüfsumme manuell überprüfen

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Feedback & Fehler melden

Fehler, Fragen oder Rückmeldungen bitte über [GitHub Issues](https://github.com/kalisa4/sonorum-releases/issues) oder per E-Mail an `support@sonorum.dev`.
