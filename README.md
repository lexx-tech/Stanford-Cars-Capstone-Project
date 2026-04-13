# Stanford-Cars-Capstone-Project
Image classification capstone project based on the Stanford Cars dataset with preprocessing, CNN and ResNet models, model evaluation and Gradio demo.

End-to-end image classification project based on the Stanford Cars dataset using PyTorch, CNN, and ResNet models.
The project includes data preprocessing, training, evaluation, checkpoint loading, and an interactive Gradio demo.

## Project overview

This repository contains a deep learning project for fine-grained car model classification.

Main components:
- dataset download and preprocessing
- baseline CNN training
- ResNet18/ResNet34/ResNet50/ResNet101/ResNet152 training
- model evaluation with accuracy, precision, recall, F1-score, and confusion matrix
- checkpoint saving and reloading
- interactive Gradio demo for image-based prediction

## Dataset

Dataset used:
- Stanford Cars Dataset: https://www.kaggle.com/datasets/eduardo4jesus/stanford-cars-dataset

The project is designed to work with `kaggle.json` placed in the same folder.

## Features

- image preprocessing and augmentation
- training/validation/test split
- baseline CNN for comparison
- transfer learning with multiple ResNet backbones
- early stopping and checkpoint saving
- metrics-based model comparison
- confusion matrix and misclassification analysis
- restartable workflow without retraining when checkpoints already exist
- Gradio web interface for prediction from uploaded images

## Project Structure

.
├── stanford_cars_capstone_project.ipynb
├── app.py
├── baseline_cnn_best.pt
├── resnet18_best.pt
├── resnet34_best.pt
├── resnet50_best.pt
├── resnet101_best.pt
├── resnet152_best.pt
├── requirements.txt
├── artifacts/
└── data/

## Models

The project compares the following models:
- BaselineCNN
- ResNet18
- ResNet34
- ResNet50
- ResNet101
- ResNet152

## Evaluation

The notebook includes:
- test loss
- test accuracy
- top-5 accuracy
- macro precision
- macro recall
- macro F1-score
- confusion matrix
- prediction examples
- misclassification analysis

## How to Run

### 1. Clone the repository

git clone https://github.com/lexx-tech/Stanford-Cars-Capstone-Project.git
cd Stanford-Cars-Capstone-Project

### 2. Install dependencies

pip install -r requirements.txt

### 3. Add Kaggle credentials

Place `kaggle.json` in the project root folder.

### 4. Run the notebook

Open:

stanford_cars_capstone_project.ipynb

Run the notebook from top to bottom.

### 5. Restart behavior

The project is designed so that after training:
- model checkpoints are saved as `.pt` files
- the notebook can be reopened later
- if checkpoints already exist, the models can be loaded without retraining

## Gradio demo

The project includes a Gradio interface where users can:
- upload a car photo from a computer
- run prediction
- view predicted classes
- view model output in a simplified interactive layout

To run the app:

python app.py

## Results

Typical outputs include:
- comparison table across all models
- best model selection based on test accuracy
- confusion matrix
- prediction visualizations
- saved checkpoints for later reuse

## Notes

- The project can be retrained from scratch.
- The project can also be restarted using saved checkpoints.
- Depending on the dataset structure, the notebook includes fallback logic for annotation-based and folder-based layouts.
- If labeled test annotations are unavailable, the project can fall back to a train-only annotated split strategy.

## Technologies used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Gradio
- Kaggle API

## Repository Description

Stanford Cars image classification project with PyTorch, ResNet models, evaluation, and Gradio app.

## License

MIT License
