# Hassaniya Clip Sorter

A one-page tool for labelling short voice clips as Hassaniya or not. It is a static
site: no server, no database, no accounts. Everything runs in the browser.

Built to triage a corpus of WhatsApp voice messages before human transcription, so
that only genuine Hassaniya speech reaches the (slow, expensive) transcription stage.

## What a sorter does

1. Opens the link and types their name.
2. Listens to each clip, which plays automatically.
3. Presses one of three buttons: **Hassaniya ✓**, **Skip ✗**, or **Not Sure ?**
4. When finished, clicks **Results** → **Download My Results** and sends back the CSV.

Progress saves automatically in the browser. Closing the tab and returning later
resumes at the next unsorted clip.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `H` | Hassaniya |
| `S` | Skip |
| `N` | Not Sure |
| `R` | Replay clip |
| `Space` | Play / pause |
| `U` or `Backspace` | Undo last decision |

## Working with several people

Each person enters their own name. Decisions are stored per name, so two people
using the same phone or laptop keep separate progress. Everyone sorts the same 500
clips in the same order, which makes overlapping labels useful: agreement between
sorters is a signal of clip quality, disagreement flags the hard cases.

Each person downloads their own `sorting-results-<name>.csv`. Merge them yourself.

## Output format

`sorting-results-<name>.csv`

| Column | Notes |
|---|---|
| `filename` | e.g. `wa_0006.wav` — matches `whatsapp-clips.csv` in the parent project |
| `duration` | seconds, 2 decimals |
| `source_chat` | which chat export the clip came from |
| `label` | `hassaniya`, `skip`, or `not_sure` |
| `sorted_by` | the name entered by the sorter |
| `timestamp` | ISO 8601, when the decision was made |

The filename column deliberately uses the `.wav` name rather than the `.ogg` served
here, so results join directly against the main corpus CSV.

The file is written with a UTF-8 byte-order mark so Arabic text and emoji in
`source_chat` display correctly when opened in Excel.

## Contents

```
index.html    the entire application (HTML, CSS, JS inline)
clips.js      the 500-clip manifest: filename, duration, source chat
audio/        500 Opus-encoded clips, ~28 MB
```

The batch is balanced across source chats so no single speaker dominates: an equal
share per chat, with any shortfall from smaller chats redistributed among the rest.

## Running it locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly from disk also
works, since the clip manifest is a `<script>` file rather than a `fetch()`.

## Regenerating the batch

From the parent project:

```bash
python3 select_batch.py
```

Adjust `BATCH_SIZE` or `SEED` at the top of that script to draw a different batch.

## A note on the audio

These clips are personal voice messages. Anywhere this site is deployed publicly,
the audio is downloadable by anyone with the URL. Consider who is on the recordings
before publishing.
