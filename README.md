# Automated classification of drill core photographs: a complete workflow for weakly supervised training

Code associated with the article:

> Serdoun, M., Sur, F., Milesi, G., Obin, T., Mercadier, J. (2026). Automated classification of drill core photographs: A complete workflow for weakly supervised training. *Computers & Geosciences*, 212, 106156. https://doi.org/10.1016/j.cageo.2026.106156

## Data

The images and labels used in the article are archived on Zenodo: https://doi.org/10.5281/zenodo.25023668

Download the files and place them in a folder named `zenodo_data` next to the notebooks (or change `DATA_DIR` at the top of each notebook):

| File | Content |
|---|---|
| `basin_images.npy` | 95,983 basin (sandstone) images, 60 × 300 × 3, uint8 |
| `basement_images.npy` | 20,333 basement (crystalline rock) images, 60 × 300 × 3, uint8 |
| `basin_labels.csv`, `basement_labels.csv` | labels (`not_attributed` for unlabelled images) and train / validation / test split |

Other image data sets can be used by the user, provided that all sliced images have the same dimensions.

## Notebooks

Run in this order:

1. `Feature_Extraction.ipynb`: computes colour (3D RGB histograms) and texture (Gabor filters) descriptors of the sliced images and writes `zenodo_data/image_descriptors.csv`.
2. `Labeling.ipynb`: trains a self-organizing map (SOM) on the descriptors, displays example images for each node and lets the user label nodes by visual inspection; images of unlabelled nodes are `not_attributed`.
3. `Deep_Learning.ipynb`: supervised learning of the labelled images with a convolutional neural network (baseline model or VGG16) and semi-supervised learning using the unlabelled images with the Mean Teacher architecture (Tarvainen and Valpola, 2017). Set `SUBSET` to `"basin"` or `"basement"`. The `random_state=42` split of this notebook reproduces the `split` column of the label files.

## Installation

```
pip install -r requirements.txt
```

## Citation

Please cite the article and the data set. See `CITATION.cff`.

## Licence

Code: MIT licence (see `LICENSE`). The data are distributed separately under CC BY 4.0 (see Zenodo record).
