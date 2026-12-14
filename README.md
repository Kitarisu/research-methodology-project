# Does ImageNet pre-training matter more when medical data is scarce?

Research Methodology project — M2 DSC, Université Jean Monnet, 2026.

**Authors:** Alinne HOBLOS, Ilyes FAKHRI, Meryeme GHANNAM

## Research question

How does the benefit of ImageNet pre-training for medical image classification change
as the amount of labelled training data decreases?

**Hypothesis (H1).** The performance gap between an ImageNet pre-trained model and the
same model trained from scratch grows as the training set shrinks: close to zero with
the full dataset (consistent with Raghu et al., NeurIPS 2019) and larger with ≤ 10 % of the data.

**Hypothesis (H2).** The pre-trained model reaches its best validation performance in fewer
optimisation steps.

## Repository content

| Path | Content |
|---|---|
| `transfer_small_data.ipynb` | All code: data loading, subsets, training, evaluation, analysis |
| `results/runs.csv` | One row per training run (experiment diary) |
| `results/summary.csv` | Mean ± std per training fraction and initialisation |
| `results/paired_tests.csv` | Gap and paired t-test p-value per training fraction |
| `figures/` | Example images and main result figure |
| `paper/` | Paper PDF and Overleaf project (ZIP), MIDL short-paper template |
| `slides/` | Presentation slides |
| `venue.txt` | Target venue, track, and how we chose and verified it |

## How to reproduce

1. Open `transfer_small_data.ipynb` in Google Colab (File → Upload notebook).
2. Select a GPU: Runtime → Change runtime type → T4 GPU.
3. Run all cells. The dataset (PneumoniaMNIST, 64×64) is downloaded automatically
   with the `medmnist` package.
4. Results are written to `results/`, figures to `figures/`. Already finished runs are
   skipped, so the notebook can be re-run after a disconnection.

All experimental settings are in the configuration cell:

| Setting | Value |
|---|---|
| Dataset | PneumoniaMNIST (MedMNIST v2), official train/val/test splits, 64×64 |
| Model | ResNet-18 (torchvision), ImageNet weights `IMAGENET1K_V1` vs random init |
| Training fractions | 100 %, 25 %, 10 %, 5 %, 1 % (stratified subsets) |
| Seeds | 10 seeds (same subset for both initialisations within a seed 10 reps to better comparison) |
| Optimiser | Adam, learning rate 1e-3, batch size 64, cross-entropy loss |
| Budget | at most 2000 steps; validation AUC every 50 steps; early stopping after 6 evaluations without improvement |
| Test metrics | AUC, macro F1, accuracy |
| Statistics | paired t-test (imagenet vs scratch) per fraction, α = 0.05 |

Environment: Google Colab, Python 3, PyTorch, torchvision, medmnist, scikit-learn, scipy.

## Data

PneumoniaMNIST is part of MedMNIST v2 (Yang et al., Scientific Data, 2023), derived from
Kermany et al. (Cell, 2018). CC BY 4.0. Not intended for clinical use.

## Use of AI tools

An AI assistant was used to support code development; all the results were produced and verified by us. 
