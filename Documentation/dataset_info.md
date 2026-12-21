# Dataset Information

## Dataset Name
**DeepPCB – PCB Defect Detection Dataset**

## Overview
CircuitSentry AI uses the DeepPCB dataset for developing and evaluating an AI-powered PCB defect inspection system.

The dataset contains:
- PCB test images containing defects.
- Defect-free PCB template images.
- Annotation files containing defect bounding-box coordinates and defect categories.

## Defect Categories

| ID | Defect Type |
|---|---|
| 1 | Open |
| 2 | Short |
| 3 | Mousebite |
| 4 | Spur |
| 5 | Copper |
| 6 | Pin-hole |

## Dataset Structure

```text
DeepPCB/
└── PCBData/
    ├── group00041/
    │   ├── 00041000/
    │   └── ...
    └── ...
```

The actual dataset contains multiple PCB image groups and corresponding annotations.

## Dataset Usage

The dataset is used for:
1. Exploratory Data Analysis.
2. Image preprocessing.
3. Machine Learning and Deep Learning model training.
4. Reference-based Computer Vision inspection.
5. Defect classification and evaluation.

## Dataset Source

DeepPCB dataset: 
https://platform.ultralytics.com/ultralytics/datasets/deeppcb

**Note:** The dataset is not included in this repository due to its size. Download and extract it separately before running the notebooks.

## Project
**CircuitSentry AI – An Intelligent PCB Manufacturing Assurance and Defect Analytics Platform**
