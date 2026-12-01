# ANN-Based Power Plant Energy Prediction

A Deep Learning mini project that uses an **Artificial Neural Network (ANN)** built with **PyTorch** to predict electrical energy output of a power plant based on environmental and operational parameters.

## Project Overview

The objective of this project is to develop a regression model that predicts the net hourly electrical energy output (`PE`) of a Combined Cycle Power Plant using four input features.

The model learns relationships between environmental conditions and power generation through supervised learning.

## Dataset

The dataset contains **9,568 observations** and five columns:

| Feature | Description |
|---|---|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |
| PE | Net Hourly Electrical Energy Output (Target) |

- Input features: `AT`, `V`, `AP`, `RH`
- Target variable: `PE`

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Architecture

The project uses a Feedforward Artificial Neural Network with the following architecture:

```text
Input Layer (4 neurons)
        |
Hidden Layer 1 (16 neurons)
        |
      ReLU
        |
Hidden Layer 2 (16 neurons)
        |
      ReLU
        |
Output Layer (1 neuron)
        |
Predicted Power Output (PE)
```

## Methodology

1. Load and explore the dataset.
2. Separate input features and target variable.
3. Split the data into training, validation, and testing sets.
4. Apply StandardScaler to normalize input features and target values.
5. Convert the processed data into PyTorch tensors.
6. Create DataLoaders for batch training.
7. Train the ANN using the Adam optimizer and Mean Squared Error (MSE) loss.
8. Monitor validation loss and save the best-performing model.
9. Evaluate predictions on the independent test set.
10. Convert predictions back to the original target scale and calculate evaluation metrics.

## Model Performance

The recorded test-set evaluation results are:

| Metric | Score |
|---|---:|
| R² Score | 0.9461 |
| RMSE | 3.9664 |
| MAE | 3.0102 |
| MSE | 15.7322 |

These results indicate that the model captures a substantial proportion of the variation in power plant energy output.

## Future Improvements

- Experiment with different ANN architectures.
- Apply hyperparameter tuning.
- Compare ANN performance with other regression algorithms.
- Experiment with learning-rate scheduling and regularization.
- Develop an interactive interface for energy prediction.

## Learning Outcomes

Through this project, I explored:

- Artificial Neural Networks and regression.
- Building neural networks using PyTorch.
- Forward propagation and backpropagation.
- Loss functions and optimization.
- Data preprocessing and feature scaling.
- Model validation and performance evaluation.

## Author

**Sachin Kumar**
