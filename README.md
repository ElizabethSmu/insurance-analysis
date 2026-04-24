# Insurance Analysis

## Overview

This project focuses on insurance portfolio analytics: from loading and merging raw data to feature preparation, anomaly detection, and client/policy clustering.  
The goal is to build interpretable segments and provide practical, data-driven insights based on visualizations and descriptive analysis.

## Project Structure

- `Data_loading.ipynb` — data ingestion from multiple sources, format harmonization, currency conversion, and assembly of a unified dataset.
- `Data_preporation.ipynb` — data preparation: missing/duplicate checks, missing value handling, anomaly detection (tree-based approach via `IsolationForest`), and creation of the final analytical table.
- `Cluster_analysis.ipynb` — feature scaling and encoding, clustering algorithm selection, number-of-clusters tuning, segment interpretation, and conclusions.
- `images/` — saved charts and visual outputs used in the report.

## Requirements

The project was developed in Jupyter Notebook (Python 3.9+).

Main libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `plotly`
- `scikit-learn`
- `scipy`
- `clustergram`
- `requests`

Installation example:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy clustergram requests
```

## Dataset

### Sources

The project combines data from multiple sources:

- clients (`CASE_CLIENTS.xlsx`)
- contracts (`CASE_CONTRACTS.xlsx`)
- losses/claims (`CASE_LOSSES.xlsx`)
- exchange rates (XML/CSV, used to convert monetary values into USD)

### Final Analytical Dataset Attributes

Core attributes of the final analytical table (used in preparation and clustering):

- `contract_num` — contract number.
- `product_name` — insurance product name.
- `client_id` — client identifier.
- `contract_status` — contract status.
- `currency_name` — contract currency.
- `country` — country.
- `sex` — client gender.
- `age` — client age.
- `duration` — policy duration.
- `price` — policy price in original currency.
- `price_usd` — policy price in USD.
- `insurance_amount` — insured amount in original currency.
- `insurance_amount_usd` — insured amount in USD.
- `loss_payout_amt` — claim payout amount in original currency.
- `loss_payout_amt_usd` — claim payout amount in USD.
- `anomaly` — binary anomaly label (0/1) created at the data preparation stage.

## Steps in Project

### 1. Data loading (`Data_loading.ipynb`)

- Import of source tables for clients, contracts, and losses.
- Ingestion and transformation of exchange rate data.
- Type normalization and technical-field cleanup.
- Conversion of monetary metrics to USD.
- Merge of source tables into a single resulting dataset.

### 2. Data preparation (`Data_preporation.ipynb`)

- Validation of data structure, duplicates, and missing values.
- Rule-based imputation of missing values in financial features.
- Feature subset design for anomaly control.
- Anomaly detection with `IsolationForest` (an ensemble of decision trees).
- Additional outlier validation via IQR boundaries and correction of extreme values.
- Creation of a final prepared dataset for clustering.

### 3. Cluster analysis (`Cluster_analysis.ipynb`)

- Categorical encoding and numeric feature scaling.
- Comparison of clustering approaches (Agglomerative vs KMeans).
- Optimal cluster count selection using dendrograms, elbow curve, and silhouette score.
- Cluster visualization (including t-SNE projections) and profile interpretation.
- Segment-level insights: gender/age composition, policy price level, insured amounts, and payouts.

## Results

### Key clustering outcomes

- The optimal number of segments is **4 clusters** (confirmed by dendrogram structure, elbow method, and peak silhouette score).
- For this dataset, **Agglomerative clustering** performed better: cluster shapes are non-convex/elongated, where `KMeans` is less suitable.
- Gender distribution is relatively similar across clusters, while **cluster sizes differ**, which is important for marketing and risk prioritization.

### Cluster interpretation

- **Cluster 1** — the most premium segment: highest policy prices and highest insured amounts.
- **Cluster 2** — a more balanced segment: mid-range policy prices, median age around 40, and the smallest share of 50+ clients among payout recipients.
- **Cluster 3** — the key loss-heavy segment: despite price levels comparable to cluster 2, it shows the **largest claim payout amounts**.
- **Cluster 4** — the most budget-oriented segment: lowest policy prices and lower insured amounts.

### Business conclusions

- The main risk-management focus should be on **50+ clients**, since they account for the largest share of claim payouts.
- For underwriting, cluster 3 should be monitored separately: payout intensity is higher than expected for its price segment.
- For portfolio growth and campaign planning, cluster 2 can be prioritized as a relatively stable mid-price segment.

### Visual results


![Cluster sizes and gender shares](images/male-female ratio and cluster sizes.png)

![Age distribution by cluster](images/distribution of ages by clusters.png)

![Price distribution by cluster](images/distribution of prices by clusters.png)

![Insured amount distribution by cluster](images/distribution of insurance payment amounts by clusters.png)

![Loss payout distribution by cluster](images/distribution of loss payments by clusters.png)
