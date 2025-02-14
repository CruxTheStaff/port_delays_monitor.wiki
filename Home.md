1st update 02142025

# Project Overview
This project aims to scrape, process, and analyze port activity data to calculate delays, waiting times, and identify patterns using machine learning models.

## Current Situation
The scraper is running as intended, with significant improvements in speed after implementing asynchronous scraping:

| Scraping Method | Time for 222 Ports |
|-----------------|--------------------|
| Synchronous     | 1 hour 45 minutes  |
| Asynchronous    | 15 minutes         |

The data itself is clean, but ensuring data quality,  remains a challenge.

### Challenges
- **Data Loss:** Initial processing scripts often resulted in wiping the database.
- **Lessons Learned:**
  - Always keep raw data immutable.
  - Test processing scripts on a small subset before full deployment.

## Next Steps
### 1. Branch a New Database Manager
- Create two classes:
  - `DatabaseRawManager` (read-only, handles raw data)
  - `DatabaseProcessedManager` (handles structured, processed data)
I want the flow of the data to be like this after the db split:

```mermaid

flowchart TD
    A[Port Calls] --> B{DB Manager Raw}
    C[In Port] --> B
    D[Expected] --> B
    B -->|Check for Inconsistencies| E{Is Data Consistent?}
    E -->|Yes| F[Save Raw Data]
    E -->|No| G[Log Inconsistency and Skip]
    F --> H[Raw Data Stored Read-Only]
    H --> I{DB Manager Processed}
    I -->|Transform Raw Data| J{Is Data Accurate and Consistent?}
    J -->|Yes| K[Create Processed Collections]
    J -->|No| L[Log Error and Skip]
    K --> M[Processed Collections]
    M --> N[Analyze Data]
    N --> O[End]

    subgraph "Processed Collections"
        K1[ports]
        K2[vessels]
        K3[events]
    end

```

### 2. Create Relational Collections
- Tailor collections for:
  - Calculating delays and waiting times
  - Training ML models to identify patterns and insights

## Future Goals
- Integrate machine learning models for predictive analytics.
- Develop a dashboard for real-time port activity visualization.