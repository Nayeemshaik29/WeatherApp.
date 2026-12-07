<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Weather App: a sun appears and its rays turn into place.">
  </picture>
</p>

Type a city and see its current weather: temperature, feels-like, minimum and maximum, humidity, wind speed and a short description. A small React app that calls the OpenWeatherMap API.

![React](https://img.shields.io/badge/React-18-12365C?logo=react&logoColor=FFD166)
![Vite](https://img.shields.io/badge/Vite-5-12365C?logo=vite&logoColor=FFD166)
![MUI](https://img.shields.io/badge/MUI-5-12365C?logo=mui&logoColor=8ECAE6)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-12365C?logoColor=8ECAE6)

## How it works

```mermaid
flowchart LR
    U["User types a city"] --> SB["SearchBox<br/>fetch with units=metric"]
    SB -->|"GET /data/2.5/weather"| API["OpenWeatherMap"]
    API --> SB
    SB -->|"temp, feels like, min, max,<br/>humidity, wind, description"| WA["WeatherApp state"]
    WA --> IB["InfoBox card<br/>icon and picture from humidity and temperature"]
```

The card shows a rain picture and a thunderstorm icon when humidity is above 80%, a warm picture and sun icon above 18 degrees, and a cold picture and snowflake otherwise. A red message appears when the request fails.

## Run it

```bash
npm install
npm run dev
npm run build      # checked: builds in about 2 seconds
```

## Things to know

- The OpenWeatherMap API key is a literal value in `src/SearchBox.jsx`, so it is public in this repository. Revoke it in your OpenWeatherMap account, create a new one, and load it from an environment variable (for Vite, `import.meta.env.VITE_WEATHER_KEY`).

## Project structure

```
src/
├── WeatherApp.jsx   holds the weather state
├── SearchBox.jsx    input, fetch and error message
├── InfoBox.jsx      the result card (Material UI)
└── App.jsx, main.jsx, *.css
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
