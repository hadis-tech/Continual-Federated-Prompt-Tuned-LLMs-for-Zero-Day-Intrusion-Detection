# FedPromptZero (or FedLLM-Zero in my code)

Official implementation of:

**Continual Federated Prompt Learning for Zero-Day Intrusion Detection**

## Overview

FedPromptZero integrates federated prompt expansion for adapting to novel attack behaviours, differentially private prototype rehearsal for preserving class-level knowledge without exposing raw data, and novelty-aware aggregation for prioritizing informative and reliable client updates.

Key features:

- Federated Prompt Expansion
- Differentially Private Prototype Rehearsal
- Novelty-Aware Aggregation
- Continual Learning for Zero-Day Attacks

## Datasets

The experiments use:

- UNSW-NB15
- N-BaIoT
- CICIoV2024

Please download the datasets from their official sources and place them in:

datasets/

## Installation

```bash
pip install -r requirements.txt
```

## Run

Open:

```bash
jupyter notebook FedLLM_Zero_Fixed.ipynb
```

or

```bash
jupyter lab
```

and execute all cells.

## Results

The notebook reproduces the experimental results reported in the paper.

## Citation

```bibtex
@article{rezaei2026fedllmzero,
  title={FedPromptZero: Continual Federated Prompt Learning for Zero-Day Intrusion Detection},
  author={Rezaei, Hadiseh and Taheri, Rahim},
  year={2026}
}
```
