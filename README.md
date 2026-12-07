# Airfoil Flow Prediction Using Transolver

## 1. Project Overview

This project applies the **Transolver (Physics-Attention-based Transformer)** architecture to predict Mach number distributions over an airfoil geometry.

The model takes the spatial coordinates of mesh points as input and predicts the corresponding Mach number at each point.

The project includes data preparation, model implementation, training, evaluation, and visualization.

## 2. Repository Structure

```text
Airfoil-Transolver/
│
├── 01_Data_Preparation.ipynb
├── 02_Transolver_Model.ipynb
├── 04_Model_Training.ipynb
├── 05_Evaluation.ipynb
├── data_visualization.ipynb
│
├── Results/
│   ├── actual_vs_predicted.png
│   ├── best_case_contours.png
│   ├── error_across_test_cases.png
│   ├── error_distribution.png
│   ├── evaluation_metrics.csv
│   ├── median_case_contours.png
│   ├── representative_test_cases.csv
│   └── worst_case_contours.png
│
├── transolver_best_model.pth
├── requirements.txt
├── .gitignore
└── README.md
```

## 3. Dataset

The project uses the NACA Cylinder dataset, containing spatial coordinates and corresponding Mach number distributions.

The dataset consists of 2,490 cases. Each case has a mesh of 221 × 51 points, giving 11,271 mesh points.

| File | Description |
|---|---|
| `NACA_Cylinder_X.npy` | X coordinates |
| `NACA_Cylinder_Y.npy` | Y coordinates |
| `NACA_Cylinder_Q.npy` | Mach number data |

The dataset is not included in this repository because of its large file size. Obtain the dataset separately and place the three files in a folder named `dataset`:

```text
Airfoil-Transolver/
└── dataset/
    ├── NACA_Cylinder_X.npy
    ├── NACA_Cylinder_Y.npy
    └── NACA_Cylinder_Q.npy
```

## 4. Model Architecture

The model uses the Transolver architecture with physics-aware attention.

| Parameter | Value |
|---|---:|
| Input dimension | 2 |
| Output dimension | 1 |
| Hidden dimension | 64 |
| Transolver layers | 3 |
| Attention heads | 4 |
| Number of slices | 32 |
| MLP ratio | 1 |
| Dropout | 0.0 |

## 5. Training Configuration

| Parameter | Value |
|---|---:|
| Epochs | 500 |
| Batch size | 8 |
| Optimizer | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.00001 |
| Scheduler | OneCycleLR |
| Loss function | Relative L2 Loss |

The best trained checkpoint included in this repository is `transolver_best_model.pth`.

## 6. Evaluation Results

The following values are reported in `Results/evaluation_metrics.csv`.

| Metric | Result |
|---|---:|
| Mean Relative L2 Error | 0.006529 |
| Standard Deviation of Relative L2 Error | 0.003407 |
| Mean Absolute Error | 0.002365 |
| Root Mean Squared Error | 0.006118 |
| R² Score | 0.998035 |
| Pearson Correlation | 0.999018 |

These are the recorded evaluation results for the trained model.

## 7. Results and Visualizations

The `Results/` directory contains:

- Actual versus predicted Mach number comparison
- Error distribution
- Error across test cases
- Best-case Mach number contours
- Median-case Mach number contours
- Worst-case Mach number contours
- Evaluation metrics and representative test cases

## 8. Installation and Usage

Install the required packages:

```bash
pip install -r requirements.txt
```

### Notebook workflow

1. `01_Data_Preparation.ipynb` — Dataset preparation.
2. `02_Transolver_Model.ipynb` — Model implementation.
3. `04_Model_Training.ipynb` — Model training.
4. `05_Evaluation.ipynb` — Model evaluation.
5. `data_visualization.ipynb` — Data and result visualization.

The notebooks include Google Colab/Google Drive integration. For local execution, update the relevant dataset and checkpoint paths and adapt Colab-specific cells as necessary.

## 9. Notes

- The dataset is not hosted in this repository due to its size.
- The best model checkpoint is included.
- Intermediate training checkpoints are excluded.
- Evaluation outputs and visualizations are included.
- Reproducing the results requires the original dataset and a compatible Python/PyTorch environment.

---

**Author:** Rakshyak Dhakal  
**Department:** Mechanical and Aerospace Engineering  
**Institution:** IOE, Pulchowk Campus, Tribhuvan University, Nepal