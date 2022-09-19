Welcome to the weather-dash wiki!

# Intoduction
Weather Dash is a data visualization web app powered by Plotly DASH. The web app shows weather and climate data extracted from the Thai Meteorological Department's [website](https://www.tmd.go.th/) using python's Beautiful Soup [package](https://beautiful-soup-4.readthedocs.io/en/latest/). With the DASH framework, dashboards are interactive, allowing users to navigate climate data across 77 provinces of Thailand with ease. The app displays crucial sets of weather information such as the average temperature, relative humidity, amount of rain, wind speed, etc. reported from each province both daily and hourly. The app is also designed to automatically update new data every 3 hours.

# Repo Structure
```bash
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
The project contains three main steps:
1. Data sourcing
2. Developing the web app
3. Deployment

# 1. Data Sources
Currently, the Thai Meteorological Department's [website](https://www.tmd.go.th/) is the sole data source. The Beautiful Soup web scraping technique is used to extract weather data with python. There are two methods to extract data:
* Method 1: Using Web scraping from each station of provinces
* Method 2: Calling POST request to request data and perform web scraping

## Method 1
Thai Meteorological Department contains a climate summary of each province in the country on this page, [https://www.tmd.go.th/province.php?id=37](https://www.tmd.go.th/province.php?id=37). Here, there is an id indicating the province. In this case for Bangkok, the province id is 37. In certain provinces, they might contain multiple stations which also contain ids. Thus, `get_id_table.py` loops through all province ids to get station ids and the links to the data summary [page](https://www.tmd.go.th/province_weather_stat.php?StationNumber=48455) for each of them. Then, `scrape.py` is used to extract hourly data from those pages.

## Method 2
Another [page](https://www.tmd.go.th/climate/climate.php?FileID=1) of the website also contains summarized climate data of all provinces daily. To extract the data from a particular data, the website has to receive a POST request via boxes indicating the date and month on the top left. Thus, `get_daily_summary.py` uses the POST request method with identified payloads to extract data of certain days. Then, we can perform web scraping to get the daily data for the last 3 months.

# 2. Web App Development
We use the DASH framework to simplify web development allowing us to quickly build an interactive data visualization web app. Dash wraps HTML, CSS, and JavaScript in pure Python. By using the Python Dash HTML Components module, you may create your layout without writing HTML or using an HTML templating engine. These are python files that are associated with this part: `app.py`, `index.py`, `map.py`, `overview.py`, `explorer.py`, and `style.css`.

There are three main pillars in developing Dash.
## A. Web Components (Layout)
One can either use HTML or Dash Bootstrap Components to construct the app layout. Dash allows HTML to be written in python. In this project, HTML components are decorated with `style.css`, while dbc uses a built-in theme. Furthermore, the Dash Core Component possesses components, like dropdowns, checklists, and sliders which add interactiveness to the app. We will get back to dcc later in the Dash callback part. To sum up, our app contains 3 layouts including `map.py`, `overview.py`, and `explorer.py`. These pages are connected with a page callback function in `index.py` creating a sidebar for users to navigate between pages using callbacks.

## B. Graphs and Infographics
Now, with the page structure created. We must add content where we add a LOT of graphs listed in `explorer_graphs.py` and `visuals.py`. On the first page, we have a Choropleth map of Thailand powered by [Mapbox](https://www.mapbox.com/). On other pages, we have line graphs. I wish to cover more details about how to construct graphs in the future.

## C. Callbacks
@app.callback allows the app to accept inputs from Dash Core Component and generate responses or feedback that alter the way we present data. This is the way we create interactiveness can we can design how it works the way we want in the callback function. For example, it can be picking data to display in the dropdown. And once the user clicks, the graphs change to show that data. Here on the first page, we added a hover input to show the line graph of the particular province once the users just hover their mouse over the province on the map. On the last page of the data explorer, two separate callbacks are utilized. One callback pops up new containers to let the user plots more graphs, while another set of callbacks configure how graphs in those contains have to be plotted.

# 3. Deployment
In this case, we decided to use Microsoft Azure's container instance services to host our custom-made docker container and let the app runs on it. Keep in mind that we must set the host address to `0.0.0.0` and set the port to `os.environ['APP_PORT']`. The host address allows other computers to access the app, while we will set the port to default (80) in Azure. To begin with, we must construct a Dockerfile by simply renaming an empty file 'Dockerfile' and Pycharm will automatically detect the file type. Then, I use `pipreqs` in the terminal to generate the requirements.txt. This is how I wrote my [Dockerfile](https://github.com/Pamekitti/weather-dash/blob/main/Dockerfile), but one can customize it any way they want. A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image. Using docker build users can create an automated build that executes several command-line instructions in succession. Now, we must build an image from this Dockerfile and put it on Azure so that we can create a container to host our app. But first, let's build an image using this command for macOS Apple silicon chip `docker buildx build --platform=linux/amd64 -t account-name/image-name:latest .`. Do not forget to add a '.' at the end with a spacebar. Next, we have to push this image to a hub which I chose the [Docker Hub](https://hub.docker.com/). I push the image using this command `docker push account-name/image-name:latest`. Now, we are ready to create a container instance in Azure. Simply navigate through the search bar, and you will find the container instance. On the page, fill info as follows.

![image](https://user-images.githubusercontent.com/93110244/190957953-7333dda7-26ae-46dc-b826-ceaa0d320ed3.png)

If you are using Docker Hub like me, I filled `registry.hub.docker.com/account-name/image-name:latest` on the image blank. Click next if everything is all set. On the next page, write your DNS name label and leave the next one as a tenant. I also leave ports as 80 then click next. On the next page, we have to set Environment variables as we have set `port=os.environ['APP_PORT']` in `index.py`. Thus, we write:

![image](https://user-images.githubusercontent.com/93110244/190958505-ea5e51ef-fd74-4ab5-b9d5-c7c1ea71c149.png)

After everything is all set, you are ready to review + create the instance.

![image](https://user-images.githubusercontent.com/93110244/190958713-ba3856ed-bc54-4678-88ec-203c0883d380.png)

When the container instance is started and running. FQDN is the address of the leads to the app website. You must add an additional port number if you are not using port 80, ex. `:8080`. I use port 80 which is a default port, so I do have to add `:80` after the FQDN. You have made it to the end! If you have more questions, please feel free to ask! or email me at 'pamekitti.p@gmail.com'