# Netflix Movie Recommendation System Using SVD

## 1. Project Overview

This project focuses on building a Movie Recommendation System using the Netflix Prize Dataset. It uses Collaborative Filtering with Singular Value Decomposition (SVD) to generate personalized movie recommendations based on users' historical movie ratings.

The project includes data preprocessing, Exploratory Data Analysis (EDA), model development, hyperparameter tuning, model evaluation, and personalized movie recommendations.

## 2. Problem Statement

With a large number of movies available on OTT platforms, users may find it difficult to discover content that matches their interests.

This project aims to address this problem by recommending movies based on users' previous rating patterns using Collaborative Filtering.

## 3. Objectives

- Preprocess and clean the Netflix Prize Dataset.
- Perform Exploratory Data Analysis (EDA).
- Analyze user rating patterns and movie popularity.
- Build a Collaborative Filtering recommendation model using SVD.
- Optimize model parameters using hyperparameter tuning.
- Evaluate model performance using RMSE and MAE.
- Generate personalized movie recommendations.

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Scikit-Surprise

## 5. Dataset

The project uses the Netflix Prize Dataset.

**Dataset files:**
- `combined_data_1.txt` – Contains movie IDs, user IDs, ratings, and rating dates.
- `movies.csv` – Contains movie IDs and movie titles.

**Dataset statistics after preprocessing:**

| Description | Count |
|---|---:|
| Total ratings | 24,053,764 |
| Unique users | 470,758 |
| Unique movies | 4,499 |
| Missing values | 0 |
| Duplicate user-movie pairs | 0 |
| Average rating | 3.60 |

The original ratings dataset is approximately 500 MB and is not included in this repository.

## 6. Project Methodology

### Step 1: Data Loading and Preprocessing
- Loaded the Netflix Prize Dataset.
- Extracted movie IDs, user IDs, ratings, and dates.
- Cleaned and structured the data.
- Checked missing values and duplicate records.

### Step 2: Exploratory Data Analysis (EDA)
- Analyzed rating distributions.
- Examined user rating behavior.
- Identified popular movies.
- Analyzed average movie ratings and rating counts.

### Step 3: Collaborative Filtering
- Prepared user-movie-rating data.
- Created training and testing datasets.
- Used Singular Value Decomposition (SVD) for collaborative filtering.

### Step 4: SVD Model Development
- Built the original SVD recommendation model.
- Trained the model using 800,000 ratings.
- Evaluated predictions on 200,000 test ratings.

### Step 5: Hyperparameter Tuning
Used GridSearchCV with 3-fold cross-validation to identify better model parameters.

**Selected parameters:**
- n_factors: 50
- n_epochs: 20
- lr_all: 0.005
- reg_all: 0.05

### Step 6: Personalized Movie Recommendations
- Generated predicted ratings for unseen movies.
- Ranked movies based on predicted ratings.
- Generated the top 10 recommendations for a selected user.
- Verified that recommendations contained no previously watched movies or duplicate titles.

## 7. Model Evaluation

The model was evaluated using two performance metrics:

- **RMSE (Root Mean Squared Error):** Measures prediction error, penalizing larger errors more heavily.
- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted ratings.

### Original vs Tuned SVD Model

| Model | RMSE | MAE |
|---|---:|---:|
| Original SVD | 1.0041 | 0.7981 |
| Tuned SVD | 0.9834 | 0.7828 |

### Model Improvement

- RMSE improvement: **2.05%**
- MAE improvement: **1.93%**

The tuned SVD model achieved better prediction performance than the original model.

## 8. Recommendation Results

The tuned SVD model successfully generated the top 10 personalized movie recommendations for a selected user.

Recommendations were ranked according to their predicted ratings.

Validation results:
- Total recommendations generated: 10
- Already watched movies: 0
- Duplicate recommended titles: 0

## 9. Project Outputs

The `outputs/` folder contains:

- `model_comparison.csv` – Comparison of original and tuned SVD model performance.
- `top_10_recommendations.csv` – Sample personalized movie recommendations.

## 10. Project Structure

```text
Netflix-Movie-Recommendation-System-Using-SVD/
│
├── notebooks/
│   └── NetflixProject.ipynb
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── movies.csv
│
├── outputs/
│   ├── model_comparison.csv
│   └── top_10_recommendations.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 11. How to Run the Project

1. Clone this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Download the Netflix Prize ratings dataset.
4. Place the required dataset files in the appropriate data folders.
5. Open `NetflixProject.ipynb` using Jupyter Notebook.
6. Update dataset file paths if necessary.
7. Execute the notebook cells in sequence.

## 12. Conclusion

This project demonstrates how Collaborative Filtering and Singular Value Decomposition can be used to develop a personalized movie recommendation system.

Hyperparameter tuning improved the model's RMSE by 2.05% and MAE by 1.93% compared with the original SVD model.

The final system successfully generated personalized movie recommendations based on predicted user ratings.

## Author

Created as a Data Analytics and Machine Learning Capstone Project.
