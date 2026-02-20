# Movie Data Pipeline

## Overview
This project implements an ETL (Extract, Transform, Load) pipeline using the MovieLens dataset.  
It reads movie and rating data from CSV files, enriches movie details using the OMDb API, and loads the processed data into a SQLite database for analysis.

---

## Repository Structure

```
movie-data-pipeline/
├── README.md
├── etl.py
├── schema.sql
├── queries.sql
```

---

## Database Design
The following tables are created:

- **movies** — stores movie details  
- **genres** — normalized genre information  
- **ratings** — user rating data  

Genres are stored separately to maintain database normalization.

---

## Data Sources

- MovieLens small dataset (`movies.csv`, `ratings.csv`)  
- OMDb API (Director, Plot, BoxOffice)  

**Note:** Dataset CSV files are not included in this repository.  
Please download the MovieLens small dataset and place the following files in the project root directory before running the ETL script:

- `movies.csv`  
- `ratings.csv`  

---

## Setup Instructions

Install dependencies:

```bash
pip install -r requirements.txt
```

Add your OMDb API key inside `etl.py`.

Run the ETL pipeline:

```bash
python etl.py
```

The database will be created and populated automatically.

---

## Assumptions

- Movie titles may not exactly match OMDb entries  
- Only the first 100 movies are enriched due to API limits  
- Missing API data is stored as NULL  
- The ETL process is idempotent (safe to re-run)  

---

## Challenges

- Matching MovieLens titles with OMDb results  
- Handling missing or inconsistent API responses  
- Managing API rate limits  

---

## Possible Improvements

- Use PostgreSQL instead of SQLite  
- Cache OMDb responses to reduce API calls  
- Schedule ETL using Airflow  
- Implement incremental loading instead of full reload  