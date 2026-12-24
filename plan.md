# Plan: Dialect (Accent-Robust Speech Recognition)

## Objective

**Given:** English speech audio.

**Produce:** transcript, with error rates per accent.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a transcription demo and per-accent report.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: Mozilla Common Voice with self-reported accent labels, downloaded from Mozilla's site (the Hugging Face copy no longer hosts the audio).
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Build slices

Normalise accent labels and split by speaker.

### Phase 2: Baseline

Evaluate pretrained Whisper per accent.

### Phase 3: Fine-tune

LoRA with balanced sampling.

### Phase 4: Re-measure

Gaps before and after, checking no group gets worse.

### Phase 5: Package and write up

- Build the deliverable: a transcription demo and per-accent report.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Pretrained Whisper small, LoRA fine-tuned, balanced-sampling variant.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

WER and CER per accent with bootstrap intervals over speakers.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Self-reported labels are messy and sparse | Publish the mapping and group sizes |
| Privacy | Do not attempt to identify speakers |

## Tools

Python, transformers, PEFT, datasets, jiwer, Gradio

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Build slices
- [ ] Phase 2: Baseline
- [ ] Phase 3: Fine-tune
- [ ] Phase 4: Re-measure
- [ ] Phase 5: Package and write up
