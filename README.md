# Recommendation System Competition

This repository contains our implementation for a recommendation system competition, based on the UniSRec framework for universal sequence representation learning.

## Overview

This project implements and experiments with sequential recommendation models, including:
- **SASRec**: Self-Attentive Sequential Recommendation
- **UniSRec**: Universal Sequence Representation Learning for Recommender Systems

The implementation is based on the [UniSRec paper](https://arxiv.org/abs/2206.05941) and uses the [RecBole](https://github.com/RUCAIBox/RecBole) framework.

## Project Structure

```
├── baselines/          # Baseline model implementations
├── data/              # Data loading and transformation utilities
├── dataset/           # Dataset files and preprocessing scripts
├── props/             # Configuration files
├── saved/             # Saved model checkpoints
├── log/               # Training logs
└── run_baseline.py    # Script to run baseline models
```

## Requirements

```
recbole>=1.1.1
python>=3.9.7
pytorch>=1.11.0
```

Install dependencies:
```bash
pip install recbole>=1.1.1
```

## Quick Start

### Run SASRec Baseline

```bash
python run_baseline.py -m SASRec -d Scientific --config_files=props/finetune.yaml --hidden_size=300
```

### Available Datasets

- Scientific
- Pantry
- Instruments
- Arts
- Office
- OR

### Fine-tune UniSRec

```bash
python finetune.py -d Scientific -p saved/UniSRec-FHCKM-300.pth
```

## Results

Training logs and results are saved in the `log/` directory. Check the latest log files for training progress and evaluation metrics.

## Dataset Setup

1. Download datasets from the original UniSRec repository
2. Extract `downstream-datasets.zip` to `dataset/downstream/`
3. Place pre-trained models in `saved/` directory

## Citation

If you use this code, please cite the original UniSRec paper:

```bibtex
@inproceedings{hou2022unisrec,
  author = {Yupeng Hou and Shanlei Mu and Wayne Xin Zhao and Yaliang Li and Bolin Ding and Ji-Rong Wen},
  title = {Towards Universal Sequence Representation Learning for Recommender Systems},
  booktitle = {{KDD}},
  year = {2022}
}
```

## License

See LICENSE file for details.
