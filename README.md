# Retail Discounts and Daily Sales Forecasting

This university group project was completed for **RM402E – Statistics & Data Analysis**
at **Rennes School of Business**. The assignment asked us to choose a dataset,
apply statistical methods in Python, and explain our decisions and findings
in a reproducible Google Colab notebook.

## Research question

How are discounts associated with daily unit sales, and how accurately can we
predict units sold for future days at existing store–product combinations
using information available before the sales day?

## Dataset

We used the synthetic [Retail Store Inventory Forecasting Dataset on Kaggle](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset).
It contains 73,100 daily records covering five stores and twenty products.

## Approach and findings

1. We checked data quality and visualised sales on days with and without discounts.
2. We used a paired t-test to compare average sales within each store–product
   combination. The test did not provide sufficient evidence of an average
   difference (p = 0.334).
3. We evaluated linear regression on the final 90 days. Its mean absolute error
   was 88.46 units per store–product–day, compared with 88.48 for the historical
   average baseline. The difference was practically negligible.

## Run the notebook

1. Open the [project notebook](RM402E_Retail_Inventory_Group_Project.ipynb)
   and download it.
2. Download `retail_store_inventory.csv` from the linked Kaggle dataset.
3. Open the notebook in Google Colab, upload the CSV in the Files pane, and
   select **Runtime → Run all**.
