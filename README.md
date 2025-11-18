# 🛰️ ISS Real-Time Geolocation Tracker

A progressive web application that tracks the International Space Station (ISS) in real-time using the Where The ISS At API and interactive mapping with Leaflet.js. This project demonstrates the implementation of geolocation data visualization through three progressive modules, from basic API consumption to real-time interactive mapping.

![ISS Tracker](https://img.shields.io/badge/Status-Active-success)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)
![API](https://img.shields.io/badge/API-Where%20The%20ISS%20At-blue)
![Leaflet.js](https://img.shields.io/badge/Maps-Leaflet.js-green)

## 📋 Overview

This project showcases the progression of building a geolocation tracking application from scratch, starting with simple API calls to displaying real-time position updates on an interactive map. Each module builds upon the previous one, demonstrating best practices in API integration, DOM manipulation, and map visualization.

## ✨ Features

- **Real-time ISS Position Tracking**: Live coordinates updated every second
- **Interactive Map Visualization**: Powered by Leaflet.js and OpenStreetMap
- **Custom Markers**: Visual representation of ISS position on the map
- **Progressive Learning Modules**: Three stages of development from basic to advanced
- **Responsive Design**: Works seamlessly across different screen sizes
- **Auto-centering Map View**: Automatically focuses on ISS location
- **Precise Coordinates Display**: Shows latitude and longitude with decimal precision

## 🚀 Modules

### Module 1: Basic API Integration
**Location**: `1-first-module/`

The foundation module that demonstrates:
- Fetching data from the Where The ISS At API
- Async/await implementation for API calls
- Basic DOM manipulation to display coordinates
- JSON data parsing and destructuring

**Key Features**:
- Displays current ISS latitude and longitude
- Simple, clean HTML interface
- Console logging for debugging

### Module 2: Map Integration
**Location**: `2-second-module/`

Introduces interactive mapping:
- Integration of Leaflet.js library
- OpenStreetMap tile layer implementation
- Custom ISS icon marker
- Dynamic marker positioning based on API data

**Key Features**:
- Interactive world map
- ISS position marked with custom icon
- Real-time coordinate updates on map
- Synchronized data display and map marker

### Module 3: Real-Time Tracking
**Location**: `3-third-module/`

The complete implementation featuring:
- Continuous position updates using setInterval
- Auto-centering map view on first load
- Formatted coordinates with two decimal precision
- Smooth marker transitions
- Optimized update frequency (1-second intervals)

**Key Features**:
- Live tracking with automatic updates
- Smart map centering on initial load
- Enhanced coordinate formatting
- Production-ready implementation

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Styling and responsive design
- **JavaScript (ES6+)**: Modern async/await, arrow functions, destructuring
- **Leaflet.js**: Interactive map library
- **OpenStreetMap**: Free map tile provider
- **Where The ISS At API**: Real-time ISS position data

## 📦 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection for API access and map tiles
- Basic text editor or IDE

### Installation

1. Clone the repository:
```bash
git clone https://github.com/ketsar28/mapping-geolocation-data.git
cd mapping-geolocation-data
```

2. Choose a module to run:
```bash
# For Module 1 (Basic API)
cd 1-first-module

# For Module 2 (Map Integration)
cd 2-second-module

# For Module 3 (Real-Time Tracking)
cd 3-third-module
```

3. Open `index.html` in your browser:
```bash
# Using Python's built-in server (optional)
python -m http.server 8000
# Then navigate to http://localhost:8000

# Or simply open the file directly
# Double-click index.html or use your browser's File > Open
```

## 💡 Usage

1. Open any module's `index.html` file in your web browser
2. The application will automatically fetch the current ISS position
3. View the latitude and longitude coordinates displayed on the page
4. In modules 2 and 3, interact with the map to explore
5. Module 3 provides real-time updates every second

### API Endpoint

This project uses the public Where The ISS At API:
```
https://api.wheretheiss.at/v1/satellites/25544
```
- No API key required
- Free to use
- Real-time ISS telemetry data
- Satellite ID 25544 represents the ISS

## 📸 Screenshots

### Module 1: Basic Display
Simple coordinate display demonstrating API integration fundamentals.

### Module 2: Map Visualization
Interactive map showing ISS position with custom marker.

### Module 3: Real-Time Tracking
Complete tracking solution with auto-updates and enhanced visualization.

## 🎯 Learning Outcomes

This project demonstrates:
- RESTful API consumption and integration
- Asynchronous JavaScript programming
- Modern ES6+ syntax and best practices
- Third-party library integration (Leaflet.js)
- Real-time data visualization
- Progressive enhancement approach
- DOM manipulation techniques
- JSON data handling

## 🔧 Project Structure

```
mapping-geolocation-data/
├── 1-first-module/
│   ├── index.html
│   └── script.js
├── 2-second-module/
│   ├── index.html
│   ├── script.js
│   └── logo.png
├── 3-third-module/
│   ├── index.html
│   ├── script.js
│   └── logo.png
└── README.md
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/ketsar28/mapping-geolocation-data/issues) if you want to contribute.

## 🌟 Future Enhancements

Potential features for future development:
- [ ] Multiple satellite tracking
- [ ] ISS pass prediction for specific locations
- [ ] Historical trajectory visualization
- [ ] Dark mode toggle
- [ ] Speed and altitude display
- [ ] Orbital path prediction
- [ ] Mobile app version
- [ ] Notification system for ISS overhead passes

## 📚 Resources

- [Where The ISS At API Documentation](https://wheretheiss.at/w/developer)
- [Leaflet.js Documentation](https://leafletjs.com/)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [ISS Information - NASA](https://www.nasa.gov/international-space-station/)

## 🌐 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar%20Ali-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact%20Me-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello,%20I%20found%20your%20ISS%20Tracker%20project!)

</div>

## 📄 License & Copyright

Copyright © 2025 **Ketsar Ali**. All rights reserved.

This project is open-source and available for educational purposes. Feel free to use, modify, and distribute with proper attribution.

---

<div align="center">

**Made with ❤️ by [Ketsar Ali](https://github.com/ketsar28/)**

*Tracking the ISS, one coordinate at a time* 🌍🛰️

</div>
