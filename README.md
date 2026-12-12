# Fast Food Sales Analysis

Exploratory data analysis of 1,000 orders from the Balaji Fast Food Sales dataset (April 2022 to March 2023), using Python, pandas, Matplotlib and Seaborn.

## Objectives

- Track how sales change month by month
- Compare items by units sold and by revenue
- Compare payment methods
- Compare orders and sales across times of day
- Find which items earn the most at each time of day
- Compare order value distribution across items

## Key Figures

| Metric | Value |
|---|---|
| Orders | 1,000 |
| Units sold | 8,162 |
| Total revenue | ₹275,230 |

## Dataset

1,000 rows and 10 columns.

| Column | Description |
|---|---|
| `order_id` | Order identifier |
| `date` | Date of sale |
| `item_name` | Item sold |
| `item_type` | Fastfood or Beverages |
| `item_price` | Price per unit |
| `quantity` | Units in the order |
| `transaction_amount` | Order value |
| `transaction_type` | Cash or Online (some values missing) |
| `customer_gender` | Male or Female |
| `time_of_sale` | Morning, Afternoon, Evening, Night or Midnight |

## Data Cleaning

- Checked for duplicate rows (none found)
- Filled 107 missing `transaction_type` values with `Unknown`, rather than guessing the method
- Converted `date` to datetime
- Compared `transaction_amount` with `item_price × quantity`

## Insights

- **Monthly trend:** January 2023 had the highest sales and June 2022 the lowest.
- **Volume vs revenue:** Cold coffee sold the most units (1,361), while Sandwich earned the most revenue (₹65,820).
- **Lowest performer:** Vadapav ranked last in both units (1,006) and revenue (₹20,120).
- **Payments:** Cash led with 476 orders (₹132,840), followed by Online with 417 (₹110,595). Another 107 orders (₹31,795) are marked Unknown.
- **Gender split:** 512 orders are recorded as Male and 488 as Female.
- **Time of day:** Night brought the most revenue (22.6%). Order counts were fairly even, from 190 to 205.
- **Item and time:** Sandwich at night was the strongest combination (₹17,520), and Aalopuri in the evening the weakest (₹2,720).
- **Order value:** Sandwich had the highest median order value (₹480), followed by Frankie (₹400) and Cold coffee (₹360). Vadapav had the lowest (₹140).

## Visualizations

### Sales Trend Over Time
![Sales trend](images/01_Sales_Trend_Over_Time.png)

### Units Sold vs Revenue by Item
![Items](images/02_Items_Unit_Vs_Item_Sales.png)

### Orders by Gender
![Gender](images/03_Customer_Data.png)

### Payment Methods
![Payments](images/04_Payment_Amount_Vs_Payment_Orders.png)

### Time of Sale
The pie chart shows the share of revenue; the bar chart shows order counts.

![Time of sale](images/05_Sales_Analysis_By_Time.png)

### Revenue by Item and Time of Sale
![Heatmap](images/06_Item_Time_Heatmap.png)

### Order Value Distribution by Item
![Boxplot](images/07_Order_Value_Boxplot.png)

## Project Structure

```
├── data/
│   └── Balaji_Fast_Food_Sales.csv
├── images/
├── fast_food_sales_analysis.ipynb
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/RamandeepSaini2003/fast-food-sales-analysis
cd fast-food-sales-analysis
python -m pip install -r requirements.txt
python -m pip install notebook
python -m notebook fast_food_sales_analysis.ipynb
```
