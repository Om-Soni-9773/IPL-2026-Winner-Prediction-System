# 🏏 IPL 2026 Winner Prediction System

## Project Overview
The IPL 2026 Winner Prediction System is a Machine Learning project designed to analyze historical Indian Premier League (IPL) data and predict possible tournament outcomes.

The project uses historical IPL ball-by-ball data from 2008–2025 to identify team performance patterns, engineer important features, train multiple machine learning models, and estimate winning probabilities for IPL 2026 teams.

It also supports match-by-match predictions based on the 2026 tournament schedule.

## Key Features
- Historical IPL Data Analysis (2008–2025).
- Data Cleaning and Preprocessing.
- Feature Engineering for Team Performance.
- Team Strength and Venue-Based Analysis.
- Multiple Machine Learning Models.
- IPL 2026 Tournament Winner Probability Prediction.
- Match-by-Match Prediction System.
- Model Performance Comparison.
- Data Visualization and Prediction Reports.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Random Forest
- XGBoost
- LightGBM
- Extra Trees
- Neural Networks
- Matplotlib
- Seaborn
- SQLite
- SHAP
- Optuna

## Machine Learning Models
The project uses multiple algorithms:
1. Random Forest
2. XGBoost
3. LightGBM
4. Extra Trees
5. Neural Network
6. Ensemble Model

## Project Structure
- `main.py` – Main project execution.
- `config.py` – Project configuration.
- `IPL.csv` – Historical IPL dataset.
- `ipl-2026-UTC.csv` – IPL 2026 fixture dataset.
- `src/data/` – Data collection and preprocessing.
- `src/features/` – Feature engineering.
- `src/models/` – Machine learning models.
- `src/prediction/` – Prediction and visualization modules.
- `notebooks/` – IPL prediction analysis notebook.
- `tests/` – Project testing files.

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Run the Project

Run the complete pipeline:

```bash
python main.py --mode all
```

You can also execute individual steps:

```bash
python main.py --mode setup
python main.py --mode train
python main.py --mode predict
python main.py --mode visualize
```

## Project Objective
The main objective is to apply Machine Learning, Data Analysis, and Predictive Modeling techniques to cricket statistics and historical IPL performances to generate data-driven predictions for IPL 2026.

## Disclaimer
Predictions are based on historical data and trained machine learning models. Actual tournament results may differ.

## License
MIT License
