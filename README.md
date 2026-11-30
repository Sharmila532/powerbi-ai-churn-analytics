# AI-Powered Customer Churn & Revenue Diagnostic Dashboard (Google Colab + Power BI)

An end-to-end **Data Analytics & AI-Assisted BI** project combining a **Google Colab** Python/Scikit-Learn data modeling & churn scoring notebook with a 3-page **Power BI Desktop** dashboard powered by a Star Schema semantic model, custom DAX measures, and **Power BI's built-in AI visuals** (*Key Influencers*, *Decomposition Tree*, *Smart Narrative*, and *Anomaly Detection*).

## Key Analytical Insights

1. **Statistical Churn Drivers (`Key Influencers`):** Month-to-Month contracts, Manual Invoice billing, and 3+ support tickets within 90 days emerge as the strongest churn multipliers.
2. **Revenue Loss Root-Cause (`Decomposition Tree`):** AI splits isolate `Churned MRR` by contract tier, region, and acquisition channel in two clicks.
3. **Time-Series Spike Detection (`Anomaly Detection` & `Smart Narrative`):** Automatically flags Q3 2026 churn anomalies and generates dynamic executive summaries.
4. **Actionable Retention List:** Scores active subscribers via Scikit-Learn Logistic Regression (`01_churn_star_schema_scoring.ipynb`) to prioritize high-MRR outreach.

## Repository Structure

```text
powerbi-ai-churn-analytics/
├── 01_churn_star_schema_scoring.ipynb     # Google Colab notebook generating Star Schema & churn scores
├── churn_ai_diagnostic_dashboard.pbix     # 3-page Power BI report with DAX & AI visuals
├── screenshots/                           # Dashboard page previews
└── README.md                              # Project documentation & DAX definitions
