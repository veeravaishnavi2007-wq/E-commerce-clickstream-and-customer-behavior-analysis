# Smart E-Commerce Customer Behaviour Analysis and Shopping Journey Intelligence Using Python

E-commerce-clickstream-and-customer-behavior-analysis built in **Jupyter Notebook (`.ipynb`)** using Python to analyze online shopping clickstream behaviour, sequential browsing journeys, and unsupervised session segmentation on the **e-shop clothing 2008** dataset.

> **Scope Note:** The dataset records anonymous **browsing clicks** (`165,474` click events across `24,026` sessions) and does **not** include purchase, checkout, or revenue records. All metrics, visualizations, and cluster personas strictly describe browsing behaviour and product interest.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `ecommerce_customer_behaviour_analysis.ipynb` | Complete executable Jupyter Notebook (70 cells: 25 Markdown, 45 Code) with code, tables, 21 embedded plots, K-Means clustering, and insights |
| `e-shop clothing 2008.csv` | Semicolon-separated (`;`) clickstream dataset (`165,474` rows × `14` columns) |
| `Customer_behaviour_analysis.pptx` | Project presentation slides |
| `E_Commerce_Clickstream_Customer_Behaviour_Analysis_Report.pdf` | project report |

---

## Dataset Overview

- **Source File:** `e-shop clothing 2008.csv` (`sep=";"`)
- **Scale:** `165,474` click events, `24,026` unique browsing sessions (`session ID`), `217` clothing models (`page 2 (clothing model)`), `47` countries/domain origins, `5` months (`April–August 2008`)
- **Data Quality:** `0` missing values and `0` exact duplicate records
- **Columns (`14` raw + `7` decoded in notebook):** `year`, `month`, `day`, `order`, `country`, `session ID`, `page 1 (main category)`, `page 2 (clothing model)`, `colour`, `location`, `model photography`, `price`, `price 2`, `page`

---

## Notebook Workflow & Sections

The notebook (`ecommerce_customer_behaviour_analysis.ipynb`) is organized into **9 sections**:

1. **Dataset Loading** — Imports Python data/ML libraries, loads `e-shop clothing 2008.csv`, previews the first 5 records, and inspects the `165,474 × 14` schema and data types.
2. **Data Cleaning** — Checks per-column missing values (`0`) and exact duplicates (`0`), confirming all `165,474` click records are intact.
3. **Data Decoding** — Maps numeric codes into 7 readable columns (`country_name`, `category_name`, `colour_name`, `location_name`, `photography_type`, `price_above_avg`, `month_name`) while preserving raw numeric columns and `page 2` model codes (`165,474 × 21`).
4. **Exploratory Data Analysis (EDA)** — Computes dataset overview stats, numerical `describe()`, feature cardinality, categorical frequency distributions, top 15 countries, and overall/category-wise price statistics.
5. **Data Visualisation** — Generates 13 core visualizations:
   - Country-wise browsing activity (Top 10 vs. rest of world)
   - Most viewed clothing categories
   - Top 15 most viewed clothing models (`page 2`) coloured by category
   - Popular clothing colours (all 14 colours)
   - Clothing image position preference & 2×3 webpage click heatmap
   - En Face vs. Profile photography comparison (bar & donut chart)
   - Product price distribution (histogram, KDE & boxplot)
   - Category-wise price comparison (boxplots with mean markers)
   - Monthly browsing activity (clicks & unique sessions, April–August)
   - Daily browsing activity (days 1–31)
   - Website catalog page popularity (Pages 1–5)
   - Price classification distribution (`price 2`: above category average vs. not)
   - Session-wise browsing activity (clicks per session & depth tiers)
6. **Shopping Journey Analysis** — Analyzes session sequences (`session ID`, `order`), top 10 longest sessions, unique models & categories explored per session, entry vs. exit category shares, category transition probability heatmap, and top 10 cross-category transitions.
7. **Advanced Behaviour Analysis** — Examines price vs. click order/page correlations, category product depth & top 3 models per category, colour preferences within each category, image position & photography mix by category, top 8 country-level session metrics, and monthly category/session shifts.
8. **Machine Learning – K-Means Clustering** — Scales 5 session features (`total_clicks`, `unique_models`, `unique_categories`, `avg_price`, `max_page`) with `StandardScaler`, evaluates `k = 2..8` using the Elbow method and Silhouette score, fits `k = 4` K-Means, and visualizes clusters via 2D PCA and standardized Z-score heatmaps.
9. **Findings and Business Insights** — Dynamically computes and prints the executive summary of observed browsing intelligence directly from the dataset and clustering results.

---

## Key Observed Results

- **Category Interest:** **Trousers** leads with `30.06%` of clicks (`49,742`), followed by **Sale** (`23.42%`), **Blouses** (`23.31%`), and **Skirts** (`23.21%`). Top viewed model is **`B4`** (`3,579` clicks).
- **Geography:** **Poland** contributes `80.96%` of clicks (`133,963` clicks across `19,582` sessions), followed by **Czech Republic** (`10.88%`) and **Lithuania** (`2.47%`).
- **Colour & Photography:** **Black** (`17.99%`) and **Blue** (`17.68%`) lead colour clicks; **En Face** photography accounts for `73.99%` of clicks versus `26.01%` for **Profile**.
- **Layout & Page Depth:** `56.48%` of clicks occur on **Page 1**; **Top Left** (`20.87%`) and **Top Middle** (`20.17%`) positions draw the highest engagement.
- **Pricing:** Prices range from `$18` to `$82` (mean `$43.80`, median `$43.00`). **Skirts** has the highest mean viewed price (`$51.19`), followed by **Trousers** (`$46.71`), **Blouses** (`$40.29`), and **Sale** (`$36.23`).
- **Shopping Journeys:** Mean session length is `6.89` clicks (median `4.0`, max `195`, `20.99%` single-click sessions), with `6.17` unique models and `1.85` categories viewed per session on average. Top cross-category transition is **`Trousers -> Blouses`** (`3,206` transitions).
- **K-Means Session Clusters (`k = 4`, Inertia `48,167.58`, Silhouette `0.3064`):**
  - *Quick Lower-Price Focused Browsers* (`7,906` sessions | `32.91%`, avg `2.70` clicks, `$37.25` avg price)
  - *Moderate Cross-Category Browsers* (`7,437` sessions | `30.95%`, avg `10.05` clicks, `2.71` categories)
  - *Brief Higher-Price Selective Browsers* (`7,428` sessions | `30.92%`, avg `3.44` clicks, `$53.38` avg price)
  - *Deep Multi-Category Explorers* (`1,255` sessions | `5.22%`, avg `34.96` clicks, `3.36` categories, avg max page `4.02`)

---

## Technologies Used

- Python 3
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn (`StandardScaler`, `KMeans`, `silhouette_score`, `PCA`)
- Jupyter Notebook

---

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/veeravaishnavi2007-wq/E-commerce-clickstream-and-customer-behavior-analysis.git
   cd E-commerce-clickstream-and-customer-behavior-analysis
   ```
2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Update `DATA_PATH` in **Cell 2** of `ecommerce_customer_behaviour_analysis.ipynb` to `"e-shop clothing 2008.csv"` if running outside the original local directory, then open and run the notebook:
   ```bash
   jupyter notebook ecommerce_customer_behaviour_analysis.ipynb
   ```
