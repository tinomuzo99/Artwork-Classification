# Artwork Classification with EfficientNet-B2

This repository contains a Jupyter Notebook for training an EfficientNet-B2 model on an artwork classification dataset.

## Contents
- `Artwork_EfficientNet_B2_Training.ipynb`: Main notebook with data preparation, model training, evaluation, and prediction pipeline.
- `README.md`: This file.
- `.gitignore`: Ignore rules for Python, Jupyter, and PyTorch artifacts.

## Requirements
- Python 3.10+
- PyTorch
- TorchVision
- pandas
- tqdm
- Pillow

## Usage
1. Open the notebook in Jupyter or Kaggle.
2. Adjust dataset paths if necessary.
3. Run cells to merge training data, train EfficientNet-B2, and generate predictions.
4. Predictions are saved to `TaskA_predictions.csv`.

## Notes
- The notebook assumes Kaggle directory structure. Modify paths to run locally.
- Model weights are saved to `12_11_artwork_classifier_EfficientNet_B2_model.pth`.
