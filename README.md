# US Live Fire Data Map 🔥

A real-time web application for monitoring active wildfires across the United States using NASA's FIRMS (Fire Information for Resource Management System) API.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-green.svg)
![License](https://img.shields.io/badge/license-MIT-purple.svg)

## 🌟 Features

### Core Features
- **Real-Time Fire Detection**: Live tracking of active fires detected by NASA's MODIS and VIIRS satellites
- **Interactive Mapping**: Full-featured map with zoom, pan, and clickable fire markers
- **Intelligent Clustering**: Automatic clustering of fire markers in dense areas for better performance
- **Multi-Satellite Support**: Data from both MODIS (1km resolution) and VIIRS (375m resolution) satellites
- **Auto-Refresh**: Automatic data updates every 15 minutes
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices

### Advanced Features
- **Smart Filtering**: 
  - Filter by confidence level (High/Medium/Low)
  - Filter by fire type (Vegetation/Probable)
  - Time range selector (24h/48h/7 days)
  - State boundary overlays
- **Detailed Fire Information**:
  - Exact coordinates
  - Detection timestamp
  - Confidence percentage
  - Fire Radiative Power (FRP)
  - Satellite source
  - Brightness temperature
- **Performance Optimization**:
  - Server-side caching (15-minute intervals)
  - Lazy loading for off-screen markers
  - Compressed API responses

### Bonus Features
- **Historical Fire Analysis**: 
  - View 10-year fire history for any location
  - Interactive time-series graphs
  - Seasonal pattern analysis
  - Fire frequency heat maps
- **Data Export**: Download fire data in CSV format
- **Predictive Analytics**: Basic fire risk assessment based on historical patterns

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- NASA FIRMS API key ([Get one here](https://firms.modaps.eosdis.nasa.gov/api/))
- 2GB RAM minimum
- Modern web browser

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/us-fire-map.git
cd us-fire-map
```

2. **Create virtual environment**
```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Configure environment variables**
```bash
cp .env.example .env
```

Edit `.env` file and add your configuration:
```env
NASA_API_KEY=your_nasa_api_key_here
FLASK_ENV=development
FLASK_DEBUG=True
SECRET_KEY=your_secret_key_here
CACHE_TYPE=simple
CACHE_DEFAULT_TIMEOUT=900
```

5. **Initialize the database (for historical data)**
```bash
python init_db.py
```

6. **Run the application**
```bash
python app.py
```

7. **Access the application**
Open your browser and navigate to: `http://localhost:5000`

## 📁 Project Structure

```
us-fire-map/
├── app.py                  # Main Flask application
├── requirements.txt        # Python dependencies
├── .env.example           # Environment variables template
├── init_db.py             # Database initialization script
├── README.md              # Project documentation
├── LICENSE                # MIT license file
│
├── config/
│   ├── __init__.py
│   └── settings.py        # Configuration management
│
├── api/
│   ├── __init__.py
│   ├── nasa_firms.py      # NASA FIRMS API client
│   └── routes.py          # API endpoints
│
├── utils/
│   ├── __init__.py
│   ├── data_processor.py  # Data processing utilities
│   ├── geo_utils.py       # Geographic calculations
│   └── cache_manager.py   # Caching utilities
│
├── static/
│   ├── css/
│   │   ├── main.css       # Custom styles
│   │   └── map.css        # Map-specific styles
│   ├── js/
│   │   ├── app.js         # Main application logic
│   │   ├── map.js         # Map initialization and controls
│   │   ├── filters.js     # Filter functionality
│   │   └── historical.js  # Historical data features
│   └── img/
│       └── fire-icons/    # Custom fire markers
│
├── templates/
│   ├── base.html          # Base template
│   ├── index.html         # Main map interface
│   └── components/
│       ├── filters.html   # Filter controls
│       ├── legend.html    # Map legend
│       └── modal.html     # Info modals
│
├── data/
│   ├── cache/             # Cached API responses
│   └── historical/        # Historical fire data
│
└── tests/
    ├── test_api.py        # API tests
    ├── test_processor.py  # Data processing tests
    └── test_utils.py      # Utility function tests
```

## 🛠️ Technology Stack

### Backend
- **Framework**: Flask 2.3.x
- **Language**: Python 3.8+
- **Caching**: Flask-Caching with Redis support
- **Data Processing**: Pandas, NumPy
- **HTTP Client**: Requests
- **Environment**: python-dotenv

### Frontend
- **Mapping**: Leaflet.js 1.9.x
- **UI Framework**: Bootstrap 3.4.1
- **Charts**: Chart.js 2.9.4
- **JavaScript**: jQuery 3.6.0
- **Icons**: Font Awesome 5.15.x
- **Clustering**: Leaflet.markercluster

### Data Sources
- **Primary**: NASA FIRMS API
- **Satellites**: MODIS (Terra & Aqua), VIIRS (Suomi-NPP & NOAA-20)
- **Map Tiles**: OpenStreetMap
- **Boundaries**: US Census Bureau TIGER/Line

## 📊 API Endpoints

### Public Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Main map interface |
| `/api/active-fires` | GET | Current fire data |
| `/api/historical-fires/<lat>/<lon>` | GET | Historical data for location |
| `/api/fire-stats` | GET | Statistical summary |
| `/api/states/<state_code>/fires` | GET | Fires by state |

### Request Parameters

**Active Fires Endpoint**
```
GET /api/active-fires?confidence=high&days=2&satellite=MODIS
```

Parameters:
- `confidence`: `high`, `medium`, `low` (optional)
- `days`: 1-7 (default: 1)
- `satellite`: `MODIS`, `VIIRS`, `ALL` (default: ALL)
- `bounds`: `minLat,minLon,maxLat,maxLon` (optional)

### Response Format

```json
{
  "status": "success",
  "data": {
    "type": "FeatureCollection",
    "features": [
      {
        "type": "Feature",
        "geometry": {
          "type": "Point",
          "coordinates": [-120.5, 38.5]
        },
        "properties": {
          "brightness": 320.5,
          "confidence": 95,
          "frp": 45.2,
          "satellite": "MODIS",
          "detected_at": "2025-01-15T14:30:00Z"
        }
      }
    ]
  },
  "metadata": {
    "total_fires": 150,
    "last_updated": "2025-01-15T15:00:00Z",
    "cache_ttl": 900
  }
}
```

## 🗺️ Usage Guide

### Understanding the Interface

#### Map Controls
- **Zoom Controls**: Use +/- buttons or scroll wheel
- **Layer Toggle**: Switch between street and satellite view
- **Fullscreen**: F11 or fullscreen button
- **Reset View**: Double-click to reset to default view

#### Fire Markers
- 🔴 **Red Markers**: High confidence fires (>80%)
- 🟠 **Orange Markers**: Medium confidence (50-80%)
- 🟡 **Yellow Markers**: Low confidence (<50%)
- **Marker Size**: Proportional to Fire Radiative Power (FRP)
- **Clusters**: Blue circles with numbers indicate multiple fires

#### Filter Panel
Located on the left side:
- **Confidence Level**: Filter by detection confidence
- **Time Range**: Show fires from last 24h, 48h, or 7 days
- **Satellite**: Choose MODIS, VIIRS, or both
- **State Filter**: Focus on specific states

#### Information Panel
Click any fire marker to view:
- Exact coordinates (latitude/longitude)
- Detection time (UTC and local)
- Confidence percentage
- Brightness temperature (Kelvin)
- Fire Radiative Power (Megawatts)
- Satellite and sensor information
- Estimated fire size (acres)

### Historical Analysis (Bonus Feature)

1. **Enable Historical Mode**: Toggle the "Historical Data" switch
2. **Hover over location**: Move cursor over any map area
3. **View popup chart**: See 10-year fire history
4. **Analyze patterns**: 
   - Monthly fire frequency
   - Seasonal trends
   - Year-over-year comparison
5. **Export data**: Click "Download CSV" for raw data
