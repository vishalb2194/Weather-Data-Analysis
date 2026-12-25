# Weather Data Analysis & City Comparison 🌦️

A Python-based weather analytics project that retrieves historical weather data for multiple cities or geographical coordinates and compares their weather patterns through data visualization.

The project uses the Open-Meteo Historical Weather API to analyze temperature, rainfall, snowfall, sunshine duration, and wind conditions.

## 🚀 Features

- **Multiple City Comparison:** Compare historical weather conditions across multiple cities.
- **Coordinate-Based Search:** Retrieve weather data using latitude and longitude.
- **Historical Weather Data:** Analyze daily weather records for a selected period.
- **Temperature Analysis:** Visualize maximum, minimum, and mean temperatures.
- **Rainfall Analysis:** Categorize rainy days by rainfall intensity.
- **Snowfall Analysis:** Compare snowfall patterns across locations.
- **Data Visualization:** Generate charts using Matplotlib and Seaborn.
- **Export Results:** Save generated charts as high-resolution PNG images.
- **Automatic Filename Handling:** Avoid overwriting previously generated charts.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data processing and analysis |
| Requests | API communication |
| Open-Meteo API | Historical weather data |
| API Ninjas Geocoding API | City coordinates |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Requests Cache | API response caching |

## 📊 Weather Parameters Analyzed

- Maximum daily temperature
- Minimum daily temperature
- Mean daily temperature
- Sunrise and sunset
- Daylight duration
- Sunshine duration
- Daily rainfall
- Daily snowfall
- Maximum wind speed
- Dominant wind direction

## 📈 Visualizations

The project generates visual reports for:

1. **Mean Temperature Comparison:** Compare temperature trends across selected cities.
2. **Rainfall Intensity Analysis:** Compare the number of days with negligible, light, moderate, heavy, and extreme rainfall.
3. **Snowfall Intensity Analysis:** Compare snowfall frequency and intensity across locations.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/weather-data-analysis.git
cd weather-data-analysis
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install requests openmeteo-requests requests-cache pandas retry-requests matplotlib seaborn
```

### 4. Configure API credentials

Obtain an API key from [API Ninjas](https://api-ninjas.com/).

Store it in an environment variable rather than hardcoding it in the source code.

```bash
# Windows PowerShell
$env:API_NINJAS_KEY="your_api_key"

# Linux / macOS
export API_NINJAS_KEY="your_api_key"
```

### 5. Run the application

```bash
python main.py
```

Follow the interactive prompts to select cities or enter geographical coordinates.

## 📁 Output

The application can save generated visualizations to a directory specified by the user.

Example output:

```text
output/
├── mean_temperature_plot.png
├── rain_intensity_plot.png
└── snowfall_intensity_plot.png
```

## 🌐 Data Sources

- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- [API Ninjas Geocoding API](https://api-ninjas.com/api/geocoding)

## 🎯 Project Objective

The objective of this project is to demonstrate how Python can be used for API integration, historical data collection, data cleaning, exploratory data analysis, and meaningful visualization.

## 👨‍💻 Author

**Your Name**

GitHub: [YOUR_GITHUB_USERNAME](https://github.com/YOUR_GITHUB_USERNAME)