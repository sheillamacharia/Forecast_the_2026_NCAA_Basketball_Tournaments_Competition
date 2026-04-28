# 🏀 March Madness 2026: Predictive Modeling Pipeline

An end-to-end Machine Learning pipeline designed for the Kaggle "March Machine Learning Mania" competition. This project uses historical regular-season "Four Factors" data to predict the win probability of every possible matchup in the 2026 NCAA Tournament.

## 🚀 Performance Summary
* **Best Model:** Logistic Regression
* **Validation Accuracy:** 76.12%
* **Validation Brier Score:** 0.1538
* **Strategy:** Ensemble Blending (40% Logistic / 60% XGBoost)

---

## 🛠️ The Pipeline Architecture

### 1. Data Engineering: The "Perspective Flip"
Raw tournament data is provided in a "Winner vs. Loser" format, which creates a target bias. I implemented a transformation to represent every game twice—once from the perspective of each team—ensuring a balanced dataset ($y=0.5$).

### 2. Feature Engineering: The Four Factors
I focused on Dean Oliver's **Four Factors**, which are statistically proven to be the most predictive elements of basketball success:
* **eFG% (Effective Field Goal Percentage):** Adjusts for the value of 3-point shots.
* **TO% (Turnover Percentage):** Measures ball security per possession.
* **OR% (Offensive Rebounding Percentage):** Captures second-chance scoring opportunities.
* **FT Rate:** Measures a team's ability to draw fouls and score at the line.

I also integrated **Tournament Seeds** as a numerical feature to act as an "expert consensus" proxy.

### 3. Model Logic: Differentials & Symmetry
To compare teams effectively, the model trains on **Differentials** (Team A Stat - Team B Stat). This forces the model to learn the relative strength between opponents rather than memorizing specific team IDs.

---

## 📊 Model Comparison & Validation

I utilized **Leave-One-Season-Out (LOSO)** validation. This method trains the model on all historical data except for one specific year, which is then used for testing. This is the only way to truly simulate the "blind" nature of a future tournament.

| Model | Accuracy | Brier Score | Characteristics |
| :--- | :--- | :--- | :--- |
| **Logistic Regression** | **76.12%** | **0.1538** | Highly stable, excellent calibration. |
| **XGBoost** | **73.88%** | **0.1593** | Captured non-linear upsets but was prone to overfitting. |

### The 2026 Ensemble
The final 2026 submission used a weighted blend. By combining the stability of Logistic Regression with the complexity of XGBoost, the ensemble provides a "hedged" probability that is more robust against tournament volatility.

---

## 📁 Repository Structure
```text
├── data/                         # CSV files (Seeds, Results, Ordinals,Submissions)
├──.gitignore
├── index.ipynb    # Full ML Pipeline
└── README.md