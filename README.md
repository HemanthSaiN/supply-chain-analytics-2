# AI-Powered Supply Chain Analytics Platform

## Project Overview
End-to-end data analytics project analyzing 180,519 supply chain orders
for DataCo - a global retail company operating across 5 regions.

Built to identify operational inefficiencies, predict late deliveries,
and provide data-driven business recommendations.

---

## Business Problems Solved

| Problem | Solution |
|---------|---------|
| Why are 54.8% of orders late? | Logistics analytics |
| Which products drive most profit? | Product analysis |
| Which regions need urgent attention? | Regional KPI analysis |
| Can we predict late deliveries? | ML classification model |
| What should management prioritize? | Data-driven recommendations |

---

## Key Findings

- 54.8% of all orders arrive late - company wide crisis
- Europe and LATAM generate $21M revenue but have 55%+ late rate
- Fishing category is hidden champion - $756K profit despite being 5th in orders
- Dell Laptop earns $157 profit per order - 4x higher than average
- 93.8% of late deliveries predicted by scheduled shipment days alone
- Same Day shipping breaks its 0-day promise averaging 0.48 days

---

## Technical Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts |
| SQLite | SQL analytics |
| Scikit-learn | Machine learning |
| Jupyter | Interactive notebooks |

---

## Project Structure

supply-chain-ai-project/
    data/
        raw/                    Original dataset
        cleaned/                Processed data and SQL results
    notebooks/
        01_data_understanding   Analysis and ML
        02_business_report      Report generation
    models/
        late_delivery_predictor Trained ML model
    reports/
        01_executive_summary    Key metrics dashboard
        02_sales_dashboard      Regional performance
        03_product_analysis     Product insights
        04_ml_results           Model performance
        05_recommendations      Action items
    README.md

---

## Machine Learning Model

Algorithm: Random Forest Classifier
Features: 5 business variables
Training Data: 144,415 orders
Test Data: 36,104 orders
Accuracy: 69%
Late Delivery Precision: 83%

Key Finding:
Scheduled shipment days alone predict 93.8% of late deliveries
indicating systemic overpromising of delivery windows.

---

## Business Recommendations

1. Fix Delivery Promises - Adjust windows to match capacity
2. Invest in Fishing and Camping - Highest profit margin categories
3. Grow Electronics - Dell Laptop 4x avg profit per order
4. Priority Fix Europe and LATAM - $21M revenue at risk
5. Review Shipping Contracts - Premium modes breaking SLAs

---

## Author
Hemanth Nagesh
Data Analyst | Supply Chain Analytics
