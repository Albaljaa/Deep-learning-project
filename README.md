# Deep-learning-project:
# Hyperparameter Tuning Framework for Optimizing CNN Architectures

## Project Overview
This project focuses on developing a hyperparameter tuning framework to evaluate and optimize Convolutional Neural Network (CNN) models for image classification using the Fashion-MNIST dataset.

The project compares a baseline CNN model with tuned configurations using Grid Search to investigate the effects of different hyperparameters on model performance.

## Objectives
- Develop a baseline CNN model for Fashion-MNIST classification.
- Apply Grid Search to evaluate different hyperparameter combinations.
- Compare Adam and RMSprop optimizers.
- Analyze the impact of learning rate, dropout rate, and batch size.
- Evaluate and compare baseline and tuned model performance.

## Dataset
The project uses the Fashion-MNIST dataset, which contains:
- 70,000 grayscale images.
- Image dimensions of 28 × 28 pixels.
- 10 clothing categories.
- 54,000 training images, 6,000 validation images, and 10,000 testing images.

## Technologies Used
- Python
- TensorFlow and Keras
- NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Hyperparameter Tuning
Grid Search was used to evaluate 16 combinations involving:

| Hyperparameter | Values |
|---|---|
| Optimizer | Adam, RMSprop |
| Learning Rate | 0.001, 0.0001 |
| Dropout Rate | 0.3, 0.5 |
| Batch Size | 32, 64 |

## Best Hyperparameter Configuration
- Optimizer: RMSprop
- Learning Rate: 0.001
- Dropout Rate: 0.3
- Batch Size: 64
- Best Validation Accuracy: 92.70%

## Repository Contents
- `DeepLearning.ipynb`: Notebook containing the project implementation and experiments.
- `grid_search_results.csv`: Results of the Grid Search experiments.
- `README.md`: Project documentation.

## How to Run
1. Open the notebook using Google Colab or Jupyter Notebook.
2. Install the required libraries if they are not already available.
3. Run the notebook cells sequentially.
4. Review the model evaluation results and Grid Search experiments.

## Project Status
Completed model development and hyperparameter tuning experiments. The project report is currently being finalized.
