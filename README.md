# EuroSAT Land-Use Classification: RGB vs. 13-Band Sentinel-2

Classifying satellite tiles into 10 land-use classes, and testing whether all 13 Sentinel-2 bands help compared with RGB only.

## Setup

- **Data:** EuroSAT multispectral, 27,000 tiles of 64×64 pixels
- **Split:** stratified 70/15/15 (18,900 train, 4,050 validation, 4,050 test), same for all models
- **Training (ResNet18):** 15 epochs, AdamW, cosine learning-rate schedule, flip and 90° rotation augmentation, best checkpoint chosen on validation macro F1
- **Seeds:** 42, 43, 44

For 13-band input, the first conv layer of pretrained ResNet18 was expanded from 3 to 13 channels by copying RGB weights into Sentinel-2 B04/B03/B02 and initializing the remaining bands from their scaled channel mean.

## Results (test set, mean ± std over 3 seeds)

| Model | Input | Accuracy (%) | Macro F1 | River→Highway errors (avg) |
|---|---|---|---|---|
| Random Forest | 13-band statistics + NDVI, NDWI, NDBI | 91.34 ± 0.09 | 0.9096 ± 0.0011 | 8.0 |
| ResNet18, from scratch | RGB | 95.48 ± 0.33 | 0.9533 ± 0.0035 | 8.7 |
| ResNet18, ImageNet-pretrained | RGB | 98.71 ± 0.03 | 0.9866 ± 0.0002 | 3.0 |
| ResNet18, ImageNet-pretrained | 13 bands | 98.91 ± 0.11 | 0.9885 ± 0.0011 | 1.3 |

The 13-band model scored slightly higher than the RGB model. For seed 42, an exact McNemar test found **no statistically significant difference** (36 tiles correct only with 13 bands, 23 only with RGB, p = 0.1175).

## Error analysis

Grad-CAM (`layer2`) on the three River tiles misclassified as Highway by the RGB model (seed 42) shows activation on parts of thin, road-like linear features. This suggests, but does not prove, that these features drove the errors.

![Grad-CAM on River tiles predicted as Highway](results_gradcam_river_highway.png)

![Confusion matrices (seed 42), RGB (98.74%) and 13-band (99.06%)](results_confusion_comparison.png)

## Limitations

- Tiles were split randomly, so nearby areas may appear in both train and test. Accuracy may be optimistic.
- The from-scratch and pretrained models used different learning rates (1e-3 and 3e-4), so their gap is not due to pretraining alone.
- River→Highway errors are very few, so changes in them should not be over-interpreted.
- The McNemar test covers one seed and one test split.

## How to run

Open `eurosat_land_classification.ipynb` in Google Colab, select a GPU runtime and choose **Runtime → Run all**. The notebook downloads the dataset. On a T4 GPU, the download took about 22 minutes and CNN training about 48 minutes in my run.
