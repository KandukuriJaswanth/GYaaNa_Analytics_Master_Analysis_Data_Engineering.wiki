# Architecture

GYaaNa Analytics follows a browser-centric architecture.

## High-Level Architecture

```text
                 USER
                   │
                   ▼
            WEB APPLICATION
                   │
          ┌────────┴────────┐
          │                 │
          ▼                 ▼
     DATA INPUT          UI LAYER
          │
          ▼
     DATA ENGINE
          │
 ┌────────┼────────┬─────────┬─────────┐
 ▼        ▼        ▼         ▼         ▼
Cleaning Statistics Charts   SQL       ML
 │        │        │         │         │
 └────────┴────────┴─────────┴─────────┘
                    │
                    ▼
             BUSINESS ANALYTICS
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
   Financial     Marketing    Dashboard
       │            │            │
       └────────────┼────────────┘
                    ▼
               AI SERVICES
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
      AI Summary          AI Chatbot
```

## Client-Side Processing

The application performs many analytical operations directly in the browser.

This provides:

* Fast interaction
* No mandatory analytics backend
* Interactive analysis
* Local data processing for core functionality

## Bundled Libraries

The project bundles important JavaScript libraries rather than depending exclusively on external CDNs.

The source includes:

* PapaParse
* Chart.js
* SheetJS

This was specifically implemented to improve resilience when external CDN access is blocked or unavailable.

## State Management

The application maintains a central client-side state containing items such as:

* Datasets
* Rows
* Columns
* Data types
* Charts
* Chat history
* Sorting
* Filtering
* Computed columns
* Saved SQL queries
* SQL query history
* ETL steps
* KPI cards
* Pivot state

## AI Layer

AI functionality is separated from the core analytics engine.

The application can use:

* Dataset metadata
* Statistics
* Data samples

for AI-assisted summaries and chatbot interactions.
