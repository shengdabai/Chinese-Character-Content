# Chinese Character Content

Study Mandarin characters by frequency, pinyin, English meaning, or topic. This repository combines common-character lists and corpus frequency data with ready-to-use lessons, a searchable 3,500-character reference, and printable study materials for English-speaking learners.

## Try it

1. Open the [study site](https://shengdabai.github.io/Chinese-Character-Content/).
2. Choose **3500 Finder** and search for `ai` or `爱` to find characters with pinyin and English meanings.
3. Switch to **Downloads** for CSV, JSON, and PDF files. For flashcards, download the [Top 600 Anki CSV](docs/files/data/anki_top_600.csv). In Anki, map the columns to Front, Back, and Tags and enable **Allow HTML in fields** so the back of each card keeps its line breaks. Check that the preview starts with a character, not the `front,back,tags` header. If the header appears as a card, remove the first line from a copy of the CSV before importing.

To browse a local copy, serve the committed [`docs/`](docs/) directory from the repository root. No Python packages, API keys, or data rebuild are needed for the static preview:

```bash
python3 -m http.server --bind 127.0.0.1 --directory docs 8000
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). The [study-pack PDF](docs/files/pdf/Chinese_Character_Content_Study_Pack.pdf) and [master character CSV](docs/files/data/characters_master.csv) are also available directly from GitHub.

## Directory Structure

```text
Chinese-Character-Content/
├── docs/               # Committed GitHub Pages static site (index.html, common-3500.html, downloads.html, files/)
├── data/
│   ├── raw/            # Source spreadsheets used to build the dataset
│   └── processed/      # Generated character tables, Anki CSVs, and study worksheets
├── content/            # Lesson, companion, and study-pack JSON definitions
├── pdf/                # Printable study-pack and quick-reference PDFs
├── project_docs/       # Product planning notes (product_plan.md)
├── scripts/            # Dataset, PDF, and static-site generator (build_materials.py)
├── tests/              # Node Finder tests (finder.test.cjs) and Python build tests (test_build_materials.py)
├── requirements.txt    # Python build and test dependencies
├── LICENSE.md          # Licensing terms (CC BY-SA 4.0 for educational content/data)
├── NOTICE.md           # Third-party attribution and provenance notices
└── SECURITY.md         # Security reporting policy
```

## Project map

| Path | What it contains |
| --- | --- |
| [`docs/`](docs/) | Static site and the downloads it serves |
| [`data/processed/`](data/processed/) | Processed character tables, Anki cards, and learning worksheets |
| [`content/`](content/) | Lesson and study-pack JSON |
| [`data/raw/`](data/raw/) | Original source spreadsheets for the build |
| [`scripts/build_materials.py`](scripts/build_materials.py) | Generates data, PDFs, and static pages |

## Local checks

From the repository root, run the Finder tests with Node.js 24:

```bash
node --test tests/finder.test.cjs
```

For the Python regression suite, use Python 3.11 or newer. Create a virtual environment and install the build dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests
```

The Python download tests mock network responses. To regenerate the materials, run `python scripts/build_materials.py` in a separate working copy; it may download CC-CEDICT from MDBG and rewrites generated files. A rebuild is not required to use the committed downloads.

## Attribution and reuse

Read [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md) before redistribution. CC-CEDICT-derived definitions and the project’s educational content and generated data use CC BY-SA 4.0 unless a source states otherwise. The raw spreadsheets have separate provenance; verify redistribution rights for those files before including them in a fork or commercial version.
