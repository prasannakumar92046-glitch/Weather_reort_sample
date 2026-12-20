# 🌦️ Weather Report

A web-based Weather Report application that allows users to check real-time weather information by entering a city name or selecting a location directly on an interactive map.

## 🚀 Features

- 🔍 Search weather by city or place name.
- 🗺️ Select any location using an interactive map.
- 📍 Automatically identify the selected location name.
- 🌡️ Display current temperature.
- 🤒 Display feels-like temperature.
- 💧 Show relative humidity.
- 🌧️ Show precipitation.
- 💨 Display wind speed.
- 🌤️ Show weather conditions using weather codes.
- 📌 Automatically update the map marker based on the selected location.

## 🛠️ Technologies Used

- **HTML5** – Structure of the application.
- **CSS** – Styling and layout.
- **JavaScript** – Application logic and API integration.
- **Leaflet.js** – Interactive map functionality.
- **OpenStreetMap** – Map tiles and geographical data.
- **Open-Meteo API** – Weather information and city geocoding.
- **Nominatim API** – Reverse geocoding to identify selected map locations.

**Note:** The HTML,CSS and JS code all are in one index.html file, The CSS code written as internal css and JS code weitten in between <script> tag.

## 🔗 APIs Used

| API | Purpose |
|---|---|
| Open-Meteo Forecast API | Fetch current weather |
| Open-Meteo Geocoding API | Search places by name |
| Nominatim API | Get place names from map coordinates |
| OpenStreetMap | Display interactive map tiles |

**Note:** These APIs do not require an API key for the basic usage in this project. Public Nominatim and OpenStreetMap tile usage policies apply.

## 📂 Project Structure

```text
Weather-Report/
│
├── index.html
└── Readme.md
```

## ⚙️ How It Works

1. Enter a city name in the search box.
2. The Open-Meteo Geocoding API retrieves its coordinates.
3. Alternatively, click any location on the interactive map.
4. Nominatim identifies the selected location using its coordinates.
5. The Open-Meteo Weather API fetches current weather information.
6. The application displays the weather report and updates the map marker.

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/prasannakumar92046-glitch/Weather_reort_sample.git
```

2. Open the project folder.
3. Run `index.html` using a local development server.
4. Search for a city or click a location on the map.

## 👨‍💻 Author

**Prasanna**

Developed as a learning project to practice frontend web development and API integration.
---

⭐ If you find this project useful, consider giving it a star!