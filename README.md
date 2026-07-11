# AI Humanizer

A desktop app that rewrites AI-generated text to read naturally and pass AI-detection tools like GPTZero and Originality.ai — with drag-and-drop batch processing and tunable tone/intensity controls.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![CustomTkinter](https://img.shields.io/badge/UI-CustomTkinter-1DFF83)
![Groq](https://img.shields.io/badge/LLM-Groq-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## What it does

- **Drag-and-drop or file picker** — drop `.txt`/`.pdf` files directly onto the app, or browse for them
- **Batch processing** — humanize multiple files at once, processed concurrently rather than one at a time
- **Tone control** — Casual or Academic, each with distinct writing-style instructions
- **Intensity control** — Light, Medium, or Heavy, ranging from light touch-ups to full rewrites
- **PDF and TXT support** — text is extracted automatically regardless of source format
- **Two-pass refinement on Heavy intensity** — runs a second cleanup pass through a different model specifically to catch any remaining "AI-sounding" phrasing the first pass missed

## The interesting part: prompt engineering, not just an API call

The core of this project isn't "send text to an LLM" — it's a carefully tuned system prompt that encodes specific, testable rules for what makes writing sound human rather than machine-generated:

- Enforces **aggressive sentence-length variance** (no more than 3 similar-length sentences in a row)
- **Bans a specific list of AI-tell words** — delve, crucial, furthermore, multifaceted, and others that detection tools flag as LLM fingerprints
- Requires **contractions**, occasional sentence starters like "And" or "But", and natural filler phrases ("honestly", "to be fair", "kind of")
- Deliberately introduces **structural imperfection** — humans don't organize every paragraph perfectly, so neither should the output
- **Absolute constraints** to prevent the rewrite from drifting: no new facts added, no key points removed, output only the rewritten text with no commentary

For Heavy intensity specifically, the output is routed through a **second model pass** (`gpt-oss-20b` after the initial `gpt-oss-120b` pass) whose only job is to catch anything that still reads as AI-written — a two-stage quality check rather than a single-shot generation.

## Architecture

```
main.py                    → UI (CustomTkinter + tkinterdnd2) + file handling + threading
modules/
 ├─ humanizer.py            → Groq API calls, tone/intensity prompt mapping, two-pass logic
 ├─ sys_prompt.py           → The core system prompt encoding human-writing rules
 └─ text_extractor.py       → PDF (PyPDF2) and TXT text extraction
assets/                     → UI images (header, buttons, icons)
```

**Concurrency:** file processing uses `ThreadPoolExecutor` capped at `min(len(file_paths), os.cpu_count())` workers, so a batch of files is humanized in parallel rather than sequentially — and the whole batch runs on a background thread so the UI stays responsive throughout.

**Drag-and-drop parsing:** dropped file paths (which can include spaces and brace-wrapped multi-word paths from `tkinterdnd2`) are parsed manually in `clean_path()` and filtered down to only `.pdf`/`.txt` extensions before being queued.

## Tech Stack

| Layer | Tool |
|---|---|
| UI | CustomTkinter + tkinterdnd2 (drag-and-drop) |
| LLM | Groq (`gpt-oss-120b` / `gpt-oss-20b`) |
| PDF parsing | PyPDF2 |
| Concurrency | `ThreadPoolExecutor` + `threading` |

## Installation

```bash
git clone https://github.com/KaisoX24/AI-Humanizer.git
cd AI-Humanizer
pip install -r requirements.txt
```

Create a `.env` file in the project root with your Groq API key:
```
GROQ_API_KEY=your_key_here
```

Then run:
```bash
python main.py
```

## Usage

1. Drag and drop `.txt`/`.pdf` files onto the upload area, or click to browse
2. Click the config button to set tone (Casual/Academic) and intensity (Light/Medium/Heavy)
3. Click Humanize and choose a save location
4. Humanized versions are saved as `humanized_<original_filename>.txt`

## Known Limitations / Roadmap

- `text_extractor.py` uses bare `except` clauses that silently swallow extraction errors — a failed PDF parse currently returns a placeholder string instead of surfacing the actual error, which could pass broken content straight into the humanizer
- Windows-specific paths (`assets//icon.png`, `assets//header.png`) mean the app currently targets Windows only
- No progress indicator during batch runs beyond the final completion popup
- Potential next step: surface per-file status (similar to the progress rows in the Downloader project) instead of a single blocking wait

## License

MIT
