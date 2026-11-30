# 🚂 Railway Data Engineering Pipeline & Analytics System

An end-to-end Data Engineering project that processes railway route diversion data through an automated ETL pipeline, validates data quality, transforms raw records into normalized datasets, and loads them into a MySQL data warehouse.

The system also includes rule-based diversion reason detection, passenger journey impact analysis, SQL analytics, automated pipeline scheduling, Docker containerization, and a Flask-based monitoring dashboard.

## 🏗️ Architecture & Pipeline Workflow

```text
              Raw Railway CSV Data
                       |
                       v
                 EXTRACTION
                       |
                       v
                 VALIDATION
                       |
              +--------+--------+
              |                 |
              v                 v
         Valid Records     Rejected Records
              |                 |
              v                 v
          TRANSFORMATION   Rejection Audit
              |
              v
       Reason Detection
              |
              v
        DATA LOADING
              |
              v
          MySQL Data
           Warehouse
              |
        +-----+------+
        |            |
        v            v
   SQL Analytics  Flask Dashboard
        |
        v
   Pipeline Monitoring
```

## ✨ Key Features

- **ETL Pipeline:** Extracts railway data from CSV files and processes it through structured ETL stages.
- **Data Validation:** Detects invalid train numbers, missing fields, and duplicate records.
- **Rejected Records Tracking:** Maintains rejected records with rejection reasons.
- **Data Transformation:** Standardizes station names and normalizes route information.
- **Diversion Reason Detection:** Uses a rule-based Python engine to identify possible reasons for diversions.
- **MySQL Data Warehouse:** Stores train information, route stations, diversion events, and pipeline execution history.
- **SQL Analytics:** Provides insights into diversion reasons, skipped stations, and journey impact.
- **Journey Impact Analysis:** Checks whether selected passenger boarding and destination stations are affected.
- **Automated Scheduling:** Uses APScheduler to execute the ETL pipeline periodically.
- **Pipeline Audit:** Tracks execution status, records processed, rejected records, and execution timestamps.
- **Docker Support:** Runs the Flask application and MySQL database using Docker Compose.
- **Automated Testing:** Uses pytest to test data validation, transformation, and diversion reason detection.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas |
| Database | MySQL |
| Backend | Flask |
| ETL | Python, Pandas |
| Analytics | SQL Views |
| Automation | APScheduler |
| Testing | Pytest |
| Containerization | Docker, Docker Compose |
| Frontend | HTML, CSS, JavaScript |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
RailwayDiversion Checker/
│
├── app.py
├── reason_detector.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
│
├── data/
│   ├── raw/
│   └── processed/
│
├── pipeline/
│   ├── extract.py
│   ├── validate.py
│   ├── transform.py
│   ├── load.py
│   └── run_pipeline.py
│
├── scheduler/
│   ├── __init__.py
│   └── scheduler.py
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_transformations.sql
│   └── 03_analytics.sql
│
├── tests/
│   └── test_reason_detector.py
│
├── templates/
│   ├── index.html
│   ├── result.html
│   └── dashboard.html
│
└── static/
    └── style.css
```

## 🗄️ Database Design

The project uses a MySQL database named `railway_dw`.

Main tables:

- `trains` – Stores train master information.
- `route_stations` – Stores normalized original and diverted route stations.
- `diversion_events` – Stores diversion details and detected reasons.
- `raw_trains` – Stores ingested source records.
- `rejected_records` – Maintains records rejected during validation.
- `pipeline_runs` – Stores ETL execution audit information.

### SQL Analytics Views

- `vw_railway_overview`
- `vw_reason_breakdown`
- `vw_top_skipped_stations`
- `vw_journey_impact`
- `vw_added_stations`
- `vw_skipped_stations`

## 🔍 Diversion Reason Detection

A Python rule-based detection engine analyzes railway diversion notices and identifies possible categories:

- Track Maintenance
- Accident
- Flood / Heavy Rain
- Track Blockage
- Traffic Congestion
- Security Reason
- Operational Reason

The system stores matched keywords, a rule-based match score, and the original notice for traceability.

**Note:** The reason detector is rule-based, not a trained machine learning model. The match score is not a calibrated probability.

## 📊 Dashboard & Analytics

The Flask dashboard provides:

- Railway train overview
- Pipeline execution status
- Records loaded and rejected
- Train diversion checker
- Original versus diverted route comparison
- Skipped and added station analysis
- Passenger journey impact
- Diversion reason insights
- Pipeline execution history

## 🐳 Docker Deployment

The application and MySQL database can be run using Docker Compose.

### Build containers

```bash
docker compose build
```

### Start services

```bash
docker compose up -d
```

### Check running containers

```bash
docker compose ps
```

### View application logs

```bash
docker compose logs web
```

### Stop services

```bash
docker compose down
```

Application URL:

```text
http://localhost:5000
```

## 🧪 Automated Testing

The project uses pytest to verify important components.

Run tests:

```bash
pytest
```

Current test coverage includes:

- Accident detection
- Heavy rain detection
- Track maintenance detection
- Unknown diversion reason handling
- Invalid record rejection
- Rejection reason generation
- ETL transformation
- Data integrity checks

**Latest test result: 8 passed.**

## ⚙️ Local Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project

```bash
cd "RailwayDiversion Checker"
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```powershell
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file with your local MySQL configuration:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=railway_dw
```

### 7. Start the application

```bash
python app.py
```

For Docker deployment, use the Docker Compose instructions above.

## 📸 Screenshots

Add screenshots of your actual application here:

## 📸 Project Screenshots

## 📸 Project Screenshots

| Main Dashboard |
|:---:|
| ![Dashboard](screenshots/1Dashboard.png) | 

|  Train Diversion Result  |  Train Diversion Result |
|:---:|:---:|
| ![Diversion](screenshots/2diversion_result1.png) | ![Diversion2](screenshots/3diversion_result2.png) |

|Analytics |Analytics2 |
|:---:|:---:|
| ![Analytics](screenshots/4analytics.png) | ![Analytics](screenshots/5analytics2.png) |
| Pipeline |
|:---:|
| ![Pipeline Monitor](screenshots/6pipeline_monitor.png) | 

## 🚀 Future Improvements

- Integration with a reliable live railway data source.
- Expanded automated testing for ETL components.
- Cloud deployment.
- Advanced pipeline monitoring and alerting.
- Improved data quality reporting.

## 🎯 Project Objective

The objective of this project is to demonstrate practical Data Engineering concepts, including ETL development, data quality management, relational database design, SQL analytics, workflow automation, containerization, and backend application development.

---

**Disclaimer:** This project uses sample railway data for demonstration and educational purposes. Diversion details and detected reasons should not be treated as verified live railway information.