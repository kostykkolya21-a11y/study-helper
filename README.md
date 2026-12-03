# Study helper

A small local study helper for Mykola Kostiuk's portfolio (master's student at DTEU, Faculty of Information Systems and Technologies). It stores short notes on disk and can print a simple quiz or a short explanation.

This is the first increment: a working command-line tool. There are no accounts, no cloud account, and no database. Notes live in a JSON file inside this project.

Hub (`../hub-core`) is optional. If it is configured, `quiz` may ask the model to generate short questions from your notes, and `explain` may print a short paragraph. If Hub, Ollama, or an API is missing — or if you pass `--no-hub` — the same commands still work from local cards (bullets or a `cards:` section in the note) and exit successfully. If a note has no cards yet, `quiz` prints a clear message and still exits with code 0.

## How it fits together

```mermaid
flowchart LR
    CLI["studyhelper CLI"] --> Store["data/notes.json"]
    Sample["data/sample_notes.json"] -.->|"first run seed"| Store
    CLI --> Quiz["quiz / explain"]
    Quiz -->|"optional"| Hub["Hub ModelClient"]
    Hub --> Ollama["Local Ollama"]
    Hub --> API["OpenAI-compatible API"]
    Quiz -->|"fallback"| Cards["Local cards from bullets or a cards: section"]
```

- The live store is `data/notes.json` (gitignored). The first time you run a command against the default path, it is copied from `data/sample_notes.json`.
- Pass `--data <file>` to use another JSON file (tests do this).
- This tool never starts Ollama and never talks to a paid API unless you run `quiz` or `explain` without `--no-hub` and Hub is already configured in `../hub-core/.env`.

## Setup

You need Python 3.11+ (3.11 is already used on this machine).

```text
cd C:\Users\kosty\Documents\portfolio\study-helper
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

On macOS/Linux, activate with `source .venv/bin/activate`.

`requests` and `python-dotenv` are listed here because optional Hub use imports `hub-core` from source, not as an installed package. You can leave `.env` almost empty; the CLI works without Hub.

If you want the optional Hub questions or explanation, configure `../hub-core/.env` as described in that project's README (`HUB_MODEL_MODE=local` or `api`). You can also set `STUDY_DISABLE_HUB=1` here, or pass `--no-hub`, to skip Hub even when it is configured.

## CLI examples

From this directory:

```text
python -m studyhelper list
python -m studyhelper show 1
python -m studyhelper add --title "DNS records" --body "An A record points a name to an IPv4 address." --tag networking
python -m studyhelper list --tag http
python -m studyhelper quiz --no-hub
python -m studyhelper quiz --topic "Git basics" --count 3 --no-hub --self-check
python -m studyhelper explain 1 --no-hub
```

- `add` requires `--title` and `--body`. Repeat `--tag` to attach more than one tag. Markdown bullets in the body (`- term — definition`) become local quiz cards.
- `list` prints id, title, and tags. `--tag` is case-insensitive.
- `show <id>` prints the full note. A missing id exits with a short error.
- `quiz` uses all notes, or one note if you pass `--topic` (id or title). `--self-check` also prints answers. `--no-hub` forces the local-card fallback.
- You can also put a `cards:` block in the body:

```text
cards:
Q: What does git init do?
A: Create a new repository in the current folder.
```

- `explain <id>` prints a Hub paragraph when Hub is available, otherwise the stored note. `--no-hub` always prints the stored note.

## Where notes are stored

```text
data/
  sample_notes.json   Committed starter notes (HTTP status codes, Git basics)
  notes.json          Live store, gitignored, seeded from the sample on first use
```

Each note has an integer `id`, a `title`, a `body`, optional `bullets`, and optional `tags`. The sample notes are generic study cards — not personal university data and not copied lecture text.

## Tests

Tests use a temporary JSON file and the committed sample. They do not start Ollama or call a live paid API.

```text
python -m unittest discover -s tests -v
```

## Security

- Put API keys only in `.env` or in `../hub-core/.env`. Both patterns are gitignored. `.env.example` has empty placeholders only.
- `data/notes.json` is gitignored because it may contain personal study material. Keep only generic samples in `data/sample_notes.json`.

## Project layout

```text
study-helper/
  studyhelper/          Package (store, quiz, explain, CLI)
  data/                 Sample notes; live notes.json is gitignored
  tests/                Unit tests with mocks, no live network
  .env.example          Optional Hub overrides
  requirements.txt      python-dotenv and requests
  README.md             This file
```

## TODO (not in this increment)

- **Spaced repetition** — schedule cards and track which ones are due.
- **Telegram hook** — expose add / quiz / explain through the existing telegram-helper bot.
- **File import** — load notes from a markdown or text file.
