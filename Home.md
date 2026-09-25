Project Objectives

The main objectives of GYaaNa Analytics are:

Simplify data analysis for students, analysts, researchers, and business users.
Reduce dependency on multiple disconnected analytics tools.
Provide an interactive environment for CSV-based analysis.
Make data cleaning accessible through one-click operations.
Provide statistical analysis without requiring a separate statistics application.
Provide visualization and dashboard capabilities.
Integrate machine-learning workflows into the browser.
Provide predictive and what-if analysis.
Provide SQL-based data analysis.
Provide financial and marketing analytics.
Provide data-quality and ETL capabilities.
Generate automatic analytical insights.
Provide AI-assisted natural-language interaction with datasets.
Allow users to export processed data and analytical outputs.
Keep the primary analytics workflow client-side.
⭐ Core Features
1. Dataset Upload

Users can upload CSV files directly into the application.

The platform can work with:

Single CSV datasets
Multiple CSV datasets
Merged datasets
Sample datasets

A built-in sample retail dataset is also available for exploring the platform without uploading external data.

2. Data Type Detection

The platform automatically analyzes columns and identifies them primarily as:

Numeric
Categorical

This classification is used throughout the application to determine which analytical operations and visualizations are appropriate.

3. Data Explorer

The Data Explorer provides an interactive view of the active dataset.

Users can:

Inspect rows
Inspect columns
Sort data
Filter data
Apply conditional formatting
Export data
Perform cleaning operations
4. Data Cleaning

GYaaNa Analytics provides browser-based data-cleaning operations.

Supported operations
Remove duplicate rows
Fill missing values
Drop rows containing missing values
Detect/remove IQR outliers
Sort columns
Filter rows
Apply numeric heatmap/conditional formatting

The platform is therefore useful as an initial data-preparation layer before analysis.

5. Descriptive Statistics

The platform automatically calculates statistical summaries for dataset columns.

Depending on the data type, users can inspect statistical characteristics such as:

Count
Mean
Median
Standard deviation
Variance
Minimum
Maximum
Distribution-related statistics
Skewness
Kurtosis
Mode
6. Correlation Analysis

GYaaNa Analytics calculates Pearson correlation relationships between numeric variables.

This can help users identify:

Positive relationships
Negative relationships
Weak relationships
Strong relationships
Potentially related business metrics

A correlation matrix is provided for numeric columns.

7. Visualization Gallery

The platform includes a visualization environment with multiple chart types.

Supported visualization concepts include:

Histogram
Box Plot
Bar Chart
Donut Chart
Scatter Plot
Bubble Chart
Radar Chart
Time-Series Chart
Pareto Chart
Category contribution analysis

These charts can be configured using columns from the uploaded dataset.

8. Pivot Table Builder

The Pivot Table Builder provides an Excel/Power BI-style analytical workflow.

Users can configure:

Rows
Columns
Values
Aggregation

Supported aggregation operations include:

Sum
Average
Count
Minimum
Maximum
Median
Standard deviation
Distinct count

Users can also generate charts from pivot results and export pivot data.

9. Formula / Computed Column Engine

The platform supports Excel-style calculated columns.

Users can create new columns using formulas referencing existing columns.

Example:

ROUND([revenue]/[units_sold],2)

Conditional expressions are also supported.

Example:

IF([revenue]>1000,"High","Low")

Supported functions include concepts such as:

ROUND()
ABS()
SQRT()
LOG()
MIN()
MAX()
IF()

The platform also supports one-off aggregate expressions such as:

SUM([revenue])/COUNT([order_id])
10. Statistics Lab

The Statistics Lab provides hypothesis-testing functionality directly in the browser.

Supported statistical procedures include:

Two-Sample T-Test

Tests whether the means of two groups differ.

Chi-Square Test

Tests the relationship between two categorical variables.

One-Way ANOVA

Tests whether means differ across multiple groups.

Confidence Interval

Calculates confidence intervals for a numeric mean.

Supported confidence levels include:

90%
95%
99%
Correlation Significance Test

Tests whether a Pearson correlation is statistically different from zero.

11. Machine Learning Lab

The ML Lab provides several client-side machine-learning capabilities.

Linear Regression

Predicts a numeric variable from another numeric variable.

K-Means Clustering

Performs unsupervised clustering.

The platform also provides functionality to help identify an appropriate number of clusters.

PCA

