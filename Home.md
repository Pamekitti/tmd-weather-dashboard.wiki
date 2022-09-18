
***
Welcome to the weather-dash wiki!

# Intoduction
Weather Dash is a data visualization web app powered by Plotly DASH. The web app shows weather and climate data extracted from the Thai Meteorological Department's [website](https://www.tmd.go.th/) using python's Beautiful Soup package. With the DASH framework, dashboards are interactive, allowing users to navigate climate data across 77 provinces of Thailand with ease. The app displays crucial sets of weather information such as the average temperature, relative humidity, amount of rain, wind speed, etc. reported from each province both daily and hourly. The app is also designed to automatically update new data every 3 hours.

> 
.
├── Dockerfile
├── README.md
├── app.py
├── assets
│   ├── Provinces_of_Thailand_1.csv
│   ├── day_data.csv
│   ├── id_table.csv
│   ├── main_id_table.csv
│   ├── style.css
│   └── week_data.csv
├── daily_summary
│   └── get_daily_summary.py
├── data_preparation.py
├── data_processor
│   └── process_thai.py
├── explorer.py
├── graphs
│   ├── explorer_graphs.py
│   └── visuals.py
├── index.py
├── map.py
├── overview.py
├── requirements.txt
└── station_summary
    ├── get_id_table.py
    ├── scrape.py
    └── station.py
***

# Data Sources
Currently, the Thai Meteorological Department's [website](https://www.tmd.go.th/) is the sole data source. The Beautiful Soup web scraping technique is used to extract weather data with python. 


***


dddd