Welcome to the weather-dash wiki!

# Intoduction
Weather Dash is a data visualization web app powered by Plotly DASH. The web app shows weather and climate data extracted from the Thai Meteorological Department's [website](https://www.tmd.go.th/) using python's Beautiful Soup package. With the DASH framework, dashboards are interactive, allowing users to navigate climate data across 77 provinces of Thailand with ease. The app displays crucial sets of weather information such as the average temperature, relative humidity, amount of rain, wind speed, etc. reported from each province both daily and hourly. The app is also designed to automatically update new data every 3 hours.

# Repo Structure
```bash
.
├── Dockerfile # Dockerfile
├── README.md
├── app.py # initilize DASH
├── assets # CSV files for utilities and a CSS file for the web app
│   ├── Provinces_of_Thailand_1.csv # Map Thai province name to English province name (source: Provinces of Thailand, Wikipedia)
│   ├── day_data.csv # store hourly data
│   ├── id_table.csv # table for station and province id mapping
│   ├── main_id_table.csv # table for main station and province id mapping (with English province name translated)
│   ├── style.css # CSS file that prettifies DASH
│   └── week_data.csv # store daily data for the last week
├── daily_summary
│   └── get_daily_summary.py # Get daily data (Method 2)
├── data_preparation.py # main file that summarizes data cleaning and preprocessing in a run (Method 1)
├── data_processor
│   └── process_thai.py # utility function to process Thai data
├── explorer.py # DASH page layout 3
├── graphs
│   ├── explorer_graphs.py # functions that plot graphs for DASH page layout 3
│   └── visuals.py # functions that plot graphs for DASH page layouts 1 & 2
├── index.py # MAIN python file to run the web app
├── map.py # DASH page layout 1
├── overview.py # DASH page layout 2
├── requirements.txt # package install requirements
└── station_summary # web scraping data (Method 1)
    ├── get_id_table.py # get the id of stations from each province
    ├── scrape.py # perform web scraping
    └── station.py # a class to extract and store data from a station
```
There are 

# Data Sources
Currently, the Thai Meteorological Department's [website](https://www.tmd.go.th/) is the sole data source. The Beautiful Soup web scraping technique is used to extract weather data with python. 