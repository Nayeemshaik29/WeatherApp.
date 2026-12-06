# Weather App ☀️

<p align="center"><img src="docs/banner.svg" width="100%" alt="Weather App banner"/></p>

> A small **React + Vite** app: search any city and see its current weather from the OpenWeatherMap API.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![API](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B)

```mermaid
flowchart LR
    U["User types a city"] --> SB["SearchBox"]
    SB -->|fetch| API["OpenWeatherMap<br/>/data/2.5/weather"]
    API --> WA["WeatherApp state"]
    WA --> IB["InfoBox card"]
```

## 🚀 Run

```bash
npm install
npm run dev
```

Set your own free OpenWeatherMap key before running (see `src/SearchBox.jsx`); never commit real API keys.

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
