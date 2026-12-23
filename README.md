# EuroSAT land classification

A learning project: a model looks at a small satellite image and predicts which of 10 land types it shows.

## Data
EuroSAT (RGB): 27,000 images, 64×64 pixels. Stratified random split, seed 42:
18,900 train, 4,050 validation, 4,050 test.

## Method
ResNet18, Adam (learning rate 0.0001), batch size 64, 10 epochs.
I compared a model pretrained on everyday photos (ImageNet) with the same network trained from zero.

## Results
| Model | Validation accuracy after 10 epochs |
|---|---|
| Pretrained | 96.7% |
| From zero | 79.5% (best epoch: 82.5%) |

The pretrained model scored **96.7% on the test set**.

## Mistakes
- AnnualCrop and PermanentCrop were mixed up most (20 images, both directions).
- River was guessed as Highway 15 times. Both are long thin strips, and at least one of the five images I checked seems to contain a road. This is a likely explanation, not a tested one.

## Limitations
- One run of each model.
- EuroSAT is a standard benchmark, and high scores on it are common.
- A random split can put neighbouring land in both train and test, so results on a new region may be worse.
- Results change between runs, even with the same seed. The from-zero model ended at 75.1% in one run and 79.5% in another.