Principal Component Analysis reduces multiple numeric dimensions into a two-component projection.

Outlier Detection

The platform uses the IQR methodology to identify unusual values.

12. Predictive Modeling

The Predictive Modeling module allows users to train models directly in the browser.

The workflow is:

Select Target
       ↓
Select Features
       ↓
Train Model
       ↓
Inspect Model
       ↓
Enter What-If Values
       ↓
Generate Prediction

Supported modeling approaches include:

Multiple regression
K-Nearest Neighbors

The platform also provides:

Feature importance
What-if prediction
Time-series forecasting

The forecasting module can use a detected date column or row order for linear trend projection.

13. Advanced AI Lab

The Advanced AI Lab extends the machine-learning workflow.

It includes functionality for:

Decision Trees
Random Forest
Gradient Boosting
Naive Bayes
Association Rules
Multivariate anomaly detection
Model comparison
Cross-validation
Confusion-matrix-related analysis
Automatically generated analytical/model narratives

Multivariate anomaly detection uses Mahalanobis-distance-based analysis across numeric variables.

14. SQL Warehouse

GYaaNa Analytics includes an in-browser SQL analysis environment.

Users can analyze their active dataset using SQL without needing an external database server for the browser workflow.

The SQL environment also supports workflow features such as:

SQL query execution
Saved queries
Query history
Auto-refresh
Data-quality checks
ETL-style operations
15. SQL Query History

Executed SQL queries can be tracked during the current session.

The query history records information such as:

SQL statement
Execution time
Timestamp

This makes repeated analytical work easier to review.

16. Saved SQL Queries

Users can save frequently used SQL statements.

Saved queries can subsequently be:

Run
Reviewed
Deleted

This provides a lightweight SQL workspace directly inside the application.

17. SQL Auto-Refresh

The SQL automation environment includes configurable automatic query refresh.

Users can specify a refresh interval and start/stop the refresh process.

This can be useful for:

Monitoring
Repeated analysis
Lightweight dashboards
Periodic query execution
18. Data Quality

GYaaNa Analytics includes automated data-quality checks.

The system can inspect:

Duplicate Rows

Identifies duplicated records.

Missing Values

Checks columns for null/missing values.

Candidate Uniqueness

Identifies columns where all values are unique and which may potentially behave as candidate keys.

Negative Values

Checks numeric columns for negative values.

Outliers

Uses IQR-based analysis to identify potential outliers.

Type Consistency

Identifies columns containing mixed numeric and textual values.

The result is presented as a data-quality report with statuses such as:

PASS
WARN
INFO
FAIL
19. ETL / Data Engineering

The platform contains an ETL-oriented workflow for preparing data.

Conceptually:

Raw Data
   ↓
Transform
   ↓
Validate
   ↓
Analyze
   ↓
Export

ETL steps can be maintained within the application workflow.

20. Python Web Scraping & Automation Lab

GYaaNa Analytics includes a Python-oriented Web Scraping and Automation Lab.

The module provides an environment for:

Python code generation/editing
Scraping-oriented workflows
Automation concepts
Data extraction
Engineering workflows

The interface also includes a Python Editor and Data Engineering Studio.

21. Engineering Studio

The Engineering Studio provides a development-oriented environment inside the analytics application.

It brings together:

Python editing
Data engineering workflows
Analytical operations
Generated artifacts
Python execution-oriented interfaces

This extends the application beyond visualization into a broader data-engineering workspace.

22. Financial Analysis

The Financial Analysis module provides several financial calculators and analytical tools.

NPV

Calculates Net Present Value from cash-flow sequences and a discount rate.

IRR

Calculates Internal Rate of Return.

Loan Amortization

Generates a loan payment/amortization schedule.

CAGR

Calculates Compound Annual Growth Rate.

Moving Average

Calculates moving averages over selected periods.

Volatility

Provides moving-window-based volatility analysis.

Financial Ratios

Supports common financial ratio calculations using revenue, cost, current assets, and current liabilities.

Break-Even Analysis

Calculates the sales volume required to cover fixed and variable costs.

23. Marketing Analytics

The Marketing Analytics module provides customer and campaign-oriented analysis.

RFM Segmentation

Uses:

Recency
Frequency
Monetary value

to segment customers.

Cohort Retention

Groups customers according to first-purchase periods and tracks subsequent activity.

Funnel Analysis

Analyzes stages and drop-offs in a categorical funnel.

