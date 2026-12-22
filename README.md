# Malaria detection from blood-cell images

Classifies **27,558 blood-cell microscopy images** as parasitized or uninfected, using MobileNetV2 transfer learning and comparing it with a classical SVM + PCA baseline.

## Results

Held-out test set of 4,133 images:

| Model | Accuracy | F1 (macro) | AUC | Parasitized cells detected | False alarms |
|---|---|---|---|---|---|
| **MobileNetV2, tuned** | **92.7%** | **0.93** | **0.979** | 1,847 of 2,067 (89.4%) | 81 |
| MobileNetV2, base | 92.4% | 0.92 | 0.976 | 1,869 of 2,067 (90.4%) | 118 |
| SVM + PCA | 71.0% | 0.71 | 0.784 | 1,412 of 2,067 (68.3%) | 545 |

- The tuned CNN beats the classical baseline by about 22 percentage points.
- Tuning improved accuracy and AUC, but at the default 0.5 threshold it misses slightly more parasitized cells. A screening tool should use a threshold chosen to favour sensitivity.

![Confusion matrices: 0 = parasitized, 1 = uninfected](images/confusion_matrices.png)
*0 = parasitized, 1 = uninfected*

![ROC curves](images/roc_curves.png)

## Method

1. **Split:** 70% train, 15% validation, 15% test, balanced by class.
2. **Preprocessing:** resize to 224x224 and rescale. Training images also get rotation, shift, zoom and horizontal flips.
3. **Model:** MobileNetV2 pre-trained on ImageNet with a frozen backbone and a new dropout and dense head.
4. **Tuning:** Keras Tuner Hyperband, 30 trials. Best settings: dropout 0.3, 256 units, learning rate 0.001.
5. **Baseline:** flattened pixels, 100 principal components, RBF SVM.

## Limitations

- The split is by image, not by patient. Cells from one patient can appear in both training and test sets, so accuracy on new patients may be lower.
- The notebook's metrics table treats *uninfected* as the positive class (scikit-learn's default for this label order). The table above reports parasite detection directly.
- This is a learning project, not a diagnostic tool.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/malaria_detection.ipynb
```

Download the images and place them in `notebooks/data/cell_images/Parasitized` and `notebooks/data/cell_images/Uninfected`.

## Data

NIH / National Library of Medicine [malaria datasets](https://lhncbc.nlm.nih.gov/LHC-research/LHC-projects/image-processing/malaria-datasheet.html), also in [TensorFlow Datasets](https://www.tensorflow.org/datasets/catalog/malaria). Reference: Rajaraman et al. (2018), *PeerJ* 6:e4568.
