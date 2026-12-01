# Do discounted products sell more units?

Group project for **RM402E – Statistics & Data Analysis** at **Rennes School of Business (2026)**.

## About the project

For this course project, we chose a retail dataset, applied statistical methods in Python, and documented our decisions and results in a Google Colab notebook.

We study how discounts are associated with daily unit sales. We compare sales on days with and without a discount for the same product in the same store. We also test whether a linear regression model can predict future daily sales more accurately than a simple historical average.

## Files

| File | Content |
| --- | --- |
| [RM402E_Retail_Inventory_Group_Project.ipynb](RM402E_Retail_Inventory_Group_Project.ipynb) | Notebook with the Python code, charts, results and interpretations |
| [retail_store_inventory(1).csv](retail_store_inventory%281%29.csv) | Dataset with 73,100 records and 15 columns | Dataset with 73,100 records and 15 columns, downloadable from Kaggle |

We used the synthetic [Retail Store Inventory Forecasting Dataset from Kaggle](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset). It covers 20 products across five stores. Each row represents one product in one store on one day.

## Technologies used

- **Python** for the analysis
- **Google Colab** to run the notebook
- **pandas** for data preparation and descriptive statistics
- **SciPy** for the normality check, paired t-test and confidence interval
- **scikit-learn** for linear regression and model evaluation
- **Matplotlib** for the charts

## Methods

- Data quality checks for missing values, duplicates and observation keys
- Descriptive statistics and visual comparisons of sales on days with and without a discount
- A paired t-test across 100 store–product combinations, with a Shapiro–Wilk test and Q–Q plot to assess the distribution of the paired differences
- Multiple linear regression compared with a historical-average baseline on the final 90 days

## Main results

- The dataset contained **no missing values or duplicate store–product–day records**. All 100 store–product combinations had days with and without a discount.
- On average, sales were **1.06 units higher** on discounted days. The paired t-test gave **p = 0.334**, with a 95% confidence interval from **−1.10 to +3.22 units** under the test assumptions.
- The average differences varied by store, from **−2.91 to +7.77 units** per product per day.
- Linear regression achieved a test MAE of **88.46 units**, compared with **88.48 units** for the historical-average baseline. Both forecasts had practically the same average error on the test period.

![Observed and predicted mean sales on test dates](sales_forecast.png)
- *Daily averages across the 100 store–product combinations. The reported MAE is
calculated at the individual store–product–day level.*

## Conclusion

The paired comparison gave insufficient evidence of an average sales difference between days with and without a discount. The store-level results show that the overall average hides variation across stores.

The linear regression added little predictive value over the historical average on the final 90 days. For this dataset, the historical average is a useful starting point for forecasting. Because the data are synthetic and discounts were not randomly assigned, the results do not establish a causal effect of discounts in real stores.

## How to run the notebook

1. Download `RM402E_Retail_Inventory_Group_Project.ipynb` and open it in Google Colab.
2. Download `retail_store_inventory.csv` from the linked Kaggle page and upload it in Colab’s **Files** panel.
3. Select **Runtime → Run all**.

## Team members

- Jocelyn Junior Sena ADAHOU
- Suhani Ulhas ADALINGE
- Christina CASTEDELLO
- Chaithanyashree DHANYA KUMAR
- Hiba MOUNACH
