Below is a **clear development roadmap in Markdown** for the project you shared. It’s written like something you could put in a **GitHub README or project documentation**.

---

# DataLens Roadmap

## Overview

DataLens is a lightweight **client-side CSV visualisation tool**.
Users drop a CSV file and instantly explore their dataset using charts, statistics, and an interactive table.

The project focuses on:

* zero backend
* instant analysis
* simple UI
* interactive data exploration

---

# Phase 1 — Core Foundation (Current Version)

Goal: Build a fully working CSV visualiser.

## File Upload

Features implemented:

* Drag & drop CSV upload
* File picker fallback
* File metadata display
* Automatic CSV parsing

Technologies used:

* PapaParse for CSV parsing
* Vanilla JavaScript file API

Tasks:

* Validate CSV format
* Handle malformed rows
* Limit extremely large files

---

## Data Processing

Automatically analyse the dataset.

Features:

* Detect column types

  * numeric
  * categorical
  * date
  * empty

Implementation idea:

```
detectType(values)
```

Rules used:

* 85% numeric → numeric
* 70% date → date
* otherwise → categorical

Future improvements:

* boolean detection
* percentage detection
* currency detection

---

## Chart Engine

Charts are rendered with Chart.js.

Supported charts:

* Bar chart
* Line chart
* Scatter plot
* Doughnut chart
* Histogram

User controls:

* select X column
* select Y column
* aggregation (sum / count)
* change chart type

Rendering flow:

```
CSV → parse → detect columns → user selects columns → generate dataset → render chart
```

Future improvements:

* box plots
* violin plots
* heatmaps
* correlation matrices

---

## Smart Chart Suggestions

Automatically recommend useful visualisations.

Examples:

```
Category × Numeric → Bar chart
Category only → Donut chart
Date × Numeric → Line chart
Numeric × Numeric → Scatter plot
Single Numeric → Histogram
```

Purpose:

Help non-technical users discover patterns quickly.

Future improvements:

* ML-based chart suggestions
* anomaly detection
* trend detection

---

## Insights Dashboard

Each column generates quick statistics.

Numeric columns:

* min
* max
* mean
* median

Categorical columns:

* top values
* distribution bars

Date columns:

* count of values
* missing values

Future ideas:

* standard deviation
* percentiles
* outlier detection
* skewness

---

## Data Table Explorer

Allows full dataset browsing.

Features:

* searchable rows
* preview first 100 rows
* sticky column headers

Future improvements:

* column sorting
* column filtering
* pagination
* export filtered dataset

---

# Phase 2 — User Experience Improvements

Goal: make the tool feel like a professional analytics app.

### Planned Improvements

UI

* chart animations
* draggable chart panels
* light/dark theme
* resize charts

Data Interaction

* column filtering
* multi-column grouping
* time-series grouping (daily / weekly / monthly)

Charts

* zoom
* pan
* highlight data points

Libraries to consider:

* Chart.js plugins
* D3.js for advanced charts

---

# Phase 3 — Advanced Analytics

Goal: move beyond simple charts.

Possible features:

### Correlation Analysis

Show relationships between numeric variables.

Example:

```
Revenue vs Marketing Spend
Temperature vs Energy Usage
```

Display:

* correlation matrix heatmap

---

### Outlier Detection

Automatically highlight unusual values.

Methods:

* IQR
* Z-score

---

### Trend Analysis

For time-series datasets:

* moving averages
* trend lines
* forecasting

Possible libraries:

* TensorFlow.js
* simple-statistics

---

# Phase 4 — Performance Scaling

Goal: support **large datasets (100k+ rows)**.

Current limitation:

All data loads in memory.

Solutions:

* Web Workers for processing
* streaming CSV parsing
* chunk rendering
* virtualised tables

Libraries:

* Apache Arrow
* DuckDB WASM

---

# Phase 5 — Power Features

Optional advanced capabilities.

### Data Cleaning

Allow users to:

* remove columns
* fill missing values
* convert column types
* rename columns

---

### Chart Export

Allow exporting:

* PNG
* SVG
* PDF

---

### Report Builder

Users could build dashboards.

Example workflow:

```
1 upload dataset
2 create charts
3 arrange charts
4 export dashboard
```

---

# Phase 6 — Optional Backend Version

If the tool grows:

Add backend features.

Possible stack:

Frontend

* React
* Next.js

Backend

* Python FastAPI
* Node.js

Database

* DuckDB
* PostgreSQL

Capabilities:

* save datasets
* share dashboards
* collaborative analysis

---
# Phase 7 — AI Data Analyst (ChatGPT for Datasets)
Goal: transform DataLens from a visualisation tool into an intelligent data assistant.
Instead of only displaying charts, the system will analyse datasets and explain insights automatically.
### AI Dataset Understanding
When a dataset is uploaded, DataLens will generate a dataset summary.
Example:
Dataset Summary

Rows: 10,000

### Columns:
- Country (categorical)
- Sales (numeric)
- Date (date)

### Sales statistics:
min: 10
max: 300
mean: 120
median: 110

Top countries:
USA 35%
UK 20%
France 12%
This summary is sent to an AI model for analysis.
### Automatic AI Insights
The AI generates insights such as:
#### Key findings
• Sales increased steadily after March.
• The USA contributes the largest share of revenue.
• The dataset shows some large outliers.
• France has significantly lower sales than other regions.
These insights appear in a new AI Insights panel.
### Natural Language Data Questions
Users can ask questions like:
Which country has the highest sales?
Why did revenue drop in April?
What trends exist in this dataset?
AI responds with explanations using the dataset summary.
Example:
Answer
The USA has the highest total sales, contributing approximately
35% of all revenue in the dataset.
AI Chart Generation
Users can ask:
Show revenue by country
The AI converts this into a chart configuration:
{
  chartType: "bar",
  xColumn: "Country",
  yColumn: "Revenue",
  aggregation: "sum"
}
The frontend then renders the chart automatically.
Flow:
```
User Question
      ↓
AI interprets request
      ↓
chart configuration generated
      ↓
Chart.js renders visualization
```
AI Data Exploration Suggestions
The AI can recommend questions like:

Try exploring:
• Sales trends over time
• Revenue by product category
• Relationship between marketing spend and revenue
This helps users discover insights faster.
### AI Architecture
Basic architecture:
```
CSV Upload
      ↓
Dataset summary generation
      ↓
API request
      ↓
AI model analysis
      ↓
Insights returned to UI
```

- Possible AI providers:
* OpenAI
* Claude
* Gemini
* local models via Ollama
### Possible Future Direction
- DataLens could evolve into:
* a lightweight Tableau alternative
* a data exploration notebook
* a browser-based analytics tool
* an AI-powered data analyst
- Target users:
* analysts
* students
* researchers
* startups

---

# Tech Stack

Frontend

* HTML
* CSS
* Vanilla JavaScript

Libraries

* PapaParse
* Chart.js

Optional future stack

* React
* D3.js
* WebAssembly analytics engines

---

# Project Structure (recommended)

```
datalens
│
├── index.html
├── css
│   └── styles.css
├── js
│   ├── parser.js
│   ├── charts.js
│   ├── insights.js
│   ├── table.js
│   └── app.js
│
├── assets
└── README.md
```

---
 