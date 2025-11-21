# 🐍 Cafe Finder Web Application - Day 62

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-2.0%2B-lightgrey.svg)](https://flask.palletsprojects.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/krishpatel-dev/CafeFinder/graphs/commit-activity)

Welcome to the Cafe Finder web application! This Flask-based web app helps coffee lovers find and share information about cafes with good coffee, WiFi, and power outlets. Perfect for digital nomads and remote workers!

## 📋 Table of Contents
- [Features](#-features)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Contributing](#-contributing)

## ✨ Features

- **Cafe Discovery**: Browse a list of cafes with details like opening hours and amenities
- **Add New Cafes**: Submit information about new cafes to share with the community
- **Rating System**: Rate cafes based on:
  - ☕ Coffee quality
  - 💪 WiFi strength
  - 🔌 Power socket availability
- **Responsive Design**: Works on both desktop and mobile devices
- **Simple Data Storage**: Uses CSV for easy data management

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cafe-finder.git
   cd cafe-finder
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   
   If you don't have a requirements.txt, install the required packages manually:
   ```bash
   pip install flask flask-bootstrap5 python-dotenv
   ```

### Running the Application

1. **Set up environment variables**
   Create a `.env` file in the root directory and add:
   ```
   SECRET_KEY=your-secret-key-here
   ```
   
2. **Run the Flask application**
   ```bash
   python main.py
   ```

3. **Open your browser**
   Visit `http://localhost:5002` to access the application

## 📁 Project Structure

```
.
├── main.py              # Main application file
├── cafe-data.csv        # Database of cafes (auto-created)
├── static/              # Static files (CSS, JS, images)
│   └── css/
│       └── styles.css   # Custom styles
└── templates/           # HTML templates
    ├── base.html        # Base template
    ├── index.html       # Home page
    ├── cafes.html       # List of all cafes
    └── add.html         # Form to add a new cafe
```

## 🖥️ Usage

### Viewing Cafes
1. Navigate to the "Cafes" page to see the list of all registered cafes
2. Each cafe entry shows:
   - Name and location (with Google Maps link)
   - Opening and closing hours
   - Ratings for coffee, WiFi, and power outlets

### Adding a New Cafe
1. Click on "Add Cafe" in the navigation
2. Fill in the cafe details:
   - Cafe name
   - Google Maps URL
   - Opening and closing times
   - Ratings for coffee, WiFi, and power outlets
3. Click "Submit" to add the cafe to the database

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>