# Weather Data Pipeline: OpenWeather → Snowflake

A small scheduled data pipeline. Every 10 minutes it pulls current weather for Kathmandu from the OpenWeather API, extracts the fields it needs, and loads them into a Snowflake table for analysis over time.

## How it works

```
OpenWeather API ──(every 10 min)──▶ main.py ──▶ insert_into_db.py ──▶ Snowflake (testdb.test_table)
```

| File | Purpose |
|---|---|
| `db_create.py` | One-time setup: creates the schema and the `test_table` (timestamp, max_temp, min_temp, humidity) |
| `main.py` | Scheduler: calls the API, parses the JSON response, converts the Unix timestamp |
| `insert_into_db.py` | Loads one reading into Snowflake with a parameterised query |
| `validate.py` | Connection check: prints the Snowflake version |

## Tech stack

Python · Requests · Snowflake Connector · `schedule` · python-dotenv

## Running it

```bash
pip install -r requirements.txt
cp .env.example .env      # then fill in your OpenWeather key and Snowflake credentials
python validate.py        # check the Snowflake connection
python db_create.py       # create the table (first run only)
python main.py            # start collecting every 10 minutes
```

All credentials are read from environment variables, and none are stored in the code.
