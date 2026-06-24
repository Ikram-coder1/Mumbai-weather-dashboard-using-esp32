# Mumbai Weather Dashboard using ESP32

This project started as an experiment to learn how ESP32 communicates with cloud services and MQTT brokers. The goal was to fetch live weather data for Mumbai, publish it using MQTT, and visualize it on a dashboard that can be accessed remotely.

The ESP32 connects to Wi-Fi, requests weather information from OpenWeatherMap, and publishes temperature, humidity, and weather conditions to a HiveMQ MQTT broker. Node-RED subscribes to these topics and displays the data on a live dashboard.

## What the project does

* Fetches real-time Mumbai weather data from OpenWeatherMap
* Publishes weather data using MQTT
* Displays live temperature and humidity values
* Shows current weather conditions
* Maintains weather history charts in Node-RED
* Allows dashboard access through a public ngrok URL

## Project Architecture

```text
OpenWeatherMap API
        ↓
      ESP32
        ↓
      MQTT
   (HiveMQ)
        ↓
    Node-RED
        ↓
   Dashboard
        ↓
     ngrok
```

## Dashboard

The dashboard displays:

* Current Temperature
* Current Humidity
* Current Weather Condition
* Temperature History
* Humidity History
* Last Updated Timestamp

## Hardware Used

* ESP32 DevKit V1
* USB Cable
* Wi-Fi Connection

## Software Used

* Arduino IDE
* Node-RED
* HiveMQ MQTT Broker
* OpenWeatherMap API
* ngrok

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/Ikram-coder1/Mumbai-weather-dashboard-using-esp32.git
```

### 2. Configure credentials

Create a file named:

```text
config.h
```

Add your Wi-Fi credentials and OpenWeather API key:

```cpp
#ifndef CONFIG_H
#define CONFIG_H

#define WIFI_SSID "YOUR_WIFI_NAME"
#define WIFI_PASSWORD "YOUR_WIFI_PASSWORD"
#define API_KEY "YOUR_OPENWEATHER_API_KEY"

#endif
```

### 3. Upload the ESP32 code

Open the Arduino sketch and upload it to the ESP32.

### 4. Import Node-RED Flow

Import the dashboard JSON from the NodeRED folder and deploy it.

### 5. Open Dashboard

Local:

```text
http://localhost:1880/ui
```

Public:

```text
<YOUR_NGROK_URL>/ui
```

## MQTT Topics

```text
weather/mumbai/temp
weather/mumbai/humidity
weather/mumbai/condition
```

## Things I Learned

While building this project I got hands-on experience with:

* ESP32 networking
* REST API requests
* JSON parsing
* MQTT communication
* Node-RED dashboards
* Remote dashboard hosting using ngrok

## Future Improvements

Some ideas that can be added later:

* Support for multiple cities
* Database storage for historical weather data
* Forecast information
* Mobile application
* Grafana dashboard integration



VIIT Pune
