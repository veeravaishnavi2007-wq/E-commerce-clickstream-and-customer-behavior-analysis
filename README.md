# Smart E-Commerce Customer Behaviour Analysis and Shopping Journey Intelligence Using Python

A final-year Data Science & Business Intelligence academic project built in **Jupyter Notebook (`.ipynb`)** using Python to analyze online shopping clickstream behaviour, sequential browsing journeys, and unsupervised session segmentation on the **e-shop clothing 2008** dataset.

> **Scope Note:** The dataset records anonymous **browsing clicks** (`165,474` click events across `24,026` sessions) and does **not** contain purchase, checkout, or revenue records. All metrics, visualizations, and cluster personas strictly describe browsing behaviour and product interest.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `ecommerce_customer_behaviour_analysis.ipynb` | Complete executable Jupyter Notebook (Modules 1–11) with code, tables, 21 embedded plots, K-Means clustering, and insights |
| `e-shop clothing 2008.csv` | Semicolon-separated (`;`) clickstream dataset (`165,474` rows × `14` columns) |
| `Customer_behaviour_analysis.pptx` | Project presentation slides |
| `E_Commerce_Clickstream_Customer_Behaviour_Analysis_Report.pdf` | Academic project report |

---

## Dataset Overview

- **Source File:** `e-shop clothing 2008.csv` (`sep=";"`)
- **Scale:** `165,474` click events, `24,026` unique browsing sessions (`session ID`), `217` clothing models (`page 2 (clothing model)`), `47` countries/domain origins, `5` months (`April–August 2008`)
- **Data Quality:** `0` missing values and `0` duplicate records
- **Columns (`14` raw + `7` decoded in notebook):** `year`, `month`, `day`, `order`, `country`, `session ID`, `page 1 (main category)`, `page 2 (clothing model)`, `colour`, `location`, `model photography`, `price`, `price 2`, `page`

---

## Notebook Structure (Modules 1–11)

1. **Module 1 – Introduction:** Project background, problem statement, objectives, scope, and technologies.
2. **Module 2 – Dataset Loading:** Loading semicolon-separated CSV, inspecting shape, schema, and column dictionary.
3. **Module 3 – Data Cleaning:** Missing-value and duplicate checks with defensive handling logic.
4. **Module 4 – Data Decoding:** Creating separate human-readable columns (`country_name`, `category_name`, `colour_name`, `location_name`, `photography_type`, `price_above_avg`, `month_name`) while preserving raw numeric columns and `page 2` model codes.
5. **Module 5 – Exploratory Data Analysis (EDA):** Numerical/categorical summaries, cardinality, frequency distributions, country breakdown, and category-wise price statistics.
6. **Module 6 – Data Visualisation:** 13 core visualisations covering geography, categories, top models, colours, 2×3 page image positions, En Face vs. Profile photography, price distributions, monthly/daily trends, catalog page depth, price tiers, and session click depth.
7. **Module 7 – Shopping Journey Analysis:** Session click depth, top 10 longest sessions, unique models & categories explored per session, entry vs. exit categories, and category-to-category transition probability matrix.
8. **Module 8 – Advanced Behaviour Analysis:** Price vs. browsing correlations, category model concentration, colour preferences across categories, layout × photography mix, country-level session comparisons, and monthly shifts.
9. **Module 9 – Machine Learning (K-Means Clustering):** `StandardScaler` normalization, Elbow & Silhouette evaluation (`k = 2..8`), `k = 4` K-Means segmentation, 2D PCA visualization, and standardized cluster profiling.
10. **Module 10 – Findings and Business Insights:** Dynamically generated executive summary and practical UX/merchandising recommendations.
11. **Module 11 – Conclusion and Future Enhancement:** Summary of achievements, dataset limitations, and future research directions.

---

## Key Observed Findings

- **Category Interest:** **Trousers** attracts the most clicks (`30.06%`), followed closely by **Sale** (`23.42%`), **Blouses** (`23.31%`), and **Skirts** (`23.21%`). Top viewed model is **`B4`** (`3,579` clicks).
- **Geography:** **Poland** accounts for `80.96%` of total clicks, followed by **Czech Republic** (`10.88%`) and **Lithuania** (`2.47%`).
- **Colour & Photography:** **Black** (`17.99%`) and **Blue** (`17.68%`) lead overall colour views; **En Face** photography accounts for `73.99%` of clicks versus `26.01%` for **Profile**.
- **Layout & Page Depth:** `56.48%` of all clicks occur on **Page 1**, and **Top Left** (`20.87%`) and **Top Middle** (`20.17%`) positions capture the highest engagement.
- **Pricing:** Product prices range from `$18` to `$82` (overall mean `$43.80`, median `$43.00`). **Skirts** has the highest mean viewed price (`$51.19`), while **Sale** has the lowest (`$36.23`).
- **Shopping Journeys:** Average session length is `6.89` clicks (`median = 4.0`, `20.99%` single-click sessions), viewing `6.17` unique models across `1.85` categories on average. Top cross-category transition is **`Trousers -> Blouses`** (`3,206` transitions).
- **Session Behaviour Clusters (`k = 4`):**
  - *Quick Lower-Price Focused Browsers* (`32.91%`, avg `2.70` clicks, `$37.25` avg price)
  - *Moderate Cross-Category Browsers* (`30.95%`, avg `10.05` clicks, `2.71` categories)
  - *Brief Higher-Price Selective Browsers* (`30.92%`, avg `3.44` clicks, `$53.38` avg price)
  - *Deep Multi-Category Explorers* (`5.22%`, avg `34.96` clicks, `3.36` categories, avg max page `4.02`)

---

## Technologies Used

- Python 3
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn (`StandardScaler`, `KMeans`, `silhouette_score`, `PCA`)
- Jupyter Notebook

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/veeravaishnavi2007-wq/E-commerce-clickstream-and-customer-behavior-analysis.git
   cd E-commerce-clickstream-and-customer-behavior-analysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch Jupyter and open `ecommerce_customer_behaviour_analysis.ipynb`:
   ```bash
   jupyter notebook ecommerce_customer_behaviour_analysis.ipynb
   ```
