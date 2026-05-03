# Product Return Prediction

A simple product return prediction project using customer return data and a logistic regression model.

## Project Overview

This notebook-based project explores an e-commerce product return dataset and builds a binary classification model to predict whether a return is a first-time return.

## Files

- `return_prediction.ipynb` - Main analysis and modeling notebook.
- `README.md` - Project overview and usage instructions.

## Key Steps

1. Load the dataset.
2. Explore the data and inspect missing values.
3. Preprocess features, including label encoding and dropping unused columns.
4. Scale numerical features.
5. Train a logistic regression model.
6. Evaluate model performance with accuracy, classification report, and confusion matrix.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Usage

1. Open `return_prediction.ipynb` in Jupyter Notebook or Google Colab.
2. Run each cell sequentially to load data, preprocess, train, and evaluate the model.
3. Replace the dataset path if needed for your local environment.

## Notes

- The notebook currently uses `google.colab.files.upload()` for file upload in Colab.
- Update the file loading step if running locally outside Colab.

## Contact

If you need help, please open an issue or contact the project owner.
