# Flipkart-Minutes-AI-Assignment-JN25SM001
AI-based demand forecasting for Flipkart Minutes – Abhilasha Verma, JN25SM001
# AI-Based Demand Forecasting for Flipkart Minutes

## Student Details

- Name: Abhilasha Verma
- Roll Number: JN25SM001
- Subject: Artificial Intelligence
- Industry: Quick Commerce / Retail

## Assignment Topic

Flipkart Minutes Takes the Quick Commerce Fight to Smaller Cities

## Project Objective

This project uses machine learning to forecast weekly demand and explore how AI can support inventory planning, staffing and promotional decisions in quick commerce.

## Dataset

The project uses the [Kaggle Food Demand Forecasting dataset](https://www.kaggle.com/datasets/kannanaikkal/food-demand-forecasting).

The dataset contains meal-delivery records. It serves as an academic proxy and does not represent actual Flipkart Minutes operations.

## Models Used

- Baseline
- Ridge Regression
- Random Forest
- HistGradientBoosting

## Results

HistGradientBoosting achieved the lowest validation RMSE.

| Metric | Validation | Holdout |
| MAE | 83.1 | 71.2 |
| RMSE | 205.1 | 129.7 |
| R² | 0.763 | 0.780 |

## Tools Used

Python, pandas, NumPy, matplotlib, seaborn and scikit-learn.

## Project Files

- `Flipkart_Minutes_AI_Assignment.ipynb` — Complete Python analysis
- `Flipkart_Minutes_AI_Presentation.pptx` — Final presentation
- `DATASET_DOCUMENTATION.md` — Dataset details
- `REFERENCES.md` — Sources
- `visualisations/` — Analysis charts

## How to Run

1. Download the notebook.
2. Download the four dataset files from Kaggle.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Upload the datasets or place them alongside the notebook.
5. Run all cells in order.

## Conclusion

Demand forecasts can help guide weekly stock and staffing decisions. Operational use would require validation on actual company data.
