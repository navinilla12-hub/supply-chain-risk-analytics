# supply-chain-risk-analytics

Project Overview:
This project analyzes shipment risk factors in supply chain logistics using data analytics and visualization techniques. The goal is to identify patterns that contribute to shipment delays, supplier risks, and route risks.
The analysis helps organizations monitor operational risks and improve supply chain reliability through data-driven insights.

Dataset Description:
The dataset contains simulated shipment data including delivery performance, supplier risk metrics, and operational indicators.
1. Key attributes include:
2. ETA deviation hours
3. Weather impact level
4. Route risk index
5. Carrier reliability
6. Tracking gaps
7. Shipment value
8. Supplier risk score
9. Carrier delay rate
10. Overall shipment risk score
11. Risk tier classification
Total records analyzed: 10,000 shipments

Project Objectives:
1. Analyze shipment delays and delivery deviations
2. Identify major risk factors affecting shipments
3. Understand relationships between suppliers, carriers, and route risk
4. Detect high-risk shipments
5. Generate insights for supply chain risk mitigation

Tools and Technologies:
Python
Pandas
NumPy
Matplotlib
Seaborn
Google Colab / Jupyter Notebook
GitHub

Data Analysis Performed:
Data Cleaning
1. Missing value inspection
2. Duplicate removal
3. Data type validation

Exploratory Data Analysis:
1. Shipment delay distribution
2. Weather impact on delivery performance
3. Carrier reliability analysis
4. Route risk vs shipment risk
5. Supplier risk impact

Risk Analysis:
1. High-risk shipment identification
2. Risk tier distribution
3. International vs domestic shipment comparison

Statistical Analysis:
1. Correlation analysis between risk variables
2. Identification of major shipment risk drivers

Key Insights:
1. Shipments with higher route risk indexes show significantly higher risk scores.
2. Carrier reliability strongly impacts shipment delay deviation.
3. Supplier risk scores correlate with shipment risk tiers.
4. International shipments demonstrate slightly higher operational risk.
5. Delayed shipments are significantly more likely to be classified as high risk.

Repository Structure:
supply-chain-risk-analytics
1. shipment_risk_analysis.ipynb
2. shipment risk dataset.csv
3. cleaned_shipment_risk_dataset.csv
4. README.md
   
Business Impact:
This analysis demonstrates how organizations can use analytics to:
1. Monitor supply chain risk
2. Identify operational bottlenecks
3. Improve carrier performance tracking
4. Reduce shipment delays
5. Support data-driven logistics decision making
