<h1 align="center">Team Analytics Avengers</h1>

# Movie Recommender System (Collaborative Filtering via SVD)

A personalized movie recommendation engine built in Python using **Matrix Factorization via Singular Value Decomposition (SVD)** on the MovieLens 100k dataset (`Movie_Ratings.xlsx`). It predicts unobserved ratings for existing users and projects newly onboarded (cold-start) users directly into the learned latent taste space for immediate top-$N$ recommendations.

---

## Key Highlights

- **Sparsity-Aware User–Item Matrix**: Pivots 100,000 explicit ratings (`1`–`5`) across **943 users** and **1,664 unique movie titles** (`93.70%` sparse) with per-user mean-centering and zero-filling.
- **Latent Factor Tuning**: Evaluates $k \in \{10, 20, 35, 50, 75, 100\}$ on an 80/20 train/test split using **RMSE** and **MAE** (`k = 10` achieves `RMSE = 0.9843`, `MAE = 0.7795`).
- **Existing-User Inference**: Reconstructs the dense rating matrix $\hat{R} = U \cdot \Sigma \cdot V^T + \mu_{\text{user}}$ (clipped to $[1, 5]$) and ranks top-$N$ unwatched titles.
- **Cold-Start New-User Projection**: Maps any new user's initial ratings $\tilde{r}_{\text{new}}$ into the $k$-dimensional latent space via $u_{\text{new}} = \tilde{r}_{\text{new}} \cdot V \cdot \Sigma^{-1}$ without retraining the model.

---

## Repository Structure

```text
.
├── movie_recommender_svd.ipynb   # End-to-end EDA, SVD training, validation & inference notebook
├── Movie_Ratings.xlsx            # MovieLens 100k workbook (movies, users, ratings, citation)
├── README.md
└── .gitignore
```

---

## Dataset Overview (`Movie_Ratings.xlsx`)

| Sheet | Shape | Description |
| :--- | :--- | :--- |
| `movies` | `1,682 × 20` | `Movie_ID`, `Movie_Title`, and 18 binary genre indicators (`Action` through `Western`) |
| `users` | `943 × 4` | `User_ID`, `Age`, `Gender`, `Occupation` |
| `ratings` | `100,000 × 3` | Explicit `1`–`5` ratings (`mean = 3.530`, `median = 4.0`, `std = 1.126`) |

---

## Tech Stack

- **Language**: Python 3.12
- **Data & Linear Algebra**: `pandas`, `numpy`, `scipy` (`scipy.sparse.linalg.svds`)
- **Evaluation**: `scikit-learn` (`train_test_split`, `mean_squared_error`, `mean_absolute_error`)
- **Visualization**: `matplotlib`, `seaborn`
- **Excel I/O**: `openpyxl`

---

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/Stellar-Prex/Collaborative-Filtering-Recommendation-Movie-Recommender.git
   cd Collaborative-Filtering-Recommendation-Movie-Recommender-
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy scipy scikit-learn matplotlib seaborn openpyxl jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook movie_recommender_svd.ipynb
   ```
   Execute all cells from top to bottom to reproduce the EDA plots, SVD validation curve, existing-user recommendations, and cold-start new-user projections.
