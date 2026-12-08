# Electronics Store Data Analysis

An end-to-end data analysis project using **Python, Pandas, NumPy, Matplotlib and Seaborn**. It cleans a messy electronics store sales dataset, builds new features, and answers business questions about products, revenue, customers, payments and returns.

## Dataset

- **File:** `electronics_store_dataset.csv`
- **Size:** 300 orders, 16 columns (296 orders after cleaning)
- **Period:** 05 Jan 2025 to 13 Oct 2026

| Column | Description |
|---|---|
| `order_id` | Unique order ID |
| `customer_name`, `gender`, `age`, `city` | Customer details |
| `product`, `brand` | What was bought |
| `unit_price`, `quantity`, `total_amount` | Pricing details |
| `warranty_months` | Warranty period |
| `payment_method`, `channel` | How and where the order was placed |
| `order_date` | Date of the order |
| `rating`, `returned` | Customer rating and return status |

## What I Did

**1. Loaded and explored the data**
- Checked shape, columns, data types and missing values.

**2. Cleaned the data**
- Checked for duplicates (none found).
- Fixed 87 missing values across 15 columns using calculation (`total_amount = unit_price x quantity`), mean, mode, or `'Unknown'`.
- Removed extra spaces and fixed inconsistent text (e.g. `F` to `Female`, `credit card` to `Credit Card`).
- Converted number-words (`twenty`, `two`, `five`) and currency text (`$`, `dollars`) to numbers.
- Standardized mixed date formats into one format.
- Removed 4 rows with no order date.

**3. Transformed the data**
- Created new columns: `order_year`, `order_month`, `age_group`, `order_size` (Low / Medium / High) and `returned_flag` (1 or 0).

**4. Analyzed the data**
- Using **Pandas** and **Seaborn/Matplotlib**: orders per product, payment method share, age distribution, revenue per product, gender-wise orders, return rate per product, and a correlation heatmap.
- Using **NumPy**: total revenue, average order value, variance, standard deviation and percentiles.

## Key Findings

- Total revenue is **15,155,214** and the average order value is about **51,200**.
- **Monitor** has the most orders (40), but **Laptop** brings the highest revenue (26% of the total).
- **Laptop, Camera and Smartphone** together make up **62.5%** of revenue.
- **Net Banking** is the most used payment method (23.6%), but all methods are close.
- Customers are aged 18 to 70, with an average age of 43.
- The overall return rate is **54.4%**, and **Laptop** has the highest (69%).
- `unit_price` and `total_amount` are strongly related (0.87).
- The average order value is much higher than the median (26,748), because a few very expensive orders pull it up.

**Suggestion:** Laptop is the top revenue product and also the most returned, so reducing Laptop returns should be a priority.

## Project Structure

```
├── electronics_store_dataset.csv   # Raw dataset
├── project.ipynb                   # Full analysis notebook
├── requirements.txt                # Python libraries needed
└── README.md                       # Project description
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/lochan9207/YOUR-REPO-NAME.git
   cd pandas-project
   ```
2. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook:
   ```bash
   jupyter notebook project.ipynb
   ```

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Author

**lochan9207**
