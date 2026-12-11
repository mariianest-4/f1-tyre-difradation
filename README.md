# f1-tyre-degradation analyis
F1 Tyre Degradation Analysis

A Python machine learning project exploring tyre degradation and its impact on Formula 1 lap times.

- Project Overview

This project analyses how tyre compound and tyre age can influence lap times in Formula 1.

It uses Python data analysis libraries and a Ridge Regression model to estimate tyre degradation patterns across three tyre compounds: SOFT, MEDIUM and HARD.

- Project Objectives

Explore the relationship between tyre age and lap time.
Compare degradation patterns across tyre compounds.
Apply machine learning to motorsport data analysis.
Evaluate model performance using regression metrics.

- Technologies Used

Python
NumPy
Pandas
Scikit-learn
FastF1 (optional data-loading integration)

- Project Features

Synthetic Formula 1 lap data generation.
Tyre compound comparison.
Tyre degradation analysis.
Ridge Regression model.
Model evaluation using MAE and R².

- Current Results

The demonstration dataset contains 400 lap records.
Metric   Results
MAE      0.4136 seconds
R²       0.2875

- Estimated Tyre Degradation

The demonstration model produced the following estimated degradation at tyre age 20:

Compound          Estimated degradation
SOFT              1.2905 sec
MEDIUM            0.7311 sec
HARD              0.2195 sec

Note: These results are based on synthetic demonstration data and should not be interpreted as actual Formula 1 race telemetry.

- How to Run

1. Clone the repository

git clone YOUR_REPOSITORY_URL

2. Install dependencies

pip install -r requirements.txt

3. Run the analysis

python run.py

📁 Project Structure

f1-tyre-degradation/

│

├── data_loader.py

├── tyre_degradation.py

├── run.py

├── requirements.txt

├── .gitignore

└── README.md

-  What I Learned

Python programming and project structure.
Data manipulation with Pandas.
Numerical analysis with NumPy.
Introductory machine learning with Scikit-learn.
Regression model evaluation.
Working with GitHub and Codespaces.
