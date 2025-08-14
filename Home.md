# 🕌 Welcome to the Srinagar Masjid Data Collector Wiki!
The Srinagar Masjid Data Collector is a Python + Selenium web scraper for Google Maps that gathers detailed information about masjids/mosques in Srinagar, India.

### This wiki is here to:

📍 Lay out the roadmap of the project

📊 Show its current status

📖 Provide detailed documentation for installation, usage, and contribution

🤝 Help others collaborate and extend the project

## Table of Contents

1. About the Project

2. Features

3. Installation & Setup

4. How to Use

5. Roadmap

6. Current Status

7. License & Usage

## About the Project

### The goal of this tool is to:

* Automate Google Maps searches

* Collect names, addresses, coordinates, amenities, and profile images of masjids in Srinagar

* Save results to timestamped CSV files and image folders

* Provide an optional CSV cleaner to standardize and filter output

## Features

* Accurate Data Capture – Extracts essential mosque details

* Location Validation – Ensures results are within Srinagar

* Optional Amenities Extraction – Reads listing text for features

* Profile Image Downloads

* Robust Error Handling with rate limiting

## Installation & Setup

* See Installation Guide for:

* Prerequisites (Python, Selenium, ChromeDriver)

* Required Dependencies (requirements.txt)

* Configuration options

## How to Use

### Run the scraper:

_bash_

`python masjid_scraper.py`

### Optional CSV Cleaning:

_bash_

`python clean_masjid_data.py`

See the Usage Guide for details and examples.

## Roadmap

Initial data collection from Google Maps

Expand amenities recognition

Integrate map visualizations

Add analytics dashboard

### Current Status

Version: 1.0 (Initial Release)
Coverage: Srinagar city area
Data Points Collected: Name, Address, Latitude, Longitude, Amenities, Profile Image (if available)

## License & Usage
Licensed under the MIT License — see LICENSE.
Please respect Google Maps’ Terms of Service and use for educational purposes only.

💡 Tip: Use this wiki to share tips, known issues, and improvement ideas — collaboration makes the project stronger!