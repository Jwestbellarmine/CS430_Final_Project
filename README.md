# Predicting Online Shopper Purchasing Intention

## Overview
This project evaluates how accurately browsing behavior, session timing, and visitor characteristics predict whether an online store session ends in a purchase (`Revenue`) across 12,330 website sessions (15.47% purchases). To test for late-funnel feature dependence, five classifiers and tuned variants are compared on the same stratified 80/20 split both **with** and **without** `PageValues`.

## Repository Contents
* `CS430_Final_Project_Online_Shoppers_Final.ipynb` – Complete, Python notebook (EDA, cleaning, leak-free pipelines, tuning, feature importance, and subgroup error analysis)
* `online_shoppers_intention.csv` – Raw dataset (12,330 rows × 18 columns)
* 
## How to Run
1. Open the `.ipynb` file in **Google Colab** or **Jupyter Notebook**.
2. Place `online_shoppers_intention.csv` in the same working directory (or `/content/` in Colab).
3. Run all cells from top to bottom (`Runtime → Run all`). All models use `random_state=42` for reproducibility.

## AI Assistance Statement
AI was used to assist in making the code in the `.ipynb` file.