CAC / LTV

Provides an estimator for:

Customer Acquisition Cost
Customer Lifetime Value
A/B Test

Provides a two-proportion z-test for conversion-rate comparison.

Churn Risk

Flags customers whose inactivity exceeds a configurable threshold relative to their purchasing behavior.

24. Dashboard Builder

The Dashboard Builder provides a Power BI-style analytical dashboard experience.

Users can create KPI cards based on selected metrics.

Supported aggregations include:

Sum
Average
Count
Minimum
Maximum
Distinct count

Users can also:

Define KPI labels
Add multiple KPI cards
Remove KPI cards
Clear the dashboard configuration

The dashboard also provides automatically generated chart views from the active dataset.

25. Auto Insights

The Auto Insights module generates programmatic analytical summaries of the active dataset.

It can analyze:

Dataset structure
Columns
Statistics
Trends
Data characteristics

The application also supports an optional AI-generated narrative.

26. AI-Written Summary

The platform can send dataset metadata and statistical information to a configured AI provider to generate a natural-language analytical summary.

Importantly, the implemented AI-summary workflow is designed around:

Column information
Statistics
Analytical metadata

rather than simply exposing the entire raw dataset.

27. AI Chatbot — Ask Your Data

GYaaNa Analytics includes an AI chatbot interface.

Users can ask natural-language questions about their dataset.

Example questions include:

Which column is most correlated with revenue?
Summarize the trends in this dataset.
Which variables appear most important?

The chatbot can use the dataset's:

Column list
Statistical summary
Data sample

to help answer analytical questions.

The application includes an AI-provider configuration interface.

28. Export Capabilities

The platform supports exporting analytical data.

Users can export:

CSV
Excel workbook
Pivot results

This makes the browser-based analysis workflow easier to continue in external tools when required.

29. Offline-Oriented Architecture

One of the notable design decisions is that important third-party libraries are bundled directly into the application.

The source explicitly states that PapaParse, Chart.js and SheetJS are bundled so the application can continue working when a CDN is blocked or unavailable.

The project also includes a ResizeObserver compatibility fallback for older embedded browser environments.

🏗️ Architecture

A simplified architecture of GYaaNa Analytics is:

                    ┌───────────────────────┐
                    │      User / Analyst   │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Web Application UI  │
                    │ HTML + CSS + JavaScript│
                    └───────────┬───────────┘
                                │
             ┌──────────────────┼──────────────────┐
             │                  │                  │
             ▼                  ▼                  ▼
       Data Ingestion      Data Cleaning      Data Explorer
             │                  │                  │
             └──────────────────┼──────────────────┘
                                ▼
                     ┌─────────────────────┐
                     │ Analytical Engine   │
                     └─────────┬───────────┘
                               │
       ┌──────────────┬────────┼────────┬──────────────┐
       ▼              ▼        ▼        ▼              ▼
 Statistics       Charts      SQL       ML          Business
       │              │        │        │           Analytics
       │              │        │        │              │
       └──────────────┴────────┼────────┴──────────────┘
                               ▼
                     ┌─────────────────────┐
                     │ Dashboard / Insights│
                     └─────────┬───────────┘
                               │
                     ┌─────────┴─────────┐
                     ▼                   ▼
                Export Data          AI Layer
                                         │
                                  ┌──────┴──────┐
                                  ▼             ▼
                              AI Summary     AI Chatbot
🧰 Technology Stack
Frontend
HTML5
CSS3
JavaScript
Responsive web interface
Data Processing
JavaScript-based client-side processing
PapaParse
SheetJS
Visualization
Chart.js

The uploaded source specifically identifies PapaParse v5.7.0 and Chart.js v4.5.1 in the bundled application.

Analytics
Descriptive statistics
Correlation analysis
Hypothesis testing
Regression
Clustering
PCA
Anomaly detection
Predictive modeling
SQL
In-browser SQL Warehouse
Query history
Saved queries
Auto-refresh
Data-quality checks
ETL workflows
AI
AI-generated summaries
Dataset chatbot
Configurable AI provider
🔄 End-to-End Workflow
1. Upload CSV
       ↓
2. Parse Dataset
       ↓
3. Detect Data Types
       ↓
4. Explore Dataset
       ↓
5. Clean Data
       ↓
6. Calculate Statistics
       ↓
7. Analyze Correlations
       ↓
