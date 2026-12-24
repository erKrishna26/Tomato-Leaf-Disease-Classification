# Tomato Leaf Disease Classification with SqueezeNet

This project looks at whether a compact SqueezeNet model can classify tomato leaf diseases and whether Squeeze-and-Excitation (SE) attention helps on visually similar classes. The repository contains a baseline SqueezeNet1.1 notebook, a modified SqueezeNet1.1 + SE notebook, and the saved novel-model checkpoint.

The presentation associated with this work describes two related experiments. They use different class setups and should not be read as one single dataset or one single training run.

## Visual overview

![Dataset overview](assets/dataset_description.png)

![Baseline architecture](assets/baseline.png)

![Proposed architecture](assets/proposed.png)

![Classification report](assets/classification_report.png)

## Results at a glance

| Experiment | Setup | Presentation-reported test accuracy |
|---|---|---:|
| Model 1 | 8-class tomato dataset; baseline SqueezeNet1.1 | 90.24% |
| Model 1 | 8-class tomato dataset; SqueezeNet1.1 + SE | 95.44% |
| Model 2 | 10-class Tomato Leaves Dataset; modified SqueezeNet1.1 | 98% |

The Model 1 slides are not entirely consistent: one section reports baseline 90.24% and the conclusion reports 94.14%. The README and repository keep the 95.44% proposed-model result and identify those baseline figures as presentation inconsistencies rather than choosing one silently.

## Project workflow

1. Prepare a dataset in ImageFolder-style `train`, `val`, and `test` folders.
2. Resize and normalize images, with augmentation applied during training.
3. Train the standard SqueezeNet1.1 baseline.
4. Add an SE block to the feature representation for the proposed Model 1.
5. Save the best checkpoint based on validation performance.
6. Evaluate on the test split using accuracy and a per-class classification report.

### Model 1: 8-class experiment

The presentation describes an 8-class tomato leaf dataset and 461 test samples. It lists these classes:

- Early Blight
- Healthy
- Late Blight
- Leaf Miner
- Magnesium Deficiency
- Nitrogen Deficiency
- Potassium Deficiency
- Spotted Wilt Virus

The proposed setup places an SE block (512 channels, reduction ratio 16) between the SqueezeNet feature extractor and classifier head. The presentation-reported setup includes AdamW, cosine annealing learning-rate scheduling, mixed-precision training, augmentation, and cross-entropy loss. The experimental setup slide also says 50 epochs with Adam; because the slides differ, notebook configuration is the final source for reproducibility.

### Model 2: 10-class experiment

The presentation also describes a separate 10-class Tomato Leaves Dataset by Huang and Chang (2020), available through Mendeley Data:

- Dataset: “Dataset of Tomato Leaves”
- Mendeley Data V1
- DOI: `10.17632/ngdgg79rzb.1`

This experiment covers nine diseases plus healthy:

| Class | Total | Train | Test |
|---|---:|---:|---:|
| Bacterial Spot (TBS) | 1,702 | 1,361 | 341 |
| Early Blight (TEB) | 800 | 640 | 160 |
| Late Blight (TLB) | 1,528 | 1,222 | 306 |
| Leaf Mold (TLM) | 762 | 609 | 153 |
| Septoria Leaf Spot (TSLS) | 1,417 | 1,133 | 284 |
| Two Spotted Spider Mite (TTSSM) | 1,341 | 1,072 | 269 |
| Target Spot (TTS) | 1,124 | 899 | 225 |
| Yellow Leaf Curl Virus (TYLCV) | 4,286 | 3,428 | 858 |
| Mosaic Virus (TMV) | 299 | 239 | 60 |
| Healthy (TH) | 1,272 | 1,017 | 255 |
| **Total** | **14,531** | **11,620** | **2,911** |

For this 10-class setup, the presentation describes pretrained SqueezeNet1.1 with ImageNet weights, `conv10` modified for 10 outputs, bilinear resizing to 227 × 227, 30 epochs, Adam, learning rate 0.004, and batch size 128. It reports approximately 727.6k parameters, a 2.7 MB model size, 98% test accuracy, and 0.99 healthy-class recall.

## Dataset availability

**The dataset is not included in this repository.** It should be obtained separately and used according to its source terms. The presentation and report are not included in the GitHub repository either.

The 8-class dataset source and split package described in the presentation are not available for redistribution here. The 10-class source is identified above, but repository users are responsible for obtaining it independently.

## Repository files

- `notebooks/baseline.ipynb` - baseline SqueezeNet1.1 training and evaluation.
- `notebooks/novel_final.ipynb` - proposed SqueezeNet1.1 + SE training and evaluation.
- `models/best_novel.pth` - saved novel-model checkpoint.
- `assets/` - project figures used in this README.
- `LICENSE` - repository license.

## Getting started

### Requirements

- Python 3
- PyTorch
- torchvision
- NumPy
- pandas
- Matplotlib
- seaborn
- scikit-learn
- tqdm

A CUDA-enabled GPU is optional. CPU execution is possible but will be slower.

### Dataset layout

The notebooks expect `DATASET_ROOT` to point to a root containing `train`, `val`, and `test` directories:

```text
<dataset-root>/
├── train/
├── val/
└── test/
```

Each split should contain one subdirectory per class. For example:

```text
train/
├── Early_Blight/
├── Healthy/
└── Late_Blight/
```

Set the variable in the notebook or in the Jupyter kernel environment. The notebooks do not contain machine-specific paths.

Example in PowerShell:

```powershell
$env:DATASET_ROOT = "C:\path\to\dataset-root"
jupyter notebook
```

Example in Linux/macOS:

```bash
export DATASET_ROOT="/path/to/dataset-root"
jupyter notebook
```

Open `notebooks/baseline.ipynb` or `notebooks/novel_final.ipynb`, run the setup cells, and continue through preprocessing, training, and evaluation. The novel notebook saves `best_novel.pth` in the current working directory. If the repository layout is used, place or move the checkpoint under `models/` for a consistent project layout.

## Notes on the presentation

The presentation reports several different baseline figures and slightly different training settings. This README avoids presenting those differences as a single definitive experiment:

- One Model 1 results section reports baseline 90.24% and proposed 95.44%.
- The conclusion reports baseline 94.14% and proposed 95.44%, for a stated gain of 1.30 percentage points.
- The experimental setup slide says Adam for 50 epochs, while an objectives/advantages section mentions AdamW, cosine annealing, and AMP.

The corresponding notebooks should be treated as the executable reference for the exact setup used.

## Future work

The presentation identifies CBAM or ECA-Net attention, field-captured datasets, multi-crop support, ONNX/TFLite deployment, and ViT hybrids as possible next steps.

## References

- Iandola, F. N. et al., “SqueezeNet: AlexNet-Level Accuracy with 50x Fewer Parameters and <0.5MB Model Size,” 2016.
- Hu, J., Shen, L., and Sun, G., “Squeeze-and-Excitation Networks,” CVPR, 2018.
- Huang, Mei-Ling and Chang, Ya-Han, “Dataset of Tomato Leaves,” Mendeley Data V1, 2020. DOI: `10.17632/ngdgg79rzb.1`.
