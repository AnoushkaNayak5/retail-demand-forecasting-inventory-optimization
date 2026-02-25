# Project Charter: Retail Demand Forecasting & Inventory Optimization

## 1. Business Context

Retail supply chains must balance product availability with inventory costs. Over-forecasting leads to excess inventory and high carrying costs, while under-forecasting causes stockouts, lost sales, and customer dissatisfaction. This project analyzes multi-store, multi-category retail data (2022–2024) to develop a scalable forecasting and inventory optimization framework.

---

## 2. Problem Statement

Design an integrated demand forecasting and replenishment framework that minimizes total inventory cost while maintaining a 95% service level across store-product combinations.

---

## 3. Project Objectives

- Compare statistical and machine learning forecasting models  
- Quantify forecast uncertainty  
- Design safety stock and reorder point policies  
- Evaluate EOQ-based ordering  
- Simulate inventory performance under different policies  
- Analyze cost-service trade-offs  
- Propose scalable system architecture  

---

## 4. Key Performance Indicators (KPIs)

- **Forecast Accuracy** – MAPE, RMSE  
- **Service Level** – 1 − (Stockout Units / Total Demand)  
- **Fill Rate** – Fulfilled Units / Total Demand  
- **Inventory Turnover** – Annual Demand / Average Inventory  
- **Total Cost** – Holding + Ordering + Stockout Cost  

---

## 5. Modeling Scope

- **Granularity:** Store × Product × Week  
- **Forecast Horizon:** 1–4 weeks ahead  
- **Time Period:** 2022–2024  
- **Service Level Target:** 95%  

---

## 6. Assumptions

- Lead Time by category: Grocery=1wk, Clothing=2wks, Electronics=3wks  
- Ordering Cost (S): $100 per order  
- Holding Cost (H): 20% annually  
- Demand variability estimated from residuals of forecast models  

---

## 7. Expected Business Impact

- Reduce holding costs by 10–20%  
- Improve forecast accuracy by 15–25%  
- Maintain service levels ≥95%  
- Enable scalable, data-driven replenishment decisions
