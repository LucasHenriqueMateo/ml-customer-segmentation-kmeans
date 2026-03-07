# Marketing Customer Segmentation & Classification 
Unsupervised segmentation of 8,950 credit card holders into 7 behavioral clusters using K-Means, PCA, and a deep autoencoder for dimensionality reduction.

---

## Key Results

| Metric | Value |
|---|---|
| Customers analyzed | 8,950 |
| Features used | 17 behavioral variables |
| Missing values imputed | 314 (MINIMUM_PAYMENTS: 313, CREDIT_LIMIT: 1) |
| PCA variance explained (2 components) | 48% |
| Optimal number of clusters | 7 |
| Autoencoder encoding dimension | 7 |
| Autoencoder final training loss | ~0.12 (epoch 40) |

---

## Highlights

- **Cluster 6 is the highest-value segment**: average balance of $4,692 with purchases reaching $16,622 — these customers use the card actively for large transactions and represent the top revenue opportunity for premium campaigns.

- **Cluster 4 is the most profitable for interest revenue**: average balance of $5,007 paired with $5,122 in cash advances and a low purchase frequency of 0.31, indicating revolving behavior with minimal full repayment — classic high-interest cardholders.

- **Cluster 3 drives transactional volume**: average purchases of $3,083 with a purchase frequency of 0.93 and $957 in installments — these are frequent, installment-oriented buyers ideal for loyalty programs and co-branded offers.

- **Cluster 5 is the dormant segment**: average balance of only $104 and the lowest balance frequency (0.37), suggesting inactive or emergency-only cardholders — reactivation campaigns with low-friction offers could unlock latent spend.

- **Cluster 0 represents responsible installment users**: $919 in purchases dominated by installments ($711) with near-zero cash advance ($207) and high purchase frequency (0.88) — a stable, low-risk segment well-suited for credit limit expansion offers.

- **PCA alone captures only 48% of variance**, justifying the use of a deep autoencoder (500→500→2000→7 encoding) to preserve non-linear structure before final clustering — Cluster 7 was visually separable in PCA space while clusters 1–6 overlapped, confirming the need for the richer representation.

---

## Notebook Structure

| Section | Description |
|---|---|
| Data Import | Downloads dataset via Kaggle API, extracts CSV, loads into DataFrame |
| Exploratory Analysis | Descriptive statistics, missing value detection, duplicate check, distribution histograms, correlation heatmap |
| Optimal Cluster Count | StandardScaler + PCA (2 components), Elbow Method over k = 1–19 on PCA-reduced data |
| K-Means Clustering | KMeans (k=7) on full scaled data, cluster center inverse-transform, per-cluster histogram analysis |
| Autoencoder | Deep autoencoder (4-layer encoder/decoder) trained for 40 epochs; encoder used to compress 17 features into 7 dimensions |
| Cluster Profiling | Business interpretation of each cluster with behavioral labels and actionable conclusions |

---

## Stack

pandas · numpy · scikit-learn · matplotlib · seaborn · tensorflow / keras · joblib

---

## How to Run

1. Create a new Kaggle notebook and enable GPU accelerator (recommended for autoencoder training).
2. Add the dataset **Customer Segmentation** (`mahnazarjmand/customer-segmentation`) via *Add Data* — the notebook downloads it programmatically via `kaggle datasets download`.
3. Set the CSV path to `/kaggle/working/Customer_Data (1).csv` (matches the extracted filename).
4. Run all cells in order — total runtime is approximately 5–8 minutes including autoencoder training.

---

## Data Source

[https://www.kaggle.com/datasets/mahnazarjmand/customer-segmentation](https://www.kaggle.com/datasets/mahnazarjmand/customer-segmentation)
