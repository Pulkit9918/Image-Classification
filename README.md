# COMP9517 Group Assignment (Bluefront Racing)

## Setting Up
The following repository contains the notebooks and data needed to perform fine-grained species classification on a **500-class subset** of iNaturalist-2021. Traditional feature pipelines and classifiers are compared against deep-learning methods.

Team members:
* John Saul (z5401374)
* Pulkit Jain (z5708011)
* Victor Lim (z5482422)
* Saqib Rashid (z5477313)
* Rishabh Anand (z5540503)

### Project Structure

```text
comp9517-group-project/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── Deeplearning_CNN_local.ipynb
│   ├── Deeplearning_ResNet18.ipynb
│   ├── Deeplearning_ViT_local.ipynb
│   ├── Traditional_HOG_Random_Forest.ipynb
│   ├── Traditional_SIFT_BOVW_SVM.ipynb
│   └── Traditional_HSV_KNN.ipynb
└── data/
    ├── selected.txt
    ├── train_val_split.csv
    ├── train_mini_selected.txt
    └── val_selected.txt

```

### Installation

First, clone the repository:

```text
git clone git@github.com:Saqibiee/Comp9517-group-assignment.git
cd Comp9517-group-assignment
```

Create and activate a Python virtual environment:

```text
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```text
pip install -r requirements.txt
```

### Jupyter Kernel Setup

To use the virtual environment inside Jupyter notebooks, run:

```text
python -m ipykernel install --user --name comp9517-project --display-name "COMP9517 Project"
```

Then open Jupyter and select the kernel named:

```text
COMP9517 Project
```

## Notebooks
Each notebook implements one of the following methods. They also have detailed comments explaining what the methods are doing and further instructions on how to run them.

| Notebook | Method | Owner |
|---|---|---|
| `Traditional_SIFT_BOVW_SVM.ipynb` | Sparse SIFT + Bag-of-Visual-Words + SVM | John |
| `Traditional_HSV_KNN.ipynb` | HSV Colour Histograms + KNN Clustering | Saqib |
| `Traditional_HOG_Random_Forest.ipynb` | HOG features + Random Forest | Rishabh |
| `Deeplearning_CNN_local.ipynb` | VGG-style CNN, trained from scratch | Victor |
| `Deeplearning_ResNet18.ipynb` | ResNet-18, ImageNet-pretrained, fine-tuned | Pulkit |
| `Deeplearning_ViT_local.ipynb` | ViT-B/16, ImageNet-pretrained, fine-tuned | Victor |

All methods are trained and evaluated on the same 500-species subset, 40/10 train/val
split, and iNat2021 official validation set as test data (see Data section below).

## Data
Most of the original codebase was hosted on Google Colab, with each notebook containing its original Colab link. They have mostly been repurposed to work locally, and first require the download of the following files, placed in the */data* folder.

[Training Images](https://ml-inat-competitiondatasets.s3.amazonaws.com/2021/train_mini.tar.gz)

[Training Annotations](https://ml-inat-competitiondatasets.s3.amazonaws.com/2021/train_mini.json.tar.gz) 

[Validation Images](https://ml-inat-competitiondatasets.s3.amazonaws.com/2021/val.tar.gz)

[Validation Annotations](https://ml-inat-competitiondatasets.s3.amazonaws.com/2021/val.json.tar.gz)

The data folder already contains the following files
* selected.txt: The species categories selected for benchmarking
* train_mini_selected.txt: The image paths for the selected training and validation images
* val_selected.txt: The image paths for the selected *testing* images.
* train_val_split.csv: Summarises the information about what species were selected and what category they fall in (training or testing)

The ResNet18, SIFT and CNN/ViT notebooks all expect a pre-filtered subset.zip file in */data*, containing the 500 selected species extracted from the full dataset. This can be downloaded [here](https://drive.google.com/file/d/1DUFN5rIArLuNITeVlOHHMEkCi0iuu6yI/view?usp=sharing).

Due to submission requirements, trained model weights, extracted feature caches, results and input images have **not** been included in this submission, but can be obtained by following the instructions above and in the respective notebooks.




## Notes


### Local Deeplearning Models - CNN and ViT

The two notebooks `COMP9517_Deeplearning_CNN_local.ipynb` and `COMP9517_Deeplearning_ViT_local.ipynb` were compiled and run on a local machine with a dedicated GPU instead of Google Colab.

Running them locally allowed for the the deep learning models to be trained and tested much faster, without depending on the availability and speed of Google Colab's servers or being interrupted by session timeouts and usage limits. The `_local` suffix marks these notebooks as the versions set up for that local GPU environment, so paths and runtime settings may need adjusting if they are run elsewhere.

The local setup is located inside of `COMP9517_Deeplearning_CNN_local.ipynb`. This should only be done once to run both the CNN and ViT models.

### Colab-only notebooks
`Traditional_HSV_KNN.ipynb` and `Deeplearning_ResNet18` remain in their Google Colab format, reading from paths under the team's shared drive folder. These have already been run with results in their notebooks, report and video, but to run anew will require a member of our team running them.