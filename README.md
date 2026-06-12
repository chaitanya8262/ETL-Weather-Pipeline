# ETL Weather Pipeline 🌦️

An end-to-end **ETL (Extract, Transform, Load)** pipeline that fetches real-time weather data for **London** from a public Weather API, processes and cleans it, and stores the final results in a database.

---

## 📌 Project Overview

This project demonstrates a simple but complete ETL workflow:

1. **Extract** — Fetch live weather data for London using a Weather API (e.g., OpenWeatherMap).
2. **Transform** — Clean and process the raw JSON response (unit conversions, field selection, timestamp formatting, handling missing values).
3. **Load** — Store the transformed data into a database for further analysis or reporting.

---

## 🏗️ Architecture

```
            ┌────────────────┐
            │   Weather API   │
            │ (London Data)   │
            └────────┬────────┘
                     │  Extract
                     ▼
            ┌────────────────┐
            │   Raw JSON Data │
            └────────┬────────┘
                     │  Transform
                     ▼
            ┌────────────────┐
            │  Cleaned Data   │
            └────────┬────────┘
                     │  Load
                     ▼
            ┌────────────────┐
            │    Database     │
            └────────────────┘
```

---

## ⚙️ Tech Stack

- **Python 3.x**
- **Requests** – for API calls
- **Pandas** – for data transformation
- **SQLAlchemy / SQLite / PostgreSQL** – for database storage
- **dotenv** – for managing API keys securely

---

## 📂 Project Structure

```
ETL-WEATHER-PIPELINE/
│
├── extract.py          # Fetches raw weather data from API
├── transform.py        # Cleans and transforms the data
├── load.py              # Loads transformed data into the database
├── pipeline.py          # Main script that runs the full ETL flow
├── config.py            # Configuration (API keys, DB connection)
├── requirements.txt     # Project dependencies
├── .env.example          # Sample environment variables file
└── README.md             # Project documentation
```

---

## 🔑 Setup & Installation

1. **Clone the repository**
```bash
git clone https://github.com/your-username/ETL-WEATHER-PIPELINE.git
cd ETL-WEATHER-PIPELINE
```

2. **Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**

Create a `.env` file in the root directory (use `.env.example` as reference):
```
WEATHER_API_KEY=your_api_key_here
DATABASE_URL=your_database_connection_string
CITY_NAME=London
```

---

## ▶️ Usage

Run the complete ETL pipeline:
```bash
python pipeline.py
```

This will:
- Fetch the latest weather data for London
- Transform/clean the data
- Store it in the configured database

---

## 🗄️ Database Schema

| Column          | Type      | Description                     |
|------------------|-----------|----------------------------------|
| id               | INTEGER   | Primary Key (auto-increment)    |
| city             | TEXT      | City name (London)              |
| temperature      | FLOAT     | Temperature in °C               |
| humidity         | INTEGER   | Humidity percentage             |
| weather_condition| TEXT      | e.g., Clear, Rainy, Cloudy       |
| wind_speed       | FLOAT     | Wind speed in m/s                |
| timestamp        | DATETIME  | Time of data fetch               |

---

## 🚀 Future Enhancements

- Add scheduling using **Airflow** or **cron jobs** for automated daily runs
- Add support for multiple cities
- Build a dashboard (e.g., Power BI / Streamlit) to visualize weather trends
- Add data validation and error logging

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙋‍♂️ Author
CHAITANYA PENUMUDI
