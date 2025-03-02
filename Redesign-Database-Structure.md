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

# Database Restructuring Update - 16/02/2025
Completed Today

### Database Structure Split
Created separate managers for raw and processed data
- `DatabaseRawManager`: Handles raw data storage (read-only after validation)
- `DatabaseProcessedManager`: Handles processed data with proper types and relations

### Testing Infrastructure
- Implemented comprehensive test suite
- Created test fixtures for both managers
- Added integration tests for data processing
- All tests passing

### Data Standardization
- Implemented proper type conversion


# Data Conversion Table

| Field | Raw Type | Processed Type | Conversion | Comments |
|-------|----------|----------------|------------|----------|
| `arrival` | String | ISODate | `pd.to_datetime(df['arrival'])` | Handle empty values with `NaT` |
| `built` | String | Integer | `pd.to_numeric(df['built'], errors='coerce')` | Convert `NaN` → `NULL` |
| `size_m` | String | Float | `df['size_m'].str.extract('(\d+)').astype(float)` | Extract number from string |
| `event_type` | String | Category | `df['event_type'].map({'Arrival':1, 'Departure':0})` | Add new field, keep original |
| `port` (events) | String | Foreign Key | Replace with `un_locode` from ports table | Use `$lookup` aggregation |
| `timestamp` | String | ISODate | `datetime.strptime(ts, '%Y-%m-%d %H:%M')` | Handle incorrect formats with `try/except` |
| `dwt_t`/`grt_t` | String | Float | `float(value) if value not in ['NaN', ''] else None` | Store as `NULL` for missing values |
| `coordinates` | String | GeoJSON Point | `[float(longitude), float(latitude)]` | Use MongoDB geospatial queries |



- Standardized event types to uppercase
- Added validation for raw data

## Database Schema

### **Ports (Main Ports)**
| Field       | Type   | Required | Description | Notes |
|------------|--------|----------|-------------|-------|
| port_id    | String | Yes      | Unique identifier | Primary Key |
| un_locode  | String | Yes      | UN/LOCODE | Standardized port identifier |
| name       | String | Yes      | Port name | e.g., "PIRAEUS" |
| coordinates| Object | Yes      | Location | Converted from String to GeoJSON |
| coordinates.longitude | Float  | Yes      | Longitude | e.g., 23.6345 |
| coordinates.latitude  | Float  | Yes      | Latitude | e.g., 37.9475 |
| size       | String | Yes      | Port size | Enum: "small", "medium", "large" |

### **Vessels (All Ships)**
| Field        | Type   | Required | Description | Notes |
|-------------|--------|----------|-------------|-------|
| imo         | String | Yes      | IMO number | Primary Key, 7 digits |
| mmsi        | String | No       | MMSI number | 9 digits |
| vessel_name | String | Yes      | Vessel name | Cleaned (without flag) |
| type        | String | Yes      | Vessel type | Standardized categories |
| flag        | String | No       | Country code | Extracted from name [XX] |
| metadata.last_updated | ISODate | Yes | Last update time | Automatic timestamp |

### **Events (All Events)**
| Field       | Type   | Required | Description | Notes |
|------------|--------|----------|-------------|-------|
| event_id   | String | Yes      | Unique identifier | Primary Key |
| imo        | String | Yes      | Vessel reference | Foreign Key to vessels |
| port_id    | String | Yes      | Port reference | Foreign Key to ports |
| event_type | String | Yes      | Event type | Enum: "Arrival", "Departure", "Expected" |
| timestamp  | ISODate | Yes     | Event time | Converted from String |
| eta        | ISODate | No      | Estimated arrival | Only for "Expected" events |
| metadata.recorded_at | ISODate | Yes | Recording time | Automatic timestamp |

### **Weather (Future Data)**
| Field       | Type   | Required | Description | Notes |
|------------|--------|----------|-------------|-------|
| port_id    | String | Yes      | Port reference | Foreign Key to ports |
| timestamp  | ISODate | Yes      | Recording time | - |
| conditions | Object | Yes      | Weather data | Structured weather info |
| conditions.temperature | Float | No | Temperature | In Celsius |
| conditions.wind_speed | Float | No | Wind speed | In knots |
| conditions.wind_direction | String | No | Wind direction | Cardinal points |


### Current State
- New database structure designed and tested
- Code ready in db_structure_split branch
- Main scraping continues to run with old structure

## Next steps:
1. Data Migration
- Create migration script to transfer existing data
- Test migration on small dataset
- Full migration after successful testing


### Collection Structure
- **ports**: Main ports information
- **vessels:** Vessel details
- **events:** All port activities

### Implementation Plan
- Test migration script
- Full database backup
- Execute migration
- Switch to new structure

## ***Notes***
- Raw data will be stored as-is and read only for historical reference
- Processed data will have proper types and relations
- Need to ensure no data loss during migration