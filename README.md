# retail-demand-forecasting-inventory-optimization
End-to-end demand forecasting and inventory optimization framework for multi-category retail supply chains (Python, ML, simulation, dashboards).

---

## Project Overview

Retail supply chains face the challenge of balancing product availability with inventory costs. This project develops a data-driven framework to:

- Forecast demand accurately using statistical and ML models
- Quantify forecast uncertainty
- Optimize inventory policies (safety stock, reorder points, EOQ)
- Simulate different replenishment policies
- Analyze cost-service trade-offs
- Propose scalable system architecture

---

## Dataset

The project uses a multi-store, multi-category retail dataset (2022–2024) with features including:

- Store ID, Product ID, Category, Region  
- Inventory Level, Units Sold, Units Ordered  
- Price, Discount, Promotions, Competitor Pricing  
- Weather Conditions, Holidays, Seasonality  

*(Dataset source: Kaggle – retail_store_inventory)*

---

## Project Structure
report/
00_Project_Charter.md
notebooks/
01_data_understanding.ipynb
02_feature_engineering.ipynb
03_forecasting_models.ipynb
04_inventory_optimization.ipynb
05_simulation.ipynb
src/
forecasting.py
inventory.py
simulation.py
data/
README.md

---

## Technologies Used

- Python (pandas, numpy, sklearn, xgboost)  
- statsmodels (time series models)  
- Matplotlib / Seaborn (visualization)  
- Tableau / Power BI (dashboard) – optional  

---

## Expected Impact

- Reduce holding costs by 10–20%  
- Improve forecast accuracy by 15–25%  
- Maintain service level ≥ 95%  
- Enable data-driven, scalable replenishment decisions

---

