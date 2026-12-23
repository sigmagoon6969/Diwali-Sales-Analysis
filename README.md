# Diwali Sales EDA

Exploratory data analysis (EDA) of Diwali sales data using Python (`pandas`, `numpy`, `matplotlib`, and `seaborn`) in Google Colab.

## Dataset & Cleaning

- **Source file:** `/content/Diwali Sales Data.csv` (loaded with `encoding='unicode_escape'`)
- **Initial shape:** `(11251, 15)`
- **Dropped empty columns:** `Status` and `unnamed1` (0 non-null values)
- **Missing values:** Removed 12 rows with null `Amount` values via `dropna(inplace=True)`
- **Final shape:** `(11239, 13)` with `Amount` cast to `int64`

### Summary Stats (`df.describe()`)

- **Age:** mean `35.41`, median `33.0`, range `12`–`92`
- **Orders:** mean `2.49`, range `1`–`4`
- **Amount:** mean `9453.61`, median `8109.0`, range `188`–`23952`

## Key Findings

- **Gender:** Female customers outnumber male customers and account for more total spend (`74,335,853` vs. `31,913,276`).
- **Age Group:** The `26–35` age bracket has the highest buyer counts, led by women.
- **Geography:** Top states by orders and revenue include Uttar Pradesh, Maharashtra, and Karnataka (per the top-10 bar plots).
- **Occupation:** IT Sector (`1,583`), Healthcare (`1,408`), Aviation (`1,310`), Banking (`1,137`), and Govt (`854`) lead record counts and revenue charts.
- **Product Categories:** Highest row counts are `Clothing & Apparel` (`2,655`), `Food` (`2,490`), `Electronics & Gadgets` (`2,087`), and `Footwear & Shoes` (`1,059`).
- **Top SKUs:** Plotted top 10 `Product_ID` values by total `Orders` (including `P00265242`, `P00110942`, `P00237542`, etc.).

## Notebook Structure

1. Imports and CSV loading
2. Shape, head, info, null checks, column drops, and dtype casting
3. Univariate and grouped visualizations (`countplot` and `barplot` with `bar_label`) across `Gender`, `Age Group`, `State`, `Marital_Status`, `Occupation`, `Product_Category`, and `Product_ID`
4. Summary conclusion

## Caveats

- Verify the `Marital_Status` (`0`/`1`) mapping before citing marital-status claims from the chart captions (`describe()` reports a mean of `0.42`).
- Check for duplicate `User_ID` / `Product_ID` rows if computing unique customer or per-user spend metrics.
