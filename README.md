# Optimal Ship Routing System 🚢🌊

An advanced maritime navigation system that calculates the most fuel-efficient and safe routes for ships in the Indian Subcontinent. The system integrates **Real-Time Weather Data**, **Machine Learning (LSTM) for Performance Prediction**, and **Geospatial A* Pathfinding** to optimize voyages around complex geographies like Sri Lanka and the Gulf of Kutch.

![Project Status](https://img.shields.io/badge/Status-Active-success)
![Python](https://img.shields.io/badge/Backend-Flask%20%7C%20TensorFlow-blue)
![React](https://img.shields.io/badge/Frontend-React%20%7C%20Vite-violet)

## 🌟 Key Features

* **Intelligent Pathfinding (A* Algorithm):**
    * Computes optimal paths avoiding land and shallow waters.
    * **Geographic Awareness:** Automatically detects complex coastal areas (Gujarat/Bengal) and switches to a high-resolution grid (0.25°) for precision navigation.
    * **Sri Lanka Routing:** Guaranteed logic to route vessels around Sri Lanka for East-West connectivity.
* **Real-Time Weather Integration:**
    * Fetches live Wind, Wave Height, Current, and Visibility data from OpenWeatherMap.
    * Dynamically adjusts route costs based on weather severity (e.g., avoiding storms).
* **ML Performance Model (LSTM):**
    * A **Long Short-Term Memory (LSTM)** neural network built with TensorFlow/Keras.
    * accurately predicts **Ship Speed** and **Fuel Consumption** by analyzing sequential environmental data.
* **Interactive Dashboard:**
    * React-based UI with Leaflet maps.
    * Real-time "Route Monitor" and "Weather Summary" panels.
    * Visualizes waypoints, distance, and total estimated fuel usage.

## 📂 Project Structure

OPTIMAL SHIP ROUTING_OPTIMAL/
├── backend/
│   ├── data/                  # Geospatial data (Natural Earth shapefiles)
│   ├── models/                # Saved ML models (.h5, .keras)
│   ├── app.py                 # Main Flask API Server
│   ├── ml_model.py            # Script to train/update the LSTM Performance Model
│   ├── weather_api.py         # Module to handle OpenWeatherMap API calls
│   └── requirements.txt       # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── components/        # React components (MapView, WeatherPanel, etc.)
│   │   └── api.js             # Frontend-Backend communication
│   ├── index.html
│   └── package.json
└── .vscode/                   # VS Code configuration

```

## 🛠️ Prerequisites

Before running the project, ensure you have the following installed:

1. **Python 3.8+** (Tested on Python 3.12)
2. **Node.js & npm** (For the frontend)
3. **OpenWeatherMap API Key** (Configured in `backend/weather_api.py` or `.env`)


## 🚀 Installation & Setup

### 1. Backend Setup

Navigate to the backend directory and install Python dependencies.

cd backend
pip install -r requirements.txt


*Note: Key libraries include `flask`, `flask-cors`, `numpy`, `shapely`, `cartopy`, `tensorflow`.*

### 2. Frontend Setup

Navigate to the frontend directory and install Node modules.


cd frontend
npm install


## ▶️ Running the Project

Follow this specific order to initialize the system components properly.

### Step 1: Initialize Weather & ML Models (Backend)

Open a terminal in the `backend` folder.

1. **Test Weather Connection:**

python weather_api.py



*Verifies API key and fetches current conditions.*
2. **Train/Load LSTM Model:**

python ml_model.py



*Trains the LSTM neural network on regional weather data and saves the model to `models/ship_performance_model`.*
3. **Start the Backend Server:**

python app.py




* The server will start on `http://0.0.0.0:5001`.
* It will load land geometries and the LSTM model into memory.



### Step 2: Start the User Interface (Frontend)

Open a **new** terminal in the `frontend` folder.


npm run dev


* The application will launch at `http://localhost:5173`.


## 🖥️ Usage Guide

1. **Open the App:** Go to `http://localhost:5173` in your browser.
2. **Select Route:**
* Click on the map to set a **Start Point** (e.g., Mumbai).
* Click again to set an **End Point** (e.g., Chennai).


3. **Compute:** Click the **"Compute Route"** button.
* *Note: For long routes (e.g., Kandla to Kolkata), the calculation may take a moment as it fetches real-time weather for the entire path.*


4. **Analyze Results:**
* View the generated path (green line) on the map.
* Check the **Voyage Summary Bar** (Top) for Total Hours and Fuel.
* Check the **Weather Panel** (Right) for detailed wind/wave conditions at specific waypoints.


## ⚙️ Configuration

* **Grid Resolution:** The system automatically selects grid size (`0.5°` vs `0.25°`) based on the route location. You can modify this logic in `app.py` -> `create_route()`.
* **Weather API Key:** Ensure your API key is valid in `backend/weather_api.py`.

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/NewFeature`).
3. Commit your changes.
4. Push to the branch and open a Pull Request.


**Developed for Optimal Ship Routing (Indian Subcontinent) © 2026**
