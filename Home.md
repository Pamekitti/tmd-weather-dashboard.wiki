Welcome to the weather-dash wiki!

# Intoduction
Weather Dash is a data visualization web app powered by Plotly DASH. The web app shows weather and climate data extracted from the Thai Meteorological Department's [website](https://www.tmd.go.th/) using python's Beautiful Soup package. With the DASH framework, dashboards are interactive, allowing users to navigate climate data across 77 provinces of Thailand with ease. The app displays crucial sets of weather information such as the average temperature, relative humidity, amount of rain, wind speed, etc. reported from each province both daily and hourly. The app is also designed to automatically update new data every 3 hours.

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
│   ├── get_daily_summary.py
│   ├── province_summary
│   │   ├── province_2022-07_1.csv
│   │   ├── province_2022-07_10.csv
│   │   ├── province_2022-07_11.csv
│   │   ├── province_2022-07_12.csv
│   │   ├── province_2022-07_13.csv
│   │   ├── province_2022-07_14.csv
│   │   ├── province_2022-07_15.csv
│   │   ├── province_2022-07_16.csv
│   │   ├── province_2022-07_17.csv
│   │   ├── province_2022-07_18.csv
│   │   ├── province_2022-07_19.csv
│   │   ├── province_2022-07_2.csv
│   │   ├── province_2022-07_20.csv
│   │   ├── province_2022-07_21.csv
│   │   ├── province_2022-07_22.csv
│   │   ├── province_2022-07_23.csv
│   │   ├── province_2022-07_24.csv
│   │   ├── province_2022-07_25.csv
│   │   ├── province_2022-07_26.csv
│   │   ├── province_2022-07_27.csv
│   │   ├── province_2022-07_28.csv
│   │   ├── province_2022-07_29.csv
│   │   ├── province_2022-07_3.csv
│   │   ├── province_2022-07_30.csv
│   │   ├── province_2022-07_31.csv
│   │   ├── province_2022-07_4.csv
│   │   ├── province_2022-07_5.csv
│   │   ├── province_2022-07_6.csv
│   │   ├── province_2022-07_7.csv
│   │   ├── province_2022-07_8.csv
│   │   ├── province_2022-07_9.csv
│   │   ├── province_2022-08_1.csv
│   │   ├── province_2022-08_10.csv
│   │   ├── province_2022-08_11.csv
│   │   ├── province_2022-08_12.csv
│   │   ├── province_2022-08_13.csv
│   │   ├── province_2022-08_14.csv
│   │   ├── province_2022-08_15.csv
│   │   ├── province_2022-08_16.csv
│   │   ├── province_2022-08_17.csv
│   │   ├── province_2022-08_18.csv
│   │   ├── province_2022-08_19.csv
│   │   ├── province_2022-08_2.csv
│   │   ├── province_2022-08_20.csv
│   │   ├── province_2022-08_21.csv
│   │   ├── province_2022-08_22.csv
│   │   ├── province_2022-08_23.csv
│   │   ├── province_2022-08_24.csv
│   │   ├── province_2022-08_25.csv
│   │   ├── province_2022-08_26.csv
│   │   ├── province_2022-08_27.csv
│   │   ├── province_2022-08_28.csv
│   │   ├── province_2022-08_29.csv
│   │   ├── province_2022-08_3.csv
│   │   ├── province_2022-08_30.csv
│   │   ├── province_2022-08_31.csv
│   │   ├── province_2022-08_4.csv
│   │   ├── province_2022-08_5.csv
│   │   ├── province_2022-08_6.csv
│   │   ├── province_2022-08_7.csv
│   │   ├── province_2022-08_8.csv
│   │   ├── province_2022-08_9.csv
│   │   ├── province_2022-09_1.csv
│   │   ├── province_2022-09_10.csv
│   │   ├── province_2022-09_11.csv
│   │   ├── province_2022-09_2.csv
│   │   ├── province_2022-09_3.csv
│   │   ├── province_2022-09_4.csv
│   │   ├── province_2022-09_5.csv
│   │   ├── province_2022-09_6.csv
│   │   ├── province_2022-09_7.csv
│   │   ├── province_2022-09_8.csv
│   │   ├── province_2022-09_9.csv
│   │   └── province_all.csv
│   ├── responses
│   │   ├── daily_2022-07_1.html
│   │   ├── daily_2022-07_10.html
│   │   ├── daily_2022-07_11.html
│   │   ├── daily_2022-07_12.html
│   │   ├── daily_2022-07_13.html
│   │   ├── daily_2022-07_14.html
│   │   ├── daily_2022-07_15.html
│   │   ├── daily_2022-07_16.html
│   │   ├── daily_2022-07_17.html
│   │   ├── daily_2022-07_18.html
│   │   ├── daily_2022-07_19.html
│   │   ├── daily_2022-07_2.html
│   │   ├── daily_2022-07_20.html
│   │   ├── daily_2022-07_21.html
│   │   ├── daily_2022-07_22.html
│   │   ├── daily_2022-07_23.html
│   │   ├── daily_2022-07_24.html
│   │   ├── daily_2022-07_25.html
│   │   ├── daily_2022-07_26.html
│   │   ├── daily_2022-07_27.html
│   │   ├── daily_2022-07_28.html
│   │   ├── daily_2022-07_29.html
│   │   ├── daily_2022-07_3.html
│   │   ├── daily_2022-07_30.html
│   │   ├── daily_2022-07_31.html
│   │   ├── daily_2022-07_4.html
│   │   ├── daily_2022-07_5.html
│   │   ├── daily_2022-07_6.html
│   │   ├── daily_2022-07_7.html
│   │   ├── daily_2022-07_8.html
│   │   ├── daily_2022-07_9.html
│   │   ├── daily_2022-08_1.html
│   │   ├── daily_2022-08_10.html
│   │   ├── daily_2022-08_11.html
│   │   ├── daily_2022-08_12.html
│   │   ├── daily_2022-08_13.html
│   │   ├── daily_2022-08_14.html
│   │   ├── daily_2022-08_15.html
│   │   ├── daily_2022-08_16.html
│   │   ├── daily_2022-08_17.html
│   │   ├── daily_2022-08_18.html
│   │   ├── daily_2022-08_19.html
│   │   ├── daily_2022-08_2.html
│   │   ├── daily_2022-08_20.html
│   │   ├── daily_2022-08_21.html
│   │   ├── daily_2022-08_22.html
│   │   ├── daily_2022-08_23.html
│   │   ├── daily_2022-08_24.html
│   │   ├── daily_2022-08_25.html
│   │   ├── daily_2022-08_26.html
│   │   ├── daily_2022-08_27.html
│   │   ├── daily_2022-08_28.html
│   │   ├── daily_2022-08_29.html
│   │   ├── daily_2022-08_3.html
│   │   ├── daily_2022-08_30.html
│   │   ├── daily_2022-08_31.html
│   │   ├── daily_2022-08_4.html
│   │   ├── daily_2022-08_5.html
│   │   ├── daily_2022-08_6.html
│   │   ├── daily_2022-08_7.html
│   │   ├── daily_2022-08_8.html
│   │   ├── daily_2022-08_9.html
│   │   ├── daily_2022-09_1.html
│   │   ├── daily_2022-09_10.html
│   │   ├── daily_2022-09_11.html
│   │   ├── daily_2022-09_2.html
│   │   ├── daily_2022-09_3.html
│   │   ├── daily_2022-09_4.html
│   │   ├── daily_2022-09_5.html
│   │   ├── daily_2022-09_6.html
│   │   ├── daily_2022-09_7.html
│   │   ├── daily_2022-09_8.html
│   │   └── daily_2022-09_9.html
│   └── station_summary
│       ├── station_2022-07_1.csv
│       ├── station_2022-07_10.csv
│       ├── station_2022-07_11.csv
│       ├── station_2022-07_12.csv
│       ├── station_2022-07_13.csv
│       ├── station_2022-07_14.csv
│       ├── station_2022-07_15.csv
│       ├── station_2022-07_16.csv
│       ├── station_2022-07_17.csv
│       ├── station_2022-07_18.csv
│       ├── station_2022-07_19.csv
│       ├── station_2022-07_2.csv
│       ├── station_2022-07_20.csv
│       ├── station_2022-07_21.csv
│       ├── station_2022-07_22.csv
│       ├── station_2022-07_23.csv
│       ├── station_2022-07_24.csv
│       ├── station_2022-07_25.csv
│       ├── station_2022-07_26.csv
│       ├── station_2022-07_27.csv
│       ├── station_2022-07_28.csv
│       ├── station_2022-07_29.csv
│       ├── station_2022-07_3.csv
│       ├── station_2022-07_30.csv
│       ├── station_2022-07_31.csv
│       ├── station_2022-07_4.csv
│       ├── station_2022-07_5.csv
│       ├── station_2022-07_6.csv
│       ├── station_2022-07_7.csv
│       ├── station_2022-07_8.csv
│       ├── station_2022-07_9.csv
│       ├── station_2022-08_1.csv
│       ├── station_2022-08_10.csv
│       ├── station_2022-08_11.csv
│       ├── station_2022-08_12.csv
│       ├── station_2022-08_13.csv
│       ├── station_2022-08_14.csv
│       ├── station_2022-08_15.csv
│       ├── station_2022-08_16.csv
│       ├── station_2022-08_17.csv
│       ├── station_2022-08_18.csv
│       ├── station_2022-08_19.csv
│       ├── station_2022-08_2.csv
│       ├── station_2022-08_20.csv
│       ├── station_2022-08_21.csv
│       ├── station_2022-08_22.csv
│       ├── station_2022-08_23.csv
│       ├── station_2022-08_24.csv
│       ├── station_2022-08_25.csv
│       ├── station_2022-08_26.csv
│       ├── station_2022-08_27.csv
│       ├── station_2022-08_28.csv
│       ├── station_2022-08_29.csv
│       ├── station_2022-08_3.csv
│       ├── station_2022-08_30.csv
│       ├── station_2022-08_31.csv
│       ├── station_2022-08_4.csv
│       ├── station_2022-08_5.csv
│       ├── station_2022-08_6.csv
│       ├── station_2022-08_7.csv
│       ├── station_2022-08_8.csv
│       ├── station_2022-08_9.csv
│       ├── station_2022-09_1.csv
│       ├── station_2022-09_10.csv
│       ├── station_2022-09_11.csv
│       ├── station_2022-09_2.csv
│       ├── station_2022-09_3.csv
│       ├── station_2022-09_4.csv
│       ├── station_2022-09_5.csv
│       ├── station_2022-09_6.csv
│       ├── station_2022-09_7.csv
│       ├── station_2022-09_8.csv
│       ├── station_2022-09_9.csv
│       └── station_all.csv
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
    ├── day_csv
    │   ├── day_48300.csv
    │   ├── day_48302.csv
    │   ├── day_48303.csv
    │   ├── day_48304.csv
    │   ├── day_48307.csv
    │   ├── day_48310.csv
    │   ├── day_48315.csv
    │   ├── day_48324.csv
    │   ├── day_48325.csv
    │   ├── day_48326.csv
    │   ├── day_48327.csv
    │   ├── day_48328.csv
    │   ├── day_48329.csv
    │   ├── day_48330.csv
    │   ├── day_48331.csv
    │   ├── day_48333.csv
    │   ├── day_48334.csv
    │   ├── day_48350.csv
    │   ├── day_48351.csv
    │   ├── day_48352.csv
    │   ├── day_48353.csv
    │   ├── day_48354.csv
    │   ├── day_48355.csv
    │   ├── day_48356.csv
    │   ├── day_48357.csv
    │   ├── day_48358.csv
    │   ├── day_48360.csv
    │   ├── day_48363.csv
    │   ├── day_48372.csv
    │   ├── day_48373.csv
    │   ├── day_48374.csv
    │   ├── day_48375.csv
    │   ├── day_48376.csv
    │   ├── day_48377.csv
    │   ├── day_48378.csv
    │   ├── day_48379.csv
    │   ├── day_48380.csv
    │   ├── day_48381.csv
    │   ├── day_48382.csv
    │   ├── day_48383.csv
    │   ├── day_48384.csv
    │   ├── day_48385.csv
    │   ├── day_48386.csv
    │   ├── day_48387.csv
    │   ├── day_48390.csv
    │   ├── day_48391.csv
    │   ├── day_48400.csv
    │   ├── day_48401.csv
    │   ├── day_48402.csv
    │   ├── day_48403.csv
    │   ├── day_48404.csv
    │   ├── day_48405.csv
    │   ├── day_48406.csv
    │   ├── day_48407.csv
    │   ├── day_48408.csv
    │   ├── day_48409.csv
    │   ├── day_48410.csv
    │   ├── day_48413.csv
    │   ├── day_48415.csv
    │   ├── day_48416.csv
    │   ├── day_48417.csv
    │   ├── day_48418.csv
    │   ├── day_48419.csv
    │   ├── day_48420.csv
    │   ├── day_48421.csv
    │   ├── day_48425.csv
    │   ├── day_48426.csv
    │   ├── day_48427.csv
    │   ├── day_48429.csv
    │   ├── day_48430.csv
    │   ├── day_48431.csv
    │   ├── day_48432.csv
    │   ├── day_48433.csv
    │   ├── day_48434.csv
    │   ├── day_48435.csv
    │   ├── day_48436.csv
    │   ├── day_48437.csv
    │   ├── day_48438.csv
    │   ├── day_48439.csv
    │   ├── day_48440.csv
    │   ├── day_48450.csv
    │   ├── day_48451.csv
    │   ├── day_48453.csv
    │   ├── day_48454.csv
    │   ├── day_48455.csv
    │   ├── day_48456.csv
    │   ├── day_48457.csv
    │   ├── day_48458.csv
    │   ├── day_48459.csv
    │   ├── day_48460.csv
    │   ├── day_48461.csv
    │   ├── day_48462.csv
    │   ├── day_48463.csv
    │   ├── day_48464.csv
    │   ├── day_48465.csv
    │   ├── day_48474.csv
    │   ├── day_48475.csv
    │   ├── day_48477.csv
    │   ├── day_48478.csv
    │   ├── day_48479.csv
    │   ├── day_48480.csv
    │   ├── day_48481.csv
    │   ├── day_48500.csv
    │   ├── day_48501.csv
    │   ├── day_48517.csv
    │   ├── day_48520.csv
    │   ├── day_48532.csv
    │   ├── day_48550.csv
    │   ├── day_48551.csv
    │   ├── day_48552.csv
    │   ├── day_48554.csv
    │   ├── day_48555.csv
    │   ├── day_48556.csv
    │   ├── day_48557.csv
    │   ├── day_48560.csv
    │   ├── day_48561.csv
    │   ├── day_48563.csv
    │   ├── day_48564.csv
    │   ├── day_48565.csv
    │   ├── day_48566.csv
    │   ├── day_48567.csv
    │   ├── day_48568.csv
    │   ├── day_48569.csv
    │   ├── day_48570.csv
    │   ├── day_48571.csv
    │   ├── day_48574.csv
    │   ├── day_48580.csv
    │   ├── day_48581.csv
    │   ├── day_48583.csv
    │   ├── new_day_48384.csv
    │   └── new_day_48407.csv
    ├── get_id_table.py
    ├── html
    │   ├── 1.html
    │   ├── 10.html
    │   ├── 11.html
    │   ├── 12.html
    │   ├── 13.html
    │   ├── 14.html
    │   ├── 15.html
    │   ├── 16.html
    │   ├── 17.html
    │   ├── 18.html
    │   ├── 19.html
    │   ├── 2.html
    │   ├── 20.html
    │   ├── 21.html
    │   ├── 22.html
    │   ├── 23.html
    │   ├── 24.html
    │   ├── 25.html
    │   ├── 26.html
    │   ├── 27.html
    │   ├── 28.html
    │   ├── 29.html
    │   ├── 3.html
    │   ├── 30.html
    │   ├── 31.html
    │   ├── 32.html
    │   ├── 33.html
    │   ├── 34.html
    │   ├── 35.html
    │   ├── 36.html
    │   ├── 37.html
    │   ├── 38.html
    │   ├── 39.html
    │   ├── 4.html
    │   ├── 40.html
    │   ├── 41.html
    │   ├── 42.html
    │   ├── 43.html
    │   ├── 44.html
    │   ├── 45.html
    │   ├── 46.html
    │   ├── 47.html
    │   ├── 48.html
    │   ├── 49.html
    │   ├── 5.html
    │   ├── 50.html
    │   ├── 51.html
    │   ├── 52.html
    │   ├── 53.html
    │   ├── 54.html
    │   ├── 55.html
    │   ├── 56.html
    │   ├── 57.html
    │   ├── 58.html
    │   ├── 59.html
    │   ├── 6.html
    │   ├── 60.html
    │   ├── 61.html
    │   ├── 62.html
    │   ├── 63.html
    │   ├── 64.html
    │   ├── 65.html
    │   ├── 66.html
    │   ├── 67.html
    │   ├── 68.html
    │   ├── 69.html
    │   ├── 7.html
    │   ├── 70.html
    │   ├── 71.html
    │   ├── 72.html
    │   ├── 73.html
    │   ├── 74.html
    │   ├── 75.html
    │   ├── 76.html
    │   ├── 77.html
    │   ├── 78.html
    │   ├── 79.html
    │   ├── 8.html
    │   ├── 80.html
    │   ├── 81.html
    │   └── 9.html
    ├── scrape.py
    ├── station.py
    ├── station_html
    │   ├── 48300.html
    │   ├── 48302.html
    │   ├── 48303.html
    │   ├── 48304.html
    │   ├── 48326.html
    │   ├── 48327.html
    │   ├── 48568.html
    │   ├── 48569.html
    │   ├── 48571.html
    │   └── 48574.html
    └── week_csv
        ├── week_48300.csv
        ├── week_48302.csv
        ├── week_48303.csv
        ├── week_48304.csv
        ├── week_48307.csv
        ├── week_48310.csv
        ├── week_48315.csv
        ├── week_48324.csv
        ├── week_48325.csv
        ├── week_48326.csv
        ├── week_48327.csv
        ├── week_48328.csv
        ├── week_48329.csv
        ├── week_48330.csv
        ├── week_48331.csv
        ├── week_48333.csv
        ├── week_48334.csv
        ├── week_48350.csv
        ├── week_48351.csv
        ├── week_48352.csv
        ├── week_48353.csv
        ├── week_48354.csv
        ├── week_48355.csv
        ├── week_48356.csv
        ├── week_48357.csv
        ├── week_48358.csv
        ├── week_48360.csv
        ├── week_48363.csv
        ├── week_48372.csv
        ├── week_48373.csv
        ├── week_48374.csv
        ├── week_48375.csv
        ├── week_48376.csv
        ├── week_48377.csv
        ├── week_48378.csv
        ├── week_48379.csv
        ├── week_48380.csv
        ├── week_48381.csv
        ├── week_48382.csv
        ├── week_48383.csv
        ├── week_48384.csv
        ├── week_48385.csv
        ├── week_48386.csv
        ├── week_48387.csv
        ├── week_48390.csv
        ├── week_48391.csv
        ├── week_48400.csv
        ├── week_48401.csv
        ├── week_48402.csv
        ├── week_48403.csv
        ├── week_48404.csv
        ├── week_48405.csv
        ├── week_48406.csv
        ├── week_48407.csv
        ├── week_48408.csv
        ├── week_48409.csv
        ├── week_48410.csv
        ├── week_48413.csv
        ├── week_48415.csv
        ├── week_48416.csv
        ├── week_48417.csv
        ├── week_48418.csv
        ├── week_48419.csv
        ├── week_48420.csv
        ├── week_48421.csv
        ├── week_48425.csv
        ├── week_48426.csv
        ├── week_48427.csv
        ├── week_48429.csv
        ├── week_48430.csv
        ├── week_48431.csv
        ├── week_48432.csv
        ├── week_48433.csv
        ├── week_48434.csv
        ├── week_48435.csv
        ├── week_48436.csv
        ├── week_48437.csv
        ├── week_48438.csv
        ├── week_48439.csv
        ├── week_48440.csv
        ├── week_48450.csv
        ├── week_48451.csv
        ├── week_48453.csv
        ├── week_48454.csv
        ├── week_48455.csv
        ├── week_48456.csv
        ├── week_48457.csv
        ├── week_48458.csv
        ├── week_48459.csv
        ├── week_48460.csv
        ├── week_48461.csv
        ├── week_48462.csv
        ├── week_48463.csv
        ├── week_48464.csv
        ├── week_48465.csv
        ├── week_48474.csv
        ├── week_48475.csv
        ├── week_48477.csv
        ├── week_48478.csv
        ├── week_48479.csv
        ├── week_48480.csv
        ├── week_48481.csv
        ├── week_48500.csv
        ├── week_48501.csv
        ├── week_48517.csv
        ├── week_48520.csv
        ├── week_48532.csv
        ├── week_48550.csv
        ├── week_48551.csv
        ├── week_48552.csv
        ├── week_48554.csv
        ├── week_48555.csv
        ├── week_48556.csv
        ├── week_48557.csv
        ├── week_48560.csv
        ├── week_48561.csv
        ├── week_48563.csv
        ├── week_48564.csv
        ├── week_48565.csv
        ├── week_48566.csv
        ├── week_48567.csv
        ├── week_48568.csv
        ├── week_48569.csv
        ├── week_48570.csv
        ├── week_48571.csv
        ├── week_48574.csv
        ├── week_48580.csv
        ├── week_48581.csv
        └── week_48583.csv

# Data Sources
Currently, the Thai Meteorological Department's [website](https://www.tmd.go.th/) is the sole data source. The Beautiful Soup web scraping technique is used to extract weather data with python. 