8. Create Visualizations
       ↓
9. Build Pivot Tables
       ↓
10. Create Formulas
       ↓
11. Run SQL Analysis
       ↓
12. Perform Statistical Tests
       ↓
13. Train ML Models
       ↓
14. Run Predictions
       ↓
15. Perform Advanced AI/ML Analysis
       ↓
16. Perform Financial/Marketing Analysis
       ↓
17. Build Dashboard
       ↓
18. Generate Insights
       ↓
19. Ask AI Questions
       ↓
20. Export Results
👨‍💻 Example Use Cases
Students
Learn data analytics
Practice statistics
Explore machine learning
Build dashboards
Practice SQL
Experiment with real datasets
Data Analysts
Quickly inspect CSV data
Clean datasets
Generate charts
Run statistical analysis
Build KPIs
Perform exploratory analysis
Business Users
Analyze sales
Study customers
Track financial metrics
Build executive dashboards
Explore marketing performance
Researchers
Perform exploratory analysis
Test statistical relationships
Examine distributions
Identify correlations
Run clustering and PCA
Data Scientists
Explore datasets
Prepare features
Train models
Compare algorithms
Detect anomalies
Perform predictions
🔐 Privacy-Oriented Design

The primary analytics workflow is designed to perform computation in the browser.

This means users can perform many operations without first uploading the dataset to a remote analytics server.

The AI functionality is separate and uses the configured AI provider when users explicitly use AI-assisted features.

Users should review the configured AI provider and data-handling policies before sending sensitive information through AI features.

📁 Suggested Repository Structure
GYaaNa-Analytics/
│
├── index.html
├── README.md
├── LICENSE
│
├── assets/
│   ├── images/
│   └── icons/
│
├── docs/
│   ├── architecture.md
│   ├── features.md
│   ├── analytics.md
│   ├── machine-learning.md
│   ├── sql.md
│   ├── ai.md
│   └── security.md
│
└── examples/
    ├── sample-sales.csv
    ├── sample-customers.csv
    └── sample-marketing.csv
🚀 Getting Started
Option 1 — Open Locally

Download or clone the repository.

git clone YOUR_REPOSITORY_URL

Open the main HTML file in a modern browser.

Option 2 — GitHub Pages

The project can be deployed as a static web application through GitHub Pages.

Typical deployment:

GitHub Repository
       ↓
Push index.html
       ↓
Enable GitHub Pages
       ↓
Open Published Application
📊 Example Workflow

Suppose a user has a sales CSV:

Order_ID
Date
Customer
Category
Product
Quantity
Revenue
Cost
Profit

The user can:

Upload CSV
   ↓
Check missing values
   ↓
Remove duplicates
   ↓
Calculate statistics
   ↓
Analyze Revenue vs Profit
   ↓
Create charts
   ↓
Build pivot table
   ↓
Run SQL
   ↓
Create KPIs
   ↓
Train prediction model
   ↓
Analyze trends
   ↓
Generate insights
   ↓
Export results
🌟 Why the Project is Different

GYaaNa Analytics combines several traditionally separate workflows into one browser-based environment:

CSV Analyzer
     +
Data Cleaning
     +
Statistics
     +
Visualization
     +
Pivot Tables
     +
Formula Engine
     +
SQL
     +
Machine Learning
     +
Predictive Analytics
     +
Advanced ML
     +
Financial Analytics
     +
Marketing Analytics
     +
Dashboard Builder
     +
Data Quality
     +
ETL
     +
AI Insights
     +
AI Chatbot

This makes the project suitable as a portfolio-level Data Analytics + Data Science + Business Intelligence + AI project.

📌 Project Status

Current project capabilities include:

CSV ingestion
Data exploration
Data cleaning
Statistics
Correlation
Visualization
Pivot tables
Formula calculations
Hypothesis testing
Machine learning
Predictive modeling
Advanced ML
SQL analysis
Data-quality analysis
ETL-oriented workflows
Python-oriented engineering tools
Financial analytics
Marketing analytics
Dashboard creation
Auto insights
AI-assisted summaries
AI chatbot
CSV/Excel export
📄 License

Add the license selected for your repository here.

Example:

MIT License
👤 Project

GYaaNa Analytics

Full-Stack Data Intelligence Platform

Built as a unified browser-based environment for modern data analytics, data science, business intelligence, machine learning, automation, and AI-assisted analysis.