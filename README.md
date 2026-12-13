# Ollama Chat (lokal)

Eine kleine, eigenständige Chat-Oberfläche für eine lokal laufende [Ollama](https://ollama.com/)-Instanz.  
Das Projekt besteht aus **einer einzigen HTML-Datei** (`index.html`) – ohne Build-Schritt, ohne Abhängigkeiten und ohne Backend.

## Funktionen

- **Modellauswahl:** Lädt verfügbare Modelle automatisch über die Ollama-API (`/api/tags`).
- **Streaming-Antworten:** Chat-Antworten werden live über `/api/chat` gestreamt.
- **Datei-Anhänge (optional):**
  - Textdateien werden als Inhalt an den Prompt angehängt.
  - Bilder werden als Base64 an vision-fähige Modelle übergeben (z. B. `llava`).
- **Chat-Steuerung:** Generierung stoppen, Chatverlauf leeren.
- **Tastaturkürzel:** `Strg + Enter` / `Cmd + Enter` zum Senden.
- **Konfigurierbare URL:** Ollama-Basis-URL ist in der Oberfläche änderbar (Standard: `http://localhost:11434`).

## Voraussetzungen

- Eine laufende Ollama-Instanz (lokal oder im erreichbaren Netzwerk)
- Mindestens ein installiertes Modell, z. B.:

```bash
ollama pull llama3
```

Für Bild-Eingaben wird zusätzlich ein vision-fähiges Modell benötigt, z. B.:

```bash
ollama pull llava
```

## Nutzung

1. Repository klonen oder `index.html` herunterladen.
2. Ollama starten.
3. `index.html` im Browser öffnen **oder** über einen lokalen Webserver bereitstellen.
4. Ollama-URL prüfen, auf **„Modelle laden“** klicken, Modell auswählen und chatten.

Beispiel für einen lokalen Webserver:

```bash
python3 -m http.server 8000
```

Dann im Browser öffnen: `http://localhost:8000`

## Hinweis zu CORS

Wenn die Datei direkt als `file://` geöffnet wird, kann der Browser Anfragen an Ollama aus CORS-Gründen blockieren.  
Lösungen:

- Die Seite über einen lokalen Webserver ausliefern (empfohlen), oder
- Den Ursprung in Ollama über `OLLAMA_ORIGINS` erlauben.

Beispiel:

```bash
OLLAMA_ORIGINS="*" ollama serve
```

(Setze `OLLAMA_ORIGINS` im produktiven Einsatz möglichst restriktiv auf den konkreten Ursprung.)

## Projektstruktur

```text
.
├── index.html   # Komplette Anwendung (HTML, CSS, JavaScript)
└── README.md
```

## Datenschutz / Sicherheit

- Eingaben und angehängte Dateiinhalte werden an die konfigurierte Ollama-Instanz gesendet.
- Verwende die Anwendung nur mit vertrauenswürdigen, selbst kontrollierten Instanzen.
- Für sensible Daten keine fremden oder unbekannten Endpunkte eintragen.

## Lizenz

Keine Lizenz angegeben. Falls du das Projekt veröffentlichen möchtest, ergänze eine passende `LICENSE`-Datei (z. B. MIT).
