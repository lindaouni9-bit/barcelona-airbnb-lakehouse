# Barcelona after Tourist Flats

A Data Lakehouse and Business Intelligence project built on Databricks and Power BI to measure what is exposed on Airbnb when Barcelona's 10,101 tourist flat (HUT) licences end in November 2028.

## Key Findings
* **Exposed Revenue:** Tourist flats generate an estimated **€184.0M/year** (**58.7%** of total Airbnb estimated revenue across 15,236 listings).
* **Geographic Concentration:** **Eixample** accounts for half of all exposed revenue (€94.4M, 2,480 flats). *la Dreta de l'Eixample* has **18.5 tourist flats per 1,000 residents**.
* **Host Concentration:** **61 professional hosts** (20+ listings) run **38%** of the exposed tourist flats (~€57.7M/year).
* **Price Prediction:** A Gradient Boosting regression model cuts nightly price prediction error by **40%** (€60.8 MAE vs. €100.8 baseline median).

## Architecture & Tech Stack
* **Data Lakehouse:** Databricks Free Edition, Unity Catalog, Delta Lake (Medallion architecture: Landing → Bronze → Silver → Gold)
* **Data Sources (9 total):** Inside Airbnb (listings, calendar, reviews), Neon PostgreSQL (hosts), Barcelona Dades (income & population), Open-Meteo (weather JSON), GeoJSON neighbourhood shapes, listing photos (JPEG), and Barcelona City Council tourism policy (PDF)
* **Data Warehouse:** Gold-layer constellation/star schema (3 fact tables, 5 dimensions)
* **ML & NLP:** PySpark, scikit-learn, MLflow, VADER sentiment analysis, Pillow, pypdf
* **BI & Reporting:** Power BI (`Barcelona.pbix` / 3-page report with scenario simulator), Databricks AI/BI Dashboard, and Genie

## Files in This Repository
* `Barcelona.pbix` – Interactive 3-page Power BI report (Exposure, Neighbourhoods & Scenario, Demand & Prices)
* `Barcelona_PowerBI.pdf` – Static PDF export of the Power BI dashboard
* `Barcelona_presentation.pptx` – Project presentation slides
* `Barcelona_report.pdf` – Full technical project report

## Team
Built by **Linda Ouni**, Azza Jouini, Hanna Hmouda, and Firas Ben Salem (3LBC-BI, Esprit School of Business, December 2026). Supervised by Dr. Dalila Amara.
