# GREG_BOT

A client-side RiveScript studio assistant terminal about Greg Kreisman (哥龙), with optional Web Speech API voice input (`MIC`) and text-to-speech (`TTS`).

## Structure

```text
greg-bot/
├── index.html
└── brain/
    ├── personality.rive
    ├── about.rive
    ├── art.rive
    ├── projects.rive
    └── technology.rive

```

## Run Locally

Browsers block `fetch()` over `file://`, so serve the folder over HTTP:

```bash
python3 -m http.server

```

Then open `http://localhost:8000`.

## Voice Notes

- **TTS:** Toggleable via `TTS: OFF` / `TTS: ON` using `window.speechSynthesis`.
- **Speech input:** Toggleable via `MIC: OFF` / `MIC: ON` using `SpeechRecognition` / `webkitSpeechRecognition`. Requires HTTPS or `localhost`; unsupported browsers display `MIC: N/A`.

## Editing Knowledge

Update the matching file in `brain/` and keep `BRAIN_FILES` in `index.html` in sync if you add new `.rive` modules.

```

```
