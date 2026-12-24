# Dialect: Accent-Robust Speech Recognition

Fine-tune Whisper on under-represented English accents and quantify WER gaps across demographic slices. Covers LoRA on encoder-decoder ASR, data sampling strategy, and honest per-accent error reporting.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Speech recognition works worse for some accents, and an average error rate hides it.

| | |
|---|---|
| **Input** | English speech audio |
| **Output** | transcript, with error rates per accent |
| **Category** | Speech |
| **Difficulty** | Expert |

## Planned work

1. **Build slices**
2. **Baseline**
3. **Fine-tune**
4. **Re-measure**

The end product: a transcription demo and per-accent report.

## Data

Mozilla Common Voice with self-reported accent labels, downloaded from Mozilla's site (the Hugging Face copy no longer hosts the audio).

- <https://commonvoice.mozilla.org/en/datasets>
- <https://datacollective.mozillafoundation.org/datasets>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd dialect-accent-robust-speech-recognition
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, transformers, PEFT, datasets, jiwer, Gradio

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
