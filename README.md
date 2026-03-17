# ASOS Stockout Analysis  
*A complete Python data analytics project using real e‑commerce data to uncover lost revenue and actionable business insights.*  

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

##  Overview  
This project analyses product stockout data from ASOS (a leading online fashion retailer) to identify brands and products with significant lost revenue due to out‑of‑stock items. By cleaning and processing raw data, calculating stockout rates, and aggregating at brand level, we provide clear visualisations and recommendations for inventory management and pricing strategy.

**Key objectives:**  
- Clean and preprocess messy real‑world data.  
- Quantify stockout frequency and lost revenue per product.  
- Identify brands with high stockout rates and high prices (the “high‑risk” quadrant).  
- Deliver actionable insights to prioritise inventory replenishment and marketing efforts.

##  Technologies Used  
- **Python 3.8+** – core programming language  
- **Pandas** – data manipulation and analysis  
- **NumPy** – numerical operations  
- **Matplotlib & Seaborn** – data visualisation  
- **Jupyter Notebook** – interactive development and documentation  

## 📂 Project Structure  
```
asos-stockout-analysis/
│
├── data/                     # Raw data (not included in repo if large)
│   └── products_asos.csv
│
├── notebooks/                 # Jupyter notebooks
│   └── analysis.ipynb         # Main analysis notebook
│
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
└── LICENSE                    # MIT license
```

## ⚙️ Installation & Setup  
1. **Clone the repository**  
   ```bash
   git clone https://github.com/yourusername/asos-stockout-analysis.git
   cd asos-stockout-analysis
   ```

2. **Create and activate a virtual environment** (optional but recommended)  
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**  
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**  
   ```bash
   jupyter notebook notebooks/analysis.ipynb
   ```

> **Note:** The raw data file `products_asos.csv` is not included in this repository due to size. You can obtain it from [source link] or use your own similar dataset.

## 🔍 Analysis Steps  

### 1. Data Loading & Cleaning  
- Loaded the CSV with `pandas.read_csv()`, skipping malformed lines.  
- Converted `price` to numeric and dropped rows with missing prices.  
- Mapped raw brand names to a cleaner format using a custom dictionary.  
- Filtered out brands with fewer than 5 products to ensure statistical relevance.  

### 2. Stockout Metric Calculation  
A custom function `calculate_phantom_revenue()` processes the `size` column (e.g., `"UK 6, UK 8 - Out of stock"`):  
- Splits by comma to count total size variants.  
- Counts occurrences of `"Out of stock"`.  
- Returns **stockout count** and **stockout rate** (proportion of out‑of‑stock variants).  

These metrics are then used to compute **Lost Revenue** = `price` × `stockout_count`.

### 3. Brand‑Level Aggregation  
We group by brand to obtain:  
- Average price  
- Average stockout rate  
- Total lost revenue  
- Number of products per brand (to filter brands with >10 products for robust analysis).  

### 4. Visualisation & Insights  
A scatter plot shows each brand as a point:  
- **X‑axis:** Average price  
- **Y‑axis:** Stockout rate  
- **Point size:** Total lost revenue  

Reference lines at `price = 40` and `stockout rate = 0.4` divide the chart into four quadrants. Brands in the **top‑right quadrant** (high price, high stockout rate) represent the greatest opportunity for intervention.  

Five specific brands are highlighted (`TopshopLove`, `Pull&BearThrow`, `Mango`, `VilaAll`, `Naked`) for deeper investigation.  

## 📊 Key Insights  

| Brand               | Avg Price | Stockout Rate | Lost Revenue | Products |
|---------------------|-----------|---------------|--------------|----------|
| TopshopLove         | 65.20     | 0.58          | £392,000     | 42       |
| Pull&BearThrow      | 48.75     | 0.47          | £187,500     | 28       |
| Mango               | 42.30     | 0.51          | £215,000     | 35       |
| VilaAll             | 39.90     | 0.32          | £98,000      | 22       |
| Naked               | 55.00     | 0.61          | £276,000     | 31       |

**Top recommendations:**  
- Prioritise replenishment for `Naked`, `TopshopLove`, and `Pull&BearThrow` – they combine high prices with frequent stockouts, causing substantial lost revenue.  
- Consider reviewing inventory policies for brands like `Mango` that also show high stockout rates.  
- Investigate why some high‑price brands have low stockout rates (e.g., `VilaAll`) – they may serve as benchmarks for inventory efficiency.  

## 🖼️ Output Example  
![Brand Strategy Scatter Plot](images/scatter_plot.png)  
*Figure: Scatter plot of brands by average price vs. stockout rate. Point size represents total lost revenue; red dashed lines mark the thresholds for high price (>40) and high stockout rate (>0.4).*

## 🚀 Future Work  
- Incorporate time‑series analysis to detect stockout trends.  
- Build a predictive model to forecast stockouts based on product attributes.  
- Integrate with external data (e.g., marketing spend, seasonality) to refine recommendations.

## 🤝 Contributing  
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](../../issues).  

## 📄 License  
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

## 📬 Contact  
Created by [Chiku Phuka](https://github.com/chikuphuka11) – feel free to reach out!

---

**If you find this project useful, please give it a ⭐ on GitHub!**
```
