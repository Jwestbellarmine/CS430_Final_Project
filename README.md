# Predicting Online Shopper Purchasing Intention

**Author:** Jayden West  
**Course:** CS-430-01 Machine Learning – Final Project  
**Dataset:** [UCI Online Shoppers Purchasing Intention Dataset](https://doi.org/10.24432/C5F88Q) (Sakar et al., 2019)

## Overview
This project evaluates how accurately browsing behavior, session timing, and visitor characteristics predict whether an online store session ends in a purchase (`Revenue`) across 12,330 website sessions (15.47% purchases). To test for late-funnel feature dependence, five classifiers and tuned variants are compared on the same stratified 80/20 split both **with** and **without** `PageValues`.

## Key Results
* **Best Model:** Threshold-Tuned Gradient Boosting
* **With `PageValues` (`t = 0.30`):** `0.9284` ROC-AUC | `0.6659` F1 (`72.8%` recall, `61.4%` precision)
* **Without `PageValues` (`t = 0.22`):** `0.7611` ROC-AUC | `0.4106` F1 (`54.7%` recall, `32.9%` precision)

## Repository Contents
* `CS430_Final_Project_Online_Shoppers_Final.ipynb` – Complete, reproducible Python notebook (EDA, cleaning, leak-free pipelines, tuning, feature importance, and subgroup error analysis)
* `online_shoppers_intention.csv` – Raw dataset (12,330 rows × 18 columns)
* `Jayden West CS-Machine Learning Final Project Final Submission.docx` – Written final report
* `Machine Learning Final Project Presentation_Edited.pptx` – Final presentation slides

## How to Run
1. Open the `.ipynb` file in **Google Colab** or **Jupyter Notebook**.
2. Place `online_shoppers_intention.csv` in the same working directory (or `/content/` in Colab).
3. Run all cells from top to bottom (`Runtime → Run all`). All models use `random_state=42` for reproducibility.

## AI Assistance Statement
AI was used to assist in making the code in the `.ipynb` file.