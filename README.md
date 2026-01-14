OIBSIP_WeatherApp_04

Description:
A Python-based weather application with a graphical user interface that allows users to check real-time weather details of any city using the OpenWeatherMap API.

--------------------------------------------------------------
TABLE OF CONTENTS

- Installation
- How to Use
- Features
- Description of Options
- Tech Used
- Methodology

--------------------------------------------------------------
INSTALLATION

1. Download this repository as a ZIP file or clone it.
2. Extract the folder.
3. Open the folder and locate weather_app.py
4. Run the script using Python:

   python weather_app.py

Required libraries:

   pip install requests

Note: Tkinter is included by default with Python.

--------------------------------------------------------------
HOW TO USE

1. Run the script: python weather_app.py
2. Enter the city name in the input field.
3. Click on the "Get Weather" button.
4. View real-time weather details such as temperature, humidity, wind speed, and condition.

--------------------------------------------------------------
FEATURES

- Simple and clean GUI using Tkinter
- Real-time weather data fetching
- Displays temperature in Celsius
- Shows humidity, wind speed, and weather condition
- Error handling for invalid city names
- Handles no-internet connection issues

--------------------------------------------------------------
DESCRIPTION OF OPTIONS

Field / Button                  | Function
--------------------------------|------------------------------------------
City Name Entry                 | Enter the city name
Get Weather                     | Fetch and display weather details
Weather Display Card            | Shows formatted weather information

--------------------------------------------------------------
TECH USED

- Language: Python
- Libraries: Tkinter, Requests
- API: OpenWeatherMap API

--------------------------------------------------------------

METHODOLOGY

Weather App Workflow:

1. User enters a city name.
2. Application sends a request to OpenWeatherMap API.
3. API returns real-time weather data.
4. Extracted data includes temperature, humidity, wind speed, and condition.
5. Weather details are displayed in a user-friendly format.
6. Errors such as invalid city or no internet are handled gracefully.

--------------------------------------------------------------
Author: @Ruchitha

THANK YOU!
