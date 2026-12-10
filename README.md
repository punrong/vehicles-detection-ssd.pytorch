# Vehicle Detection with SSD (PyTorch)

A computer vision research repository exploring vehicle detection using the Single Shot MultiBox Detector (SSD) architecture. This project is a fork of [amdegroot/ssd.pytorch](https://github.com/amdegroot/ssd.pytorch), which implements SSD in PyTorch.

## Overview

SSD is a single-stage object detector that predicts object categories and bounding boxes directly from feature maps at multiple scales. This repository provides a starting point for studying SSD-based detection in vehicle-related applications.

## Repository structure

| Path | Purpose |
|---|---|
| `ssd.py` | SSD network implementation |
| `train.py` | Model training |
| `eval.py`, `test.py` | Evaluation and testing |
| `data/` | Dataset utilities and preparation scripts |
| `layers/` | Model layers and detection components |
| `utils/` | Supporting utilities |
| `demo/` | Inference examples |
| `weights/` | Model weight files |

## Getting started

```bash
git clone https://github.com/punrong/vehicles-detection-ssd.pytorch.git
cd vehicles-detection-ssd.pytorch
```

This is a legacy PyTorch implementation. Set up a compatible Python/PyTorch environment and obtain the appropriate datasets and pretrained weights. Consult the original README and the argument definitions in each script before running:

```bash
python train.py --help
python eval.py --help
```

The upstream project includes PASCAL VOC and COCO data preparation, model training, evaluation, and demo documentation. See [upstream documentation](https://github.com/amdegroot/ssd.pytorch) for these instructions. Vehicle-specific dataset settings, weights, and performance must be verified separately; upstream benchmark values are not vehicle-specific results.

## References and attribution

- Wei Liu et al. (2016). [SSD: Single Shot MultiBox Detector](https://arxiv.org/abs/1512.02325).
- [amdegroot/ssd.pytorch](https://github.com/amdegroot/ssd.pytorch) — upstream implementation and original contributors.

The original repository's MIT license and attribution must be retained. See `LICENSE` for the applicable terms.
