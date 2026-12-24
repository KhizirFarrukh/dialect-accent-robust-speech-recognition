# Accent-Robust Speech Recognition

**Project name:** Dialect
**Category:** Speech
**Difficulty:** Expert

## Overview

Fine-tune Whisper on under-represented English accents and quantify WER gaps across demographic slices. Covers LoRA on encoder-decoder ASR, data sampling strategy, and honest per-accent error reporting.

## Motivation

Speech recognition works worse for some accents, and an average error rate hides it.

## Problem definition

- **Input:** English speech audio
- **Output:** transcript, with error rates per accent

## Data

Mozilla Common Voice with self-reported accent labels, downloaded from Mozilla's site (the Hugging Face copy no longer hosts the audio).

- <https://commonvoice.mozilla.org/en/datasets>
- <https://datacollective.mozillafoundation.org/datasets>

## Approach

- **Build slices:** Normalise accent labels and split by speaker.
- **Baseline:** Evaluate pretrained Whisper per accent.
- **Fine-tune:** LoRA with balanced sampling.
- **Re-measure:** Gaps before and after, checking no group gets worse.

**Models compared:** Pretrained Whisper small, LoRA fine-tuned, balanced-sampling variant.

## How success is measured

WER and CER per accent with bootstrap intervals over speakers.

## Challenges

- Self-reported labels are messy and sparse.
- Privacy.

## Deliverable

A transcription demo and per-accent report.

## Technology

Python, transformers, PEFT, datasets, jiwer, Gradio

## Possible extensions

- Add code-switched speech.
