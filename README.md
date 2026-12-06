# Group Expense Sharing System (GPay Style)

Hi! This is my data science assignment where I built a simple group expense tracker and splitter using Python. It takes raw transaction data from two groups (`Goa_Trip` and `Roommates`), cleans up the messy entries, calculates how much each person owes or gets back, and plots a couple of basic charts.

## What this code does
1. **Cleans the raw data:** 
   - Drops rows where the amount is missing (`NaN`).
   - Removes duplicate entries (like `TXN02` which was entered twice).
   - Fixes messy name formatting (like changing `"arun "` to `"Arun"`).
2. **Splits the expenses:**
   - **Equal Split:** Divides the bill equally among Arun, Priya, and Karthik.
   - **Weighted Split:** Splits uneven bills based on percentages (50% Arun, 30% Priya, 20% Karthik).
   - **Refunds:** Subtracts refunded amounts from the person who paid and reduces everyone's share equally.
3. **Final Settlement:** Compares how much each person actually paid against their fair share to show who needs to pay and who should receive money.
4. **Visualizations:** Creates a bar chart for spending by category and a pie chart showing who paid the most.

## Tools & Libraries Used
- Python
- Pandas (for tables and data cleaning)
- NumPy
- Matplotlib (for the bar and pie charts)

## Final Output Summary
After cleaning the 9 raw rows down to 7 valid transactions, here is the final settlement:
- **Arun:** Paid Rs. 7,800 | Fair Share: Rs. 7,100 -> **Receives Rs. 700**
- **Priya:** Paid Rs. 3,500 | Fair Share: Rs. 6,700 -> **Pays Rs. 3,200**
- **Karthik:** Paid Rs. 9,000 | Fair Share: Rs. 6,500 -> **Receives Rs. 2,500**

## How to run it
You can click the **Open in Colab** button inside `Untitled3.ipynb` to run the cells directly in your browser, or download the `.ipynb` file and run it using Jupyter Notebook.
