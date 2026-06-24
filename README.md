# Energy Output Prediction using Artificial Neural Network (ANN)

## Project Overview

This project uses a PyTorch-based Artificial Neural Network (ANN) to predict the electrical energy output (PE) of a power plant based on environmental conditions.

The model is trained on the Combined Cycle Power Plant dataset and learns the relationship between:

* AT — Ambient Temperature
* V — Exhaust Vacuum
* AP — Ambient Pressure
* RH — Relative Humidity

Target Variable:

* PE — Electrical Energy Output

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* PyTorch
* Matplotlib

---

## Data Preprocessing

* Loaded dataset using Pandas
* Checked for missing values
* Split data into training and testing sets
* Standardized input features using `StandardScaler`
* Converted data into PyTorch tensors
* Created `TensorDataset` and `DataLoader` objects

---

## Model Architecture

Neural Network Structure:

Input Layer (4 Features)

↓
Linear(4 → 6)

↓
ReLU

↓
Linear(6 → 6)

↓
ReLU

↓
Linear(6 → 1)

Output: Predicted Energy Output (PE)

---

## Training Configuration

* Loss Function: Mean Squared Error (MSE)
* Optimizer: Adam
* Epochs: 100
* Batch Size: 32

The best model weights are automatically saved using validation loss monitoring.

---

## Evaluation Metrics

* Mean Squared Error (MSE)
* R² Score (Coefficient of Determination)

The model is evaluated on both training and test datasets to assess performance and generalization.

---

## Project Structure

```text
ANN/
│
├── data/
│   └── powerplant_data.csv
├── best_model.pt
├── Energy_RegressionANN.ipynb
├── .gitignore
└── README.md
```

---

## How to Run

1. Clone the repository

```bash
git clone <https://github.com/subhashsavaliya143/Energy-Regression-ANN.git>
```

2. Install dependencies

```bash
pip install pandas numpy scikit-learn torch matplotlib
```

3. Open the notebook

```bash
jupyter notebook Energy_RegressionANN.ipynb
```

4. Run all cells to train and evaluate the model.

---

## Future Improvements

* Hyperparameter tuning
* Deeper neural network architectures
* Cross-validation
* Early stopping
* Experiment tracking
* Model deployment using Flask or FastAPI

---

## Author

Subhash Savaliya

Master's Student – AI Engineering of Autonomous Systems

Machine Learning & Deep Learning Enthusiast
