# 📊 Sales & Revenue Analysis Dashboard

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://daprojects-rc8u8u8hzdlmaec2bsl9zu.streamlit.app/)

**Live Demo:** [Click here to view the dashboard](https://daprojects-rc8u8u8hzdlmaec2bsl9zu.streamlit.app/)

---

## 🚀 Project Overview

This project is an **interactive data analysis dashboard** built with **Python + Streamlit**. It supports quick exploratory analysis by letting users either:
- turn on **Demo Mode** to explore the built-in Sample Superstore dataset (`data/superstore.csv`), or
- upload their own **CSV** or a **PDF containing tables**.

The app automatically detects column types, applies dynamic filters, generates summary metrics/insights, and renders interactive Plotly charts. It is deployed on **Streamlit Cloud**.

![Dashboard preview](images/dashboard.png)

---

## 📌 Key Features (as implemented)

| Feature | Description |
|---|---|
| **Demo Mode** | Loads the built-in `data/superstore.csv` sample dataset with one toggle (no upload needed). |
| **CSV Upload** | Upload any CSV and analyze it without a fixed schema. |
| **PDF Table Extraction** | Extracts tables from PDFs via `pdfplumber` and lets you choose a table when multiple are found. |
| **Automatic Type Coercion** | Cleans column names and attempts numeric/datetime conversion for object columns. |
| **Dynamic Filters** | Multi-select filters for low-cardinality categorical columns (up to 5) and a date-range filter when a datetime column exists. |
| **Overview Metrics** | Rows, columns, missing-data %, and numeric-column count for the filtered view. |
| **KPI Summary** | Select any numeric column to view Sum / Average / Max / Min. |
| **Auto Insights** | Flags IQR outliers, top missing-value columns, strongest correlation (if present), and the most common category value. |
| **Interactive Charts** | Category breakdown (bar), numeric distribution (histogram), correlation heatmap, scatter plot, and monthly trend-over-time (when date + numeric columns exist). |
| **Data Export** | Download the filtered dataset as `filtered_data.csv`. |

> Note: The bundled Sample Superstore CSV contains **9,994 rows × 13 columns** (no date column). Date filtering/trend charts activate when a dataset includes a parseable date column.

---

## ✅ Problems Solved

### Business / analysis problems
- **Fast data exploration without code:** turns a raw CSV into an interactive view for slicing, summarizing, and visualizing data.
- **Quick quality checks:** surfaces missing values and potential outliers early in the analysis workflow.
- **Pattern discovery:** helps identify category/segment performance, distributions, relationships, and correlations (e.g., sales/profit patterns in the Superstore sample).
- **Shareable output:** enables filtered-data export for downstream reporting.

### Technical / deployment problems (from commits & code)
- **Streamlit Cloud read-only NumPy array error (fixed):** correlation matrix is copied with `to_numpy(copy=True)` before `np.fill_diagonal(...)` to avoid mutating a read-only array (`Fix read-only numpy array error for Streamlit cloud deployment`).
- **Deployment/runtime stability:** pinned Python runtime with `runtime.txt` (`python-3.12`) and iterated on requirements for Streamlit Cloud compatibility (minimal requirements, moved to `dashboard/requirements.txt`).
- **Flexible ingestion:** added robust loading/coercion flow and demo-mode fallback so the app can run with the bundled sample dataset or user uploads.

---

## 🧠 Skills Learned

- **Data analysis & EDA:** data profiling, missing-value checks, outlier detection (IQR), correlation analysis, grouping/aggregation.
- **Data visualization:** building interactive charts (bar, histogram, heatmap, scatter, trend line) with Plotly.
- **Python app development:** modular helper functions, type coercion, defensive error handling, and user-friendly UI states.
- **Pandas/NumPy workflows:** filtering, aggregation, datetime handling/resampling, numeric conversion, correlation matrices.
- **Deployment:** Streamlit Cloud deployment, dependency/runtime management (`requirements.txt`, `runtime.txt`), and debugging cloud-specific issues.

---

## 🛠️ Tools & Libraries Used

**App runtime (from `dashboard/requirements.txt`):**
- `streamlit>=1.28.0`
- `pandas>=2.0.0`
- `plotly>=5.14.0`
- `pdfplumber>=0.10.0` (PDF table extraction)

**Also used in code / project:**
- `numpy` (used in `dashboard/app.py` for numeric detection/correlation handling)
- Python runtime pin: `python-3.12` (`runtime.txt`)

**Notebook EDA (`notebooks/eda_visualization.ipynb`):**
- `pandas`, `matplotlib.pyplot`, `seaborn`

**Sample dataset:**
- `data/superstore.csv` (Sample Superstore-style retail data; 9,994 rows, 13 columns)

---

## 📈 Sample Superstore Insights (from notebook/EDA)

- **Regional performance:** West region leads in total sales (sample analysis).
- **Category performance:** Technology is among the top sales categories; profitability varies by sub-category.
- **Profitability risk:** some high-sales sub-categories (e.g., Tables) can show weak/negative profit due to discounting.
- **Relationships:** Sales and Profit show a positive but noisy relationship (visible in scatter/correlation analysis).

---

## 📁 Project Structure

```text
sales-revenue-analysis-dashboard/
├── dashboard/
│   ├── app.py                  # Streamlit dashboard (demo mode + CSV/PDF analysis)
│   └── requirements.txt        # App dependencies
├── data/
│   └── superstore.csv          # Sample Superstore dataset (demo mode)
├── notebooks/
│   └── eda_visualization.ipynb # EDA notebook (pandas/matplotlib/seaborn)
├── images/
│   └── dashboard.png           # Dashboard screenshot/preview
├── runtime.txt                 # Streamlit Cloud Python runtime (python-3.12)
├── .gitignore                  # Ignores IDE/cache/venv files
└── README.md                   # Project documentation
```

---

## ▶️ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pexov26/sales-revenue-analysis-dashboard.git
   cd sales-revenue-analysis-dashboard
   ```

2. **(Optional) Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # macOS/Linux: source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r dashboard/requirements.txt
   ```

4. **Run the Streamlit app:**
   ```bash
   streamlit run dashboard/app.py
   ```

5. **Use the app:**
   - Toggle **Demo Mode** in the sidebar to load `data/superstore.csv`, or
   - Upload your own CSV/PDF file.

---

## 🔮 Future Upgrades

- **Enhance Superstore-specific analytics mode:** detect Sales/Profit/Discount columns and show profit margin, loss-making sub-categories, and top-N cities/regions views.
- **Improve data-quality tooling:** duplicate-row checks, type override controls, and downloadable insight/report summaries.
- **Performance & UX:** caching for large uploads, pagination, and clearer schema profiling.
- **Testing & CI:** add basic unit tests for loaders/type coercion and a lint/check workflow.
