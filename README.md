FreshMart Retail Basket Analysis
Project description
FreshMart Retail Basket Analysis is a data analytics project investigating declining average basket value across a 42-store grocery retail network. It uses a representative 2025 transaction extract, store information and stockout records to understand how transaction activity, basket size and store-level patterns changed during the year.

Business question: Why is average spend per observed transaction declining, and what evidence-based actions could FreshMart take to improve basket performance?

The analysis supports retail management decisions through KPI definitions, exploratory analysis, segmentation, hypothesis testing and practical recommendations.
Business context
The project brief describes increasing footfall/transaction activity while sales remain broadly flat. This raises the possibility that customers are spending less per shopping occasion. The analysis therefore focuses on spend and item quantity per transaction, rather than treating transaction count alone as an indicator of business performance.
Project objectives
1. Assess monthly transaction and basket performance across 2025.
2. Compare H1 (January–June) with H2 (July–December).
3. Examine basket-size distribution and changes in shopping behaviour.
4. Compare performance by province, store format and loyalty status.
5. Investigate possible relationships between basket performance, nearby competition and stockouts.
6. Test relevant hypotheses and distinguish evidence from assumptions.
7. Recommend measurable actions and KPIs for management.
Data sources
Dataset	Main information
Transactions	Transaction date, store, basket value, number of items, customer and loyalty information
Stores	Store characteristics such as province, format, floor area and competitor information
Stockouts	Stockout date, store, product category and stockout duration
The tables are linked using store_id. The analysis uses cleaned versions of the source tables, including transactions_clean, stores_clean and stockouts_clean.
Tools and technologies
- Python — analysis and data processing
- Pandas — data cleaning, transformation, grouping and aggregation
- Databricks — notebook-based development environment
- Matplotlib — data visualisation
- SciPy — statistical testing, where applicable
Analytical approach
1. Data understanding: inspect source tables, column names, data types and record counts.
2. Data quality: assess missing values, duplicates, invalid values and consistency.
3. Preparation: create analysis fields such as month, half-year and basket-size band.
4. Integration: join transaction and store information using store_id; connect stockout information for availability analysis.
5. Exploratory analysis: calculate transaction counts, average and median basket value, item quantities and observed transaction value.
6. Segmentation: compare time periods, provinces, store formats and loyalty groups.
7. Hypothesis testing: investigate possible explanations, including shopping behaviour, customer mix, competition and stockouts.
8. Recommendations: propose operational actions with measurable success indicators.
Selected findings established so far
The following results were calculated from the representative transaction analysis:
- 64,330 transactions were included in the 2025 transaction extract.
- Average basket value declined from R299.82 in January to R248.56 in December, approximately 17.1%.
- Average items per transaction declined from 14.75 in January to 12.06 in December, approximately 18.2%.
- H2 recorded 33,221 transactions, compared with 31,109 in H1 — an increase of approximately 6.8%.
- Average basket value decreased from R290.01 in H1 to R261.10 in H2 — approximately 10.0%.
- The share of transactions containing 1–5 items increased from 31.4% in H1 to 38.3% in H2, a rise of 6.9 percentage points.
- All three provinces and all three store formats showed lower average basket values in H2 than H1.
- 41 of 42 stores recorded a lower H2 average basket value than H1.
Together, these results indicate that the decline is broad-based and that fewer items per observed transaction is an important pattern to investigate.
Important interpretation and limitations
- basket_value_zar represents the value of transactions in the supplied extract. Its sum should be described as observed transaction value, not FreshMart's full company revenue or audited turnover.
- The dataset is a representative transaction extract; conclusions should be framed within the coverage and limitations of the supplied data.
- A relationship between two variables does not, by itself, prove causation.
- Province and store-format comparisons are descriptive. They do not establish that a particular province or format caused the decline.
- Competition, stockout, loyalty and statistical-test conclusions should only be reported once their corresponding analysis outputs have been checked and validated.
- Any proposed pilot targets are management proposals, not historical results.
Key performance indicators
KPI	Definition
Transaction count	Number of observed transactions
Average basket value	Mean basket_value_zar per transaction
Median basket value	Median basket_value_zar per transaction
Average items per transaction	Mean num_items per transaction
Basket-size share	Percentage of transactions in each basket-size band
Weighted value per item	Total observed basket value divided by total items
Observed transaction value	Sum of basket_value_zar in the supplied extract
Stockout hours	Recorded stockout duration, analysed by store/category where data supports it
Project deliverables
- A reproducible Databricks notebook containing data preparation and analysis.
- KPI calculations and definitions.
- Tables and visualisations showing key performance patterns.
- Hypothesis assessment, including limitations and unsupported explanations.
- A 10–15 slide executive presentation with findings and recommendations.
- Proposed implementation actions and monitoring KPIs.
Suggested repository structure
freshmart-retail-basket-analysis/
├── README.md
├── notebooks/
│   └── freshmart_retail_basket_analysis
├── data/
│   └── source_data/              # Add source files only where permitted
├── outputs/
│   ├── charts/
│   └── tables/
├── presentation/
│   └── FreshMart_Executive_Analysis_Presentation.pptx
└── requirements.txt
How to reproduce the analysis
1. Open the project notebook in Databricks.
2. Load the three source tables into the workspace.
3. Run the data profiling and cleaning steps.
4. Create the derived date and basket-size fields.
5. Join the relevant datasets using store_id.
6. Run the monthly, H1/H2 and segment analyses.
7. Run competition, stockout, loyalty and statistical analyses where the required fields and assumptions are available.
8. Review the outputs and update the executive presentation with verified results.
